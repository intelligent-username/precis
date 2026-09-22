# Frontend

React 19 + Vite frontend for Précis. See the [root README](../README.md) for full setup instructions.

## Development

### 1. With Docker (Recommended)
From the repository root, run:

```bash
docker compose up --watch -d
```

The frontend container starts the Vite dev server at `http://localhost:5173` with HMR enabled, proxying API requests to the backend container at `http://api:8000`.

### 2. Manual (Without Docker)
From the `frontend/` directory:

```bash
npm install
npm run dev
```

Served at `http://localhost:5173`. Requires the backend API running at `http://localhost:8000` (requests to `/health`, `/status`, `/models`, `/warmup`, `/unload`, and `/summarize` are proxied via `vite.config.js`).

## Production Build

```bash
npm run build
```

Generates an optimized static bundle in `frontend/dist/`. In production or single-container Docker deployments, the FastAPI backend automatically detects `frontend/dist` and serves the single-page application directly from `/`.

## Environment Variables

Read at build/dev time from the repo root `.env` or injected by Docker Compose:

| Variable | Description |
|---|---|
| `VITE_API_KEY` | API secret key inlined into the frontend bundle at build time; sent as `X-API-Key` to authorize with the backend. Must match `PRECIS_API_KEY`. |
| `VITE_API_BASE_URL` | Base API URL. Leave empty (`""`) to use same-origin (production) or the Vite dev proxy. |
| `VITE_PROXY_TARGET` | Proxy destination for Vite in dev mode (default: `http://localhost:8000`, set to `http://api:8000` inside Docker Compose). |

## Architecture

* **`src/App.jsx`**: Main application shell with tab controls (YouTube, Text, File) and model selector with active VRAM status indicators.
* **`src/hooks/useStreaming.js`**: Custom hook for reading NDJSON streams (`ReadableStream` -> `TextDecoder`). Uses `requestAnimationFrame` frame-throttling (~60fps) to eliminate UI lag during rapid token delivery. Supports in-flight cancellation while preserving partial summaries.
* **`src/components/InlineResult.jsx`**: Renders markdown output, streaming status indicators, and model reasoning tags.

### Keyboard Shortcuts

* <kbd>Ctrl</kbd> + <kbd>Enter</kbd>: Submit active form and generate summary.
* <kbd>Ctrl</kbd> + <kbd>C</kbd>: Cancel active generation and keep streamed tokens as a `· partial` result.
* <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>C</kbd>: Copy current YouTube URL to clipboard.
