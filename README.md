# VoiceOps — turn call audio into action in 60 seconds

Upload or record a meeting/sales call → get a **speaker-diarized transcript**, an **action board**
(action items with owner + due date, risks ranked by severity, decisions), and a **one-click
follow-up email** — automatically.

Built for the **AI Factory Hackathon** (NativelyAI × lablab.ai), category *Data-driven apps with
integrations*. **Built primarily on [native.builder](https://native.builder)**; the AI work runs in a
small zero-dependency engine that native.builder calls.

---

## What it does

1. **Ingest** — upload an audio file (or record in the browser).
2. **Transcribe** — [Speechmatics](https://www.speechmatics.com/) batch API with speaker
   **diarization**, an auto **summary**, and **sentiment**.
3. **Extract** — an OpenAI-compatible LLM ([AI/ML API](https://aimlapi.com/)) turns the diarized
   transcript into strict JSON: action items, risks, decisions, and a drafted follow-up email.
4. **Act** — a dashboard shows the action board + a copyable follow-up email.

> **Roadmap (not yet wired):** firmographic enrichment via [Bright Data](https://brightdata.com/) to
> add company/person context for the follow-up. The two live integrations today are Speechmatics and AI/ML API.

## Architecture

```
  native.builder app  (the deployed, public-URL app the judges see: UI + DB + deploy, HTTPS)
       │  browser fetch() from a custom-code block  (or an iframe embed)
       ▼
  VoiceOps engine  =  proxy/server.mjs   (small zero-dependency AI backend, served over HTTPS)
       ├── Speechmatics   transcription · diarization · summary · sentiment
       └── AI/ML API      LLM extraction → action items / risks / decisions / email
       ┄┄ Bright Data     firmographic enrichment — roadmap, not yet wired
```

native.builder is the primary build surface and the host for the deployed app. Because native.builder
is HTTPS, the engine is served over HTTPS too (a free Render/Railway deploy, or a `cloudflared` tunnel
for local demos). The engine holds all API keys **server-side** — they are never shipped to the browser.

## Repo layout

| Path | What |
|------|------|
| `proxy/` | The engine: `server.mjs` (serves the app **and** the API from one origin), `speechmatics.mjs`, `llm.mjs`, `verify.mjs`, and `public/index.html` (a full standalone reference UI). |
| `native-builder/` | `VoiceOpsApp.jsx` + `HeroBackground.jsx` — the animated React UI to paste into a native.builder custom-code block, plus `INTEGRATION.md`. |
| `demo-call-script.md` | A seeded 3-min discovery-call script to record as the demo audio. |
| `llm-extraction-prompt.md` | The strict JSON extraction prompt/schema. |
| `pitch-deck.html` / `cover-image.html` | Submission assets — open in a browser and export to PDF / PNG. |

## Run the engine locally

Requires **Node ≥ 18** (uses built-in `fetch`/`FormData`/`http` — **no `npm install` needed**).

```bash
cd proxy
# set keys as environment variables (PowerShell shown; use export on macOS/Linux)
#   $env:SPEECHMATICS_API_KEY="..."   $env:LLM_API_KEY="..."
#   $env:LLM_BASE_URL="https://api.aimlapi.com/v1"   $env:LLM_MODEL="gpt-4o-mini"
node server.mjs           # → http://localhost:8787/
```

Open http://localhost:8787/ and click **"Load demo meeting"** to see the full UI with zero API calls,
or upload a real 2-speaker recording to run the whole pipeline.

### Deploy (public HTTPS URL)

Deploy `proxy/` to Render/Railway as a Web Service: start command `npm start`, and set
`SPEECHMATICS_API_KEY`, `LLM_API_KEY`, `LLM_BASE_URL`, `LLM_MODEL` as env vars. See
`native-builder/INTEGRATION.md` for wiring the native.builder app to the deployed engine.

## Tech used

**native.builder** (build + deploy) · **Speechmatics** (transcription, diarization, sentiment) ·
**AI/ML API** (LLM extraction) · Node.js (zero-dependency engine) · React + Canvas (animated UI).

*Roadmap:* Bright Data (firmographic enrichment) — not yet wired.

## Security

No secrets are committed. All API keys are read from environment variables only; `.gitignore` excludes
`.env`, key files, and audio. If you fork this, supply your own keys via your host's env config.

## License

MIT — see [`LICENSE`](LICENSE).
