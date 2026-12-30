# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

FileSync (upstream: github.com/polius/filesync, MIT) is a self-hosted, browser-to-browser file sharing app. One host opens a room, guests join by link or QR code, and everyone can share files and chat. File bytes travel over WebRTC data channels; the server only does signaling and hands out TURN credentials.

- Frontend: vanilla ES modules in `web/`, served unbundled. No framework, no build step.
- Backend: FastAPI in `api/` (`/api/health` and the `/ws` signaling socket). No database, all state is in memory.
- Runtime: one Docker image (nginx + uvicorn, started by `docker/entrypoint.sh`) plus a separate coturn container.

## Commands

```bash
# JavaScript (Node 22 in CI)
npm ci
npm run lint
npm test                                   # node:test, tests/js/*.test.mjs
node --test --test-force-exit tests/js/room.test.mjs                  # single file
node --test --test-force-exit --test-name-pattern="<name>" tests/js/room.test.mjs
npm run build:vendor                       # rebuild web/js/vendors/pq.js

# Python (version in .python-version)
pip install -r api/requirements.txt pytest httpx ruff
ruff check api tests
python -m pytest tests -q
python -m pytest tests/test_ws.py -q -k "<name>"

# Full stack: tag as the compose image so the local build is used instead of Docker Hub
docker build -t poliuscorp/filesync .
docker compose -f deploy/docker-compose.yml up -d --wait     # http://localhost
docker compose -f deploy/docker-compose.yml down -v

# E2E (needs the stack running)
cd e2e && npm ci && npx playwright install chromium
node run.mjs --smoke --base-url=http://localhost --size=20M
node security.mjs --base-url=http://localhost
```

The frontend opens the socket at `location.host/ws`, so running uvicorn alone does not give a working app; use the Docker stack to try it in a browser. See `e2e/README.md` for the matrix, the interruption harness, and why relay-forced (`turn`) tests fail against a localhost stack.

## Architecture

### Flow

1. `main.js` decides host or guest from the URL (`/` creates a room, `/<room>#<key>` joins).
2. `signaling.js` registers a peer id plus a secret claim token over `/ws`.
3. `net.js` owns the signaling socket and one `PeerLink` (`link.js`) per remote peer.
4. Each link has a reliable `ctl` data channel, runs a post-quantum handshake (`pq.js`), then one extra channel per file transfer.

### Frontend layers (`web/js/app/`)

- `room.js`: all room logic, DOM-free. The host admits guests and keeps the member list and file catalog. Downloads go directly from the file owner to the requester.
- `view.js`: renders a `Room` into the static markup of `index.html`. Keep DOM code here.
- `protocol.js`: pure validation of control messages and per-role permissions. A new message type must be added here.
- `transfer.js`: one transfer, with credit-based flow control, SHA-256 verification and resume.
- `sink.js`: where received bytes go (`fs`, `sw` = OPFS staged download, `blob`). Override with `?sink=`; `?ice=auto|stun|turn` forces the ICE mode (`mode.js`).
- `pq.js`: the only place that touches the crypto primitives (X-Wing handshake, AES-256-GCM framing).

### Backend (`api/`)

- `signaling.py`: peer registry, rate limits, TURN HMAC credentials, and rewriting of private relay ICE candidates to an address the recipient can reach. Payloads are otherwise opaque.
- `main.py`: loads the secret (`SECRET_KEY` or `SECRET_FILE`, refuses to start without one) and mounts the router. API docs are intentionally disabled.
- Single uvicorn worker only: the peer registry is in memory.

## Invariants

- `PROTOCOL_VERSION` (`web/js/app/protocol-version.js`) must match `_PROTOCOL_VERSION` (`api/signaling.py`).
- Read `SECURITY.md` before touching crypto, links or the protocol. There is no unencrypted or downgrade path, and secure links must never silently become unverified.
- The room key lives only in the URL fragment and must never reach the server.
- Nothing from the wire is trusted: go through `protocol.js`, and render user text with `textContent` only.
- CSP in `nginx.conf` forbids inline `<script>`, inline `<style>`, `onclick=` and `style=""`.
- The room URL regex is duplicated in `nginx.conf`; keep it in step with the room id format in `util.js`.
- `__APP_VERSION__` in `web/index.html` and `web/sw.js` is stamped at Docker build time for cache busting. Keep the token.
- `web/js/vendors/` is committed, generated or third-party code. Do not edit by hand.
- Python version must match between `.python-version` and the `Dockerfile` (CI checks it).
- Shell scripts need LF line endings. This clone sets `core.autocrlf=false` for that reason.
- `deploy/docker-compose.yml` and `docker-compose-ssl.yml` duplicate the coturn config; change both.
