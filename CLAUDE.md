# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

FileSync (upstream: github.com/polius/filesync, MIT) is a self-hosted, browser-to-browser file sharing app. One host opens a room, guests join by link or QR code, and everyone can share files and chat. File bytes travel over WebRTC data channels; the server only does signaling and hands out TURN credentials.

- Frontend: vanilla ES modules in `web/`, served unbundled. No framework, no build step.
- Backend: FastAPI in `api/` (`/api/health` and the `/ws` signaling socket). No database, all state is in memory.
- Runtime: one Docker image (nginx + uvicorn, started by `docker/entrypoint.sh`) plus a separate coturn container.

## Usage goal of this copy

This copy is for **local use only**: sending **large files** from this Windows PC to a phone or other devices on the same network, by scanning the room QR code.

- Do not spend effort on deployment or production concerns (public server, domain, `docker-compose-ssl.yml`, releases, Docker Hub, CI) unless asked.
- Judge changes by large-file transfers on a LAN.
- Open the app on the PC through its LAN IP, not `localhost`: the QR link is built from `location.origin`.
- Known limitation for large files: plain `http://<LAN IP>` is not a secure context, so the receiver falls back to the in-memory `blob` sink (`web/js/app/sink.js`) and holds the whole file in RAM. Streaming to disk on the receiving device needs HTTPS, even locally.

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

# Run the app (Kiri). Rebuild with the same command after changing code.
docker compose -f compose.local.yml up -d --build --wait    # http://<PC LAN IP>:8088
docker compose -f compose.local.yml down

# E2E (needs the app running)
cd e2e && npm ci && npx playwright install chromium
node run.mjs --smoke --base-url=http://localhost:8088 --size=20M
node security.mjs --base-url=http://localhost:8088
```

## Local environment

- The container engine is **Kiri** (WSL2), not Docker Desktop. The `docker` CLI and `docker compose` already target it through the `kiri` context.
- Use `compose.local.yml`, not `deploy/docker-compose.yml`: it builds from source, publishes port 8088 (override with `FILESYNC_PORT`; 8080 is taken on this PC) and has no coturn, because host networking under WSL2 is the VM rather than Windows. Devices must therefore be on the same network and able to reach each other directly.
- Other containers on this Kiri engine belong to other projects; leave them alone.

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