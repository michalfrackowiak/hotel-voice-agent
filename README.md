# Hotel Voice Agent

**A self-hosted hotel voice agent built on [OpenLine](https://github.com/Manohar-k-Reddy/openline).**  
Turn an Android phone's SIM into a programmable voice line for hotel reception and voice-agent workflows: real carrier calls, controllable over REST and WebSockets, with an optional built-in AI receptionist.

> Based on upstream [OpenLine](https://github.com/Manohar-k-Reddy/openline) by Manohar K Reddy. This fork keeps the OpenLine platform and documentation model; internal package names and UI labels still use "OpenLine".

[![OpenLine in 30 seconds](docs-site/public/media/openline-explainer-thumb.jpg)](docs-site/public/media/openline-explainer.mp4)

[Upstream docs](https://manohar-k-reddy.github.io/openline/) · [API reference](https://manohar-k-reddy.github.io/openline/api/) · [llms.txt](https://manohar-k-reddy.github.io/openline/llms.txt)

---

## Table of Contents

- [What It Provides](#what-it-provides)
- [Architecture](#architecture)
- [Quick Start](#quick-start)
- [User Guide](#user-guide)
  - [1. Install and run the server](#1-install-and-run-the-server)
  - [2. Sign in to the console](#2-sign-in-to-the-console)
  - [3. Expose the server publicly](#3-expose-the-server-publicly)
  - [4. Pair an Android phone](#4-pair-an-android-phone)
  - [5. Create an API key](#5-create-an-api-key)
  - [6. Place and control calls](#6-place-and-control-calls)
  - [7. Handle incoming calls](#7-handle-incoming-calls)
  - [8. Connect an AI agent to live audio](#8-connect-an-ai-agent-to-live-audio)
  - [9. Use the built-in Gemini assistant](#9-use-the-built-in-gemini-assistant)
  - [10. Receive webhooks](#10-receive-webhooks)
  - [11. Use the simulator](#11-use-the-simulator)
- [Console Overview](#console-overview)
- [REST API Reference](#rest-api-reference)
- [WebSocket Reference](#websocket-reference)
- [Configuration](#configuration)
- [Repository Layout](#repository-layout)
- [Development](#development)
- [Troubleshooting](#troubleshooting)
- [Responsible Use](#responsible-use)
- [License](#license)

---

## What It Provides

| Capability | Details |
|---|---|
| **Real phone calls** | Place, answer, reject, hang up, hold/resume, and send DTMF on a real Android phone with a SIM. |
| **REST + WebSocket API** | Control calls over HTTP; stream live 16 kHz PCM audio over WebSockets. |
| **AI agent streams** | Forward a call to your agent's WebSocket as raw PCM or Twilio Media Streams format (Pipecat-compatible). |
| **Built-in AI assistant** | Optional Gemini Live receptionist that can auto-answer, talk to callers, take messages, and end calls. |
| **Webhooks** | Signed HMAC-SHA256 call events with retries and a delivery log. |
| **Web console** | Sign in, pair phones by QR code, monitor phone health, test calls from the browser, manage API keys and settings. |
| **Self-hosted** | One Node.js process and one SQLite file. No cloud telephony account required. |
| **Silent handset** | Call audio is routed through the gateway; the phone stays silent (Android 11+, device-dependent behavior). |

**Not included yet:** SMS, call recording, conferencing, and TwiML-style call flows.

---

## Architecture

```mermaid
flowchart LR
    Caller["Caller / Guest\n(mobile network)"] <-->|Carrier call| Phone["Android phone\nOpenLine app + SIM"]
    Phone <-->|"WSS /v1/device-channel\ncommands, events, health"| Server["OpenLine Server\nNode.js + SQLite"]
    Phone <-->|"WSS /v1/device-media\n16 kHz PCM audio"| Server
    Server -->|"Signed webhooks\nPOST + HMAC-SHA256"| Backend["Your backend / automation"]
    Server <-->|"REST /v1/*"| Client["Your code / console / agent"]
    Server <-->|"Agent stream\nraw PCM or Twilio Media Streams"| Agent["AI agent\nPipecat / LiveKit / custom"]
    Browser["Browser console"] <-->|"Session + /v1/calls/:id/media"| Server
```

### Call Flow

```mermaid
sequenceDiagram
    participant C as Your code / Agent
    participant S as OpenLine Server
    participant P as Android Phone
    participant N as Mobile Network

    C->>S: POST /v1/calls {deviceId,to,stream?}
    S->>P: WS command dial
    P->>N: Place carrier call
    P->>S: call.dialing / call.ringing / call.active
    S-->>C: Webhook events
    S->>C: Open agent stream WS (if configured)
    P<<->>S: /v1/device-media PCM frames
    S<<->>C: Raw PCM or Twilio media
    C->>S: POST /v1/calls/:id/hangup
    S->>P: WS command hangup
    P->>S: call.disconnected
    S-->>C: call.disconnected webhook
```

---

## Quick Start

### Prerequisites

- **Node.js 22.13+**
- **Android 11+ phone** with a SIM card (call audio behavior can vary by device)
- A public HTTPS/WSS address for the phone to reach your server (Tailscale Funnel or Cloudflare Tunnel)

### 1. Clone and configure

```bash
git clone https://github.com/michalfrackowiak/hotel-voice-agent.git
cd hotel-voice-agent/server
cp .env.example .env
```

Edit `server/.env` and set a long random value for `HTTP_GATEWAY_API_KEY`.

### 2. Install and start

```bash
npm install
npm run build
npm start
```

On Windows, you can also run:

```bat
run-server.bat
```

`run-server.bat` builds the server, opens Tailscale Funnel on port 8787 when available, and starts the server using `server/.env`. Use `run-server.bat nofunnel` to keep it private.

The server listens on `http://0.0.0.0:8787` by default.

### 3. Finish setup in the console

1. Open `http://localhost:8787/`.
2. Create the first admin account.
3. Set a public server URL in **Settings** or `PUBLIC_URL`.
4. Open **Connection**, scan the QR code from the Android app, and complete phone setup.
5. Create an API key in **Settings** and place a test call.

For the upstream platform walkthrough, see the [OpenLine Quickstart](https://manohar-k-reddy.github.io/openline/start/quickstart/).

---

## User Guide

### 1. Install and run the server

The server lives in [`server/`](server/) and stores all state in a single SQLite database at `DATA_DIR/gateway.db` (default: `server/data/gateway.db`).

```bash
cd server
cp .env.example .env   # edit HTTP_GATEWAY_API_KEY first
npm install
npm run build
npm start
```

Development mode with auto-reload:

```bash
npm run dev
```

On startup the server logs:

```text
OpenLine server listening on http://0.0.0.0:8787
AI assistant ready (<model>); console: http://localhost:8787/
```

or, if no Gemini key is configured:

```text
AI assistant off until a Gemini API key is set (console Settings or GEMINI_API_KEY)
```

> **Note:** `server/package.json` requires Node `>=22.13`. The Windows helper script currently prints "Node.js 20 or newer"; use Node 22.13+.

### 2. Sign in to the console

Open `http://localhost:8787/` or `http://localhost:8787/console`.

- **First account:** create the owner account from the sign-in screen. On localhost, email and password are enough. When opened through a public/tunneled address, the setup also requires the `HTTP_GATEWAY_API_KEY` as the setup key.
- **Sessions:** browser sessions use an HttpOnly cookie (`gw_session`, 30-day TTL). API clients should use API keys instead.
- **Users:** additional users can be added or removed in **Settings → People with access**. The last remaining user cannot be removed.

### 3. Expose the server publicly

The Android phone needs a public HTTPS/WSS URL to reach the server. Localhost works for browser testing on the same machine, but not for phone pairing.

**Tailscale Funnel:**

```bash
tailscale funnel --bg 8787
```

**Cloudflare Tunnel:**

```bash
cloudflared tunnel --url http://localhost:8787
```

Save the resulting public URL in **Settings → Server → Public address** or set `PUBLIC_URL` in `server/.env`. The console uses this URL when generating pairing QR codes.

### 4. Pair an Android phone

The Android app turns the phone into the gateway's call device.

#### Pairing flow

```mermaid
flowchart TD
    A["Open Console → Connection"] --> B["Server creates short-lived pairing code"]
    B --> C["Console shows QR code\nhttpgateway://pair?url=...&code=..."]
    C --> D["Scan QR in OpenLine Android app"]
    D --> E["App POSTs /v1/pair {code,name}"]
    E --> F["Server returns deviceId + deviceToken"]
    F --> G["App opens /v1/device-channel over WSS"]
    G --> H["Phone appears online in Console"]
```

#### Phone setup steps

In the Android app (`OpenLine`):

1. **Default phone app** — make OpenLine the default phone app.
2. **Connect to your gateway** — scan the QR code from **Console → Connection**.
3. **Call audio** — complete the one-time Wireless Debugging/audio setup. Audio can be routed silently through the gateway; the phone stays silent during calls.
4. **Stay online in background** — allow background/battery exceptions. On Vivo devices, also allow background power consumption.

#### Console Connection screen

The **Connection** page shows:

- QR code, pairing code, and expiry countdown.
- The public address the phone should use.
- **Phones** panel with connection state, response time, network, signal, battery, call audio status, last report, and **Remove**.
- **Endpoints** panel with public address, REST API, phone channel, and call audio paths.

### 5. Create an API key

Go to **Settings → API keys** and create a key. The raw key is shown once; copy it immediately. Keys use the `gw_` prefix.

Use the key in requests:

```bash
curl https://your-server.example/v1/devices \
  -H "Authorization: Bearer gw_your_key_here"
```

Supported auth forms for API requests:

| Method | Example |
|---|---|
| Bearer token | `Authorization: Bearer <key>` |
| `x-api-key` header | `x-api-key: <key>` |
| Query parameter | `?apiKey=<key>` |

The root `HTTP_GATEWAY_API_KEY` from `.env` always works as an API key.

### 6. Place and control calls

#### Place an outbound call

```bash
export OPENLINE_URL=https://your-server.example
export OPENLINE_KEY=gw_your_key_here

curl -X POST "$OPENLINE_URL/v1/calls" \
  -H "Authorization: Bearer $OPENLINE_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "deviceId": "phone-7f3a91c2",
    "to": "+15551234567"
  }'
```

Response: `202 Accepted` with `{ call, command, media }`.

#### Place a call and attach an AI agent stream

```bash
curl -X POST "$OPENLINE_URL/v1/calls" \
  -H "Authorization: Bearer $OPENLINE_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "deviceId": "phone-7f3a91c2",
    "to": "+15551234567",
    "stream": {
      "url": "wss://my-agent.example.com/ws",
      "format": "twilio"
    }
  }'
```

`format` can be `raw` (16 kHz PCM binary frames) or `twilio` (8 kHz mu-law Twilio Media Streams JSON).

#### Control an active call

```bash
# Hang up
curl -X POST "$OPENLINE_URL/v1/calls/$CALL_ID/hangup" -H "Authorization: Bearer $OPENLINE_KEY"

# Hold / resume
curl -X POST "$OPENLINE_URL/v1/calls/$CALL_ID/hold" -H "Authorization: Bearer $OPENLINE_KEY"
curl -X POST "$OPENLINE_URL/v1/calls/$CALL_ID/unhold" -H "Authorization: Bearer $OPENLINE_KEY"

# Send DTMF
curl -X POST "$OPENLINE_URL/v1/calls/$CALL_ID/dtmf" \
  -H "Authorization: Bearer $OPENLINE_KEY" \
  -H "Content-Type: application/json" \
  -d '{"digits":"123#"}'
```

Supported call actions: `answer`, `reject`, `hangup`, `hold`, `unhold`, `dtmf`.

#### Inspect calls, events, and transcripts

```bash
curl "$OPENLINE_URL/v1/calls?limit=20&state=ended" -H "Authorization: Bearer $OPENLINE_KEY"
curl "$OPENLINE_URL/v1/calls/$CALL_ID" -H "Authorization: Bearer $OPENLINE_KEY"
curl "$OPENLINE_URL/v1/calls/$CALL_ID/events" -H "Authorization: Bearer $OPENLINE_KEY"
curl "$OPENLINE_URL/v1/calls/$CALL_ID/transcript" -H "Authorization: Bearer $OPENLINE_KEY"
```

### 7. Handle incoming calls

When a phone receives an incoming call, the device reports events such as `call.ringing`. You can handle them in three ways:

1. **Webhook automation** — receive `call.ringing`, then answer, reject, attach a stream, or hand off to the assistant.
2. **Console Playground** — answer or manage calls manually from the browser.
3. **Built-in Gemini assistant** — enable auto-answer in **Playground → Assistant**.

Example webhook handler:

```js
app.post("/gateway/events", async (req, res) => {
  res.sendStatus(200);
  const { event, call } = req.body;
  if (event !== "call.ringing" || call.direction !== "incoming") return;

  await fetch(`${process.env.OPENLINE_URL}/v1/calls/${call.id}/stream`, {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.OPENLINE_KEY}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      url: "wss://agent.example.com/ws",
      format: "raw",
    }),
  });
});
```

### 8. Connect an AI agent to live audio

OpenLine can dial out to your agent WebSocket after a call becomes active.

#### Stream formats

| Format | Use when | Audio |
|---|---|---|
| `raw` | You want simple PCM frames | 16 kHz, mono, signed 16-bit LE, 20 ms binary frames |
| `twilio` | You already use Twilio Media Streams / Pipecat | 8 kHz mu-law JSON media events |

#### Raw stream

```js
import { WebSocketServer } from "ws";

const wss = new WebSocketServer({ port: 9000 });
wss.on("connection", (ws) => {
  ws.on("message", (data, isBinary) => {
    if (!isBinary) {
      const msg = JSON.parse(data.toString());
      if (msg.type === "start") console.log("call started", msg.callId);
      return;
    }
    ws.send(data); // echo audio back
  });
});
```

#### Twilio / Pipecat style

```python
@app.websocket("/ws")
async def ws(websocket: WebSocket):
    await websocket.accept()
    _, call_data = await parse_telephony_websocket(websocket)
    serializer = TwilioFrameSerializer(
        stream_sid=call_data["stream_id"],
        call_sid=call_data["call_id"],
        params=TwilioFrameSerializer.InputParams(auto_hang_up=False),
    )
    await run_bot(websocket, serializer)
```

Attach a stream at call creation (`POST /v1/calls`) or later (`POST /v1/calls/:id/stream`). Disconnect the stream with `DELETE /v1/calls/:id/stream`.

### 9. Use the built-in Gemini assistant

The built-in assistant uses Gemini Live and can answer or take over calls.

#### Configure

- Set `GEMINI_API_KEY` in `server/.env`, or add it in **Settings → AI assistant**.
- Optional: set `GEMINI_LIVE_MODEL` (default: `gemini-3.8-live`).
- In **Playground → Assistant**, configure:
  - **Answer incoming calls for me**
  - **Answers on behalf of**
  - **Voice**
  - **About you**

#### Runtime behavior

- Auto-answer can handle incoming ringing calls when enabled and no agent stream claimed the call.
- You can manually hand a call to the assistant: `POST /v1/calls/:id/agent`.
- Release the assistant: `DELETE /v1/calls/:id/agent`.
- The assistant can take a message (`take_message`) and end a call (`end_call`).
- Messages are available at `GET /v1/agent/messages` and in the console.

### 10. Receive webhooks

Configure a default webhook URL in **Settings → Server → Default webhook** or `WEBHOOK_URL`. Individual calls can override it with `webhookUrl`.

#### Delivery details

- Method: `POST`
- Content-Type: `application/json`
- Signature headers:
  - `x-openline-timestamp`: Unix seconds
  - `x-openline-signature`: `sha256=<HMAC-SHA256(timestamp + "." + rawBody)>`
- Secret: `WEBHOOK_SECRET`, or falls back to `HTTP_GATEWAY_API_KEY`
- Retries: 4 attempts total with delays of 5s, 30s, 120s
- Delivery log: `GET /v1/webhook-deliveries`

#### Verify signatures (Node.js)

```js
import { createHmac, timingSafeEqual } from "node:crypto";

function verify(req) {
  const timestamp = req.header("x-openline-timestamp");
  const signature = req.header("x-openline-signature") || "";
  const raw = req.rawBody.toString("utf8");
  const expected = "sha256=" + createHmac("sha256", process.env.WEBHOOK_SECRET)
    .update(`${timestamp}.${raw}`)
    .digest("hex");

  const a = Buffer.from(signature);
  const b = Buffer.from(expected);
  return a.length === b.length && timingSafeEqual(a, b);
}
```

Use the raw request body before JSON parsing when verifying signatures.

### 11. Use the simulator

The [`simulator/`](simulator/) directory contains local tools for development without a physical phone.

```powershell
# Terminal 1: start server
cd server
$env:HTTP_GATEWAY_API_KEY="dev-api-key"; npm run dev

# Terminal 2: mock device
$env:HTTP_GATEWAY_API_KEY="dev-api-key"
node .\simulator\mock-device.mjs

# Terminal 3: end-to-end call lifecycle check
$env:HTTP_GATEWAY_API_KEY="dev-api-key"
node .\simulator\e2e-client.mjs
```

Other simulator tools:

| File | Purpose | Example |
|---|---|---|
| `simulator/mock-device.mjs` | Simulates a phone over `/v1/device-channel` | `node simulator/mock-device.mjs` |
| `simulator/e2e-client.mjs` | Places a call and asserts lifecycle transitions | `node simulator/e2e-client.mjs` |
| `simulator/media-client.mjs` | Sends/records 16 kHz PCM over call media WS | `node simulator/media-client.mjs <callId> speak.wav caller.wav` |
| `simulator/echo-agent.mjs` | Minimal raw/Twilio echo agent on port 9000 | `node simulator/echo-agent.mjs 9000` |

---

## Console Overview

The console is a single-page app served at `/` and `/console`.

| Screen | What you can do |
|---|---|
| **Home** | See setup checklist, API overview, and a copyable call example. |
| **Playground** | Place calls, answer/decline/hold/end, use keypad/DTMF, listen or talk from laptop, hand calls to the assistant, inspect recent calls, transcript, and events. |
| **Connection** | Generate pairing QR codes, check phone health, see endpoints, remove phones. |
| **Docs** | Opens configured docs URL, or prompts you to set one in Settings. |
| **Settings** | Configure Gemini assistant, incoming stream target, public URL, default webhook, docs URL, API keys, password, and users. |

The Playground also includes an **Assistant** panel for auto-answer, owner name, voice selection, and "About you" context, plus a **Messages** panel for messages taken by the assistant.

---

## REST API Reference

All `/v1/*` routes require authentication unless noted. Errors use:

```json
{ "error": { "code": "STRING", "message": "Human readable message" } }
```

### Public / auth routes

| Method | Path | Auth | Description |
|---|---|---:|---|
| `GET` | `/health` | No | Health check: `{ ok, service }`. |
| `POST` | `/v1/pair` | No | Phone pairing exchange: `{code,name?}` → device credentials. |
| `GET` | `/v1/auth/status` | No | Setup/auth status. |
| `POST` | `/v1/auth/setup` | No | Create first account. Public tunnel requires `setupKey`. |
| `POST` | `/v1/auth/login` | No | Create console session. |
| `POST` | `/v1/auth/logout` | No | Clear console session. |
| `POST` | `/v1/auth/password` | Session | Change current user's password. |

### Core resources

| Method | Path | Description |
|---|---|---|
| `POST` | `/v1/devices` | Register/update device; can rotate token. |
| `GET` | `/v1/devices` | List devices with connection/health info. |
| `GET` | `/v1/devices/:deviceId` | Get one device. |
| `DELETE` | `/v1/devices/:deviceId` | Remove device and disconnect it. |
| `POST` | `/v1/pairing` | Create a console pairing QR/code. |
| `POST` | `/v1/calls` | Create outbound call. Optional `stream` attaches agent. |
| `GET` | `/v1/calls` | List calls (`state`, `direction`, `deviceId`, `limit`, `before`). |
| `GET` | `/v1/calls/:callId` | Get call details. |
| `GET` | `/v1/calls/:callId/events` | Get call event timeline. |
| `GET` | `/v1/calls/:callId/transcript` | Get transcript lines. |
| `POST` | `/v1/calls/:callId/:action` | Call action: `answer`, `reject`, `hangup`, `hold`, `unhold`, `dtmf`. |
| `POST` | `/v1/calls/:callId/actions/:action` | Same as above (alternate path). |
| `GET` | `/v1/calls/:callId/stream` | Get stream status. |
| `POST` | `/v1/calls/:callId/stream` | Attach/replace agent stream. |
| `DELETE` | `/v1/calls/:callId/stream` | Disconnect agent stream. |
| `GET` | `/v1/agent` | Built-in assistant config/status. |
| `PUT` | `/v1/agent` | Update assistant settings. |
| `GET` | `/v1/agent/messages` | Messages taken by assistant. |
| `GET` | `/v1/calls/:callId/agent` | Assistant status for a call. |
| `POST` | `/v1/calls/:callId/agent` | Hand call to Gemini assistant. |
| `DELETE` | `/v1/calls/:callId/agent` | Release Gemini assistant. |
| `GET` | `/v1/webhook-deliveries` | Inspect webhook delivery attempts. |
| `GET` | `/v1/settings` | Read server settings (secrets masked). |
| `PUT` | `/v1/settings` | Update settings. |
| `GET` | `/v1/api-keys` | List API keys (hashes only). |
| `POST` | `/v1/api-keys` | Create API key; raw key returned once. |
| `DELETE` | `/v1/api-keys/:id` | Revoke API key. |
| `GET` | `/v1/users` | List console users. |
| `POST` | `/v1/users` | Create console user. |
| `DELETE` | `/v1/users/:id` | Remove console user. |

> For the full upstream OpenAPI spec, see [`docs-site/public/openapi.yaml`](docs-site/public/openapi.yaml) and the published [API reference](https://manohar-k-reddy.github.io/openline/api/).

---

## WebSocket Reference

| Endpoint | Auth | Purpose |
|---|---|---|
| `GET /v1/device-channel?deviceId=&deviceToken=` | Device credentials | Phone command/control channel. Server sends commands; device sends events, acks, health. |
| `GET /v1/device-media?deviceId=&deviceToken=&callId=` | Device credentials | Phone audio leg. Binary 16 kHz mono s16le 20 ms frames. |
| `GET /v1/calls/:callId/media` | API key or console session | Client/media leg. Can send/receive PCM; `?mode=listen` receives monitor frames with channel prefix. |

### Media format

```text
encoding: pcm_s16le
sampleRate: 16000
channels: 1
frameMs: 20
```

### Agent stream formats

- **Raw:** start JSON + binary PCM frames; client may send `{type:"clear"}`.
- **Twilio:** `connected`, `start`, `media`, `mark`, `clear`, `stop` JSON messages with 8 kHz mu-law payloads.

---

## Configuration

Configuration comes from `server/.env` at startup, with many values overridable in **Settings** (stored in SQLite).

| Variable | Required | Default | Purpose |
|---|---:|---|---|
| `HTTP_GATEWAY_API_KEY` | Yes | — | Root API key; also used for initial console setup through tunnels and as fallback webhook secret. |
| `PORT` | No | `8787` | HTTP listen port. |
| `HOST` | No | `0.0.0.0` | HTTP bind host. |
| `PUBLIC_URL` | Recommended | — | Public HTTPS URL phones/tunnels use. |
| `DATA_DIR` | No | `data` | Directory containing `gateway.db`. |
| `GEMINI_API_KEY` | No | — | Enables Gemini Live built-in assistant. |
| `GEMINI_LIVE_MODEL` | No | `gemini-3.8-live` | Gemini Live model. |
| `AGENT_OWNER_NAME` | No | `Your Name` / `the owner` | Default owner name for assistant prompts. |
| `WEBHOOK_URL` | No | — | Default webhook destination for call events. |
| `WEBHOOK_SECRET` | No | falls back to `HTTP_GATEWAY_API_KEY` | HMAC secret for webhook signatures. |
| `DOCS_URL` | No | — | External docs link for console Docs tab. |

---

## Repository Layout

| Path | Description |
|---|---|
| [`server/`](server/) | Node.js + TypeScript server: REST API, WebSockets, web console, SQLite, webhooks, Gemini assistant. |
| [`android/`](android/) | Kotlin Android app (`:app`, `:protocol`) that becomes the default phone app and streams call audio/events. |
| [`simulator/`](simulator/) | Mock device, e2e client, media client, and echo agent for local development. |
| [`docs-site/`](docs-site/) | Astro Starlight docs site, OpenAPI spec, llms.txt assets, and media. |
| [`docs/notes/`](docs/notes/) | Historical development notes and design docs. |
| [`run-server.bat`](run-server.bat) | Windows helper: build, optional Tailscale Funnel, start server. |
| [`.github/workflows/docs.yml`](.github/workflows/docs.yml) | Builds and deploys docs to GitHub Pages on `main`. |

---

## Development

### Server

```bash
cd server
npm install
npm run dev
npm test
npm run build
```

### Docs site

```bash
cd docs-site
npm install
npm run dev
npm run build
```

The docs site is configured for upstream GitHub Pages (`/openline` base). Local dev serves at `http://localhost:4321/openline/`.

### Android

```bash
cd android
./gradlew :app:assembleDebug
./gradlew :protocol:test
```

Requirements: JDK 17+, Android SDK. Install target is Android 10+, but call audio requires Android 11+.

### Simulator

```bash
node simulator/mock-device.mjs
node simulator/e2e-client.mjs
node simulator/media-client.mjs <callId|->
node simulator/echo-agent.mjs 9000
```

---

## Troubleshooting

| Symptom | Check |
|---|---|
| Phone cannot pair | Ensure `PUBLIC_URL` is a public HTTPS URL, not localhost. Regenerate QR code after changing it. |
| `401 INVALID_SETUP_KEY` during first setup | When using a tunnel/public URL, provide `HTTP_GATEWAY_API_KEY` as setup key. |
| `409 DEVICE_OFFLINE` | Confirm the phone is connected in **Connection → Phones** and has network access. |
| No call audio / silent agent | Verify call audio setup in the Android app; check `/v1/calls/:id/stream` status; confirm agent WS accepts connections. |
| Webhook not delivered | Check **Settings → Default webhook**, `WEBHOOK_SECRET`, and `GET /v1/webhook-deliveries`. |
| Gemini assistant unavailable | Set `GEMINI_API_KEY` in Settings or `.env`; confirm model name. |
| Server won't start | Ensure `HTTP_GATEWAY_API_KEY` is set and not `change-me`; use Node 22.13+. |

For deeper debugging, see upstream [Troubleshooting](https://manohar-k-reddy.github.io/openline/self-hosting/troubleshooting/).

---

## Responsible Use

You are responsible for calls placed through this system. Follow local laws and carrier policies regarding automated calls, AI disclosure, consent, call recording, and telemarketing. Do not use this project for spam, fraud, or harassment.

---

## License

[MIT](LICENSE). Upstream OpenLine is also MIT licensed.