# TITAN Setup Guide

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="titan-wordmark-dark.svg">
    <img src="titan-wordmark.svg" alt="TITAN by Fugarius" width="260">
  </picture>
</p>

Detailed install, deployment, model stack, and configuration for **TITAN** (by Fugarius) — a fork of [Odysseus](https://github.com/pewdiepie-archdaemon/odysseus) with Model Hub, VRAM scheduler, image pipeline, and **Fugassa** (D&D campaign engine).

Most day-to-day setup happens inside the app (**Settings**, **Model Hub**, **VRAM Scheduler**). Use `.env` for deployment defaults and `data/titan-models.yaml` for local model catalogs (gitignored — see [example catalog](titan-models.example.yaml)).

---

## Quick Start

**Branch:** `dev` on https://github.com/lukasfuscic19/Titan

Defaults work out of the box for the workspace shell. Image generation, Fugassa, and local LLM serving need the **host stack** (titan-scheduler + launch scripts) described below.

On first boot TITAN creates an admin account (`admin` unless `ODYSSEUS_ADMIN_USER` is set) and prints a temporary password in the terminal. For Docker: `docker compose logs odysseus`.

### Docker (workspace — recommended baseline)

```bash
git clone https://github.com/lukasfuscic19/Titan.git
cd Titan
cp .env.example .env
docker compose up -d --build
```

Open `http://localhost:7000`. Compose binds the UI to `127.0.0.1` by default. Change `APP_PORT` in `.env` if 7000 is taken. Set `APP_BIND=0.0.0.0` only when you intentionally want LAN/reverse-proxy access.

**Optional extras in the image** (PDF viewer, Office extraction, Fugassa TTS, STT, DDG search — includes AGPL PyMuPDF):

```bash
docker compose build --build-arg INSTALL_OPTIONAL=true
docker compose up -d
```

### Local dev overlay (TITAN UI + hot reload)

Copy the template and adjust paths on your machine only:

```bash
cp docker-compose.override.example.yml docker-compose.override.yml
```

Never commit `docker-compose.override.yml` (Vault mounts, tokens, personal paths).

### Full TITAN stack (chat + images + Fugassa)

TITAN splits the stack:

| Component | Where it runs | Port |
|-----------|---------------|------|
| TITAN web app | Docker (`odysseus` service) | `7000` |
| ChromaDB, SearXNG, ntfy | Docker | `8100`, `8080`, `8091` |
| **titan-scheduler** (VRAM / Model Hub backend) | **Host** | `8150` |
| llama.cpp / sd.cpp (LLM + SD) | **Host** (systemd or launch scripts) | `8000+` |

1. Start Docker workspace (above).
2. Run **titan-scheduler** on the host (`http://127.0.0.1:8150/health`).
3. Copy [docs/titan-models.example.yaml](titan-models.example.yaml) → `data/titan-models.yaml` and fix launchers/paths.
4. Enable `docker-compose.override.yml` env: `TITAN_SCHEDULER_URL`, `TITAN_IMAGE_VIA_SCHEDULER`, `TITAN_MODELS_CONFIG`, `TITAN_SD_DIR`.
5. Open **Model Hub** (sidebar) to download/load models; **VRAM Scheduler** for GPU status.

See also: [ControlNet](CONTROLNET.md), [Fugassa TTS plan](fugassa-tts-plan.md), [identity backends removal](IDENTITY_REMOVAL_IPADAPTER_PHOTOMAKER.md).

### Native Linux / macOS (app only)

```bash
git clone https://github.com/lukasfuscic19/Titan.git
cd Titan
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pip install -r requirements-optional.txt   # recommended for full TITAN features
python setup.py
python -m uvicorn app:app --host 127.0.0.1 --port 7000
```

**Requirements:** Python **3.11+**. Optional: `tmux` if you still use legacy Cookbook download paths (TITAN Model Hub replaces Cookbook serve).

### Apple Silicon

Docker on macOS cannot use Metal. For GPU-accelerated local models on M-series Macs, run TITAN natively:

```bash
./start-macos.sh
```

Default URL: `http://127.0.0.1:7860` (port 7860 avoids macOS AirPlay on 7000). Keep `AUTH_ENABLED=true` before binding outside loopback.

### Native Windows

```powershell
git clone https://github.com/lukasfuscic19/Titan.git
cd Titan
powershell -ExecutionPolicy Bypass -File .\launch-windows.ps1
```

For local models on Windows, [Ollama](https://ollama.com/download) is the easiest path — add `http://localhost:11434/v1` in **Settings**. Full titan-scheduler + sd.cpp stack is Linux-first.

---

## Python requirements

### Core (`requirements.txt`) — installed by default

| Package | Purpose |
|---------|---------|
| `fastapi`, `uvicorn`, `python-multipart` | Web server |
| `python-dotenv`, `pydantic`, `pydantic-settings` | Config & validation |
| `httpx`, `httpx2` | HTTP client (runtime + test client) |
| `SQLAlchemy` | Database ORM |
| `pypdf`, `beautifulsoup4`, `charset-normalizer` | Document/HTML parsing |
| `numpy` | Numeric helpers |
| `chromadb-client` | Vector store HTTP client (talks to bundled ChromaDB) |
| `fastembed` | Local ONNX embeddings (RAG, semantic memory, tool selection) |
| `sqlite-vec` | Fugassa per-save semantic recall (`vec0` in game.db) |
| `youtube-transcript-api` | YouTube transcript fetch |
| `markdown`, `nh3` | Research report rendering + HTML sanitization |
| `icalendar`, `python-dateutil`, `caldav` | Calendar import/export & CalDAV sync |
| `cryptography`, `bcrypt`, `pyotp`, `qrcode[pil]` | Secrets, auth, 2FA |
| `mcp` | Model Context Protocol |
| `croniter` | Scheduled tasks |
| `pytest`, `pytest-asyncio` | Test suite |

Install:

```bash
pip install -r requirements.txt
```

### Optional (`requirements-optional.txt`) — feature unlocks

Recommended for a **full TITAN** install (Fugassa TTS, STT, Office docs, PDF forms, DDG search):

| Package | Feature |
|---------|---------|
| `faster-whisper` | Local speech-to-text (microphone → text). Optional `torch` for CUDA STT. |
| `ddgs` | DuckDuckGo search provider |
| `PyMuPDF` | PDF page rendering & form filling (**AGPL-3.0** — see [ACKNOWLEDGMENTS.md](../ACKNOWLEDGMENTS.md)) |
| `markitdown[docx,pptx,xlsx,xls]` | Office/EPUB → Markdown extraction for attachments & RAG |
| `sherpa-onnx` | **Fugassa GM narration** (Supertonic-3 TTS, CPU-only) |

Install:

```bash
pip install -r requirements-optional.txt
```

Docker one-liner: `docker compose build --build-arg INSTALL_OPTIONAL=true`

### Faster installs with uv (optional)

```bash
uv venv venv --python 3.13
uv pip install -r requirements.txt -r requirements-optional.txt
python setup.py
```

Reproducible lockfile: `uv pip compile requirements.txt -o requirements.lock` then `uv pip sync requirements.lock`.

---

## Recommended models

Catalog lives in **`data/titan-models.yaml`** (local, gitignored). Start from [titan-models.example.yaml](titan-models.example.yaml).

Download via **Model Hub** (sidebar) or configure entries manually. VRAM figures are approximate — adjust `vram_mb` for your GPU.

### LLM roles (chat & agents)

| Role | Recommended model | Format | VRAM (typ.) | Notes |
|------|-------------------|--------|-------------|-------|
| **General** (default chat, tools, Fugassa GM) | Qwen3 8B–35B Instruct | GGUF Q4_K_M+ | 6–16 GB | Native tool calling on Qwen3+ |
| **Vision** | Gemma 4 12B IT + mmproj | GGUF + mmproj | ~12 GB | Multimodal chat, image understanding |
| **Task / utility** | Same as general or smaller Qwen3 / Llama 3.1 8B | GGUF | 4–8 GB | Background jobs, tidying |
| **Research** | Larger context model or API endpoint | GGUF / API | varies | Long reports; can be remote |
| **Embeddings** (built-in) | `sentence-transformers/all-MiniLM-L6-v2` | ONNX via fastembed | CPU ~50 MB | Auto-download on first use; override with `EMBEDDING_URL` |

Load/unload is handled by **titan-scheduler** + Model Hub — not legacy Cookbook `serve_model`.

### Stable Diffusion (image gen & Fugassa scenes)

Used by `generate_image`, Image Studio, and Fugassa asset jobs via **sd.cpp** on the host:

| Style ID | Checkpoint | Prompt style | VRAM (typ.) |
|----------|------------|--------------|-------------|
| `realistic` | **ThisIsReal SDXL v3.0** | Tag-style descriptors | ~8 GB |
| `anime` | **Nova Anime XL IL v19** | Danbooru-style tags | ~7.5 GB |
| `pixelart` | **Pixel Storm XL v1.0** | Pixel-art tags | ~7.5 GB |
| `krea` | **Dark Beast KREA 2** | Natural-language prose, CFG≈1, ~12 steps | ~12 GB + aux encoders |

Store checkpoints under `data/sd-models/`. KREA needs bundled `llm_path` + `vae_path` (see example yaml).

**ControlNet (optional):** SDXL Canny for Fugassa scene refinement — convert with `scripts/convert_sdxl_controlnet_for_sdcpp.py`. See [CONTROLNET.md](CONTROLNET.md).

### TTS (Fugassa GM narration)

| Model | Engine | Size | Languages | VRAM |
|-------|--------|------|-----------|------|
| **Supertonic-3** (recommended) | sherpa-onnx | ~123 MB | en, cs, uk | **0** (CPU) |
| Piper voices (optional) | sherpa-onnx | ~13–20 MB each | per voice | CPU |

Preset in Model Hub: **Fugassa TTS (Supertonic-3)**. Without `sherpa-onnx` + model, Fugassa TTS is skipped (no fallback).

### API providers (no local VRAM)

Configure in **Settings → Providers**: OpenAI, Anthropic, Google, Groq, Together, etc. TITAN discovers models from OpenAI-compatible endpoints (`LLM_HOST`, `LLM_HOSTS`, Ollama, LM Studio).

---

## Docker bundled services

Compose starts TITAN, ChromaDB, SearXNG, and ntfy on loopback by default.

```bash
docker compose ps
docker compose logs --tail=120 odysseus
curl -s http://127.0.0.1:8150/health    # host scheduler (when running)
```

**Storage:** `./data/huggingface` (HF cache), `./data/local` (legacy Cookbook CLIs), `./data/sd-models`, `./data/tts_models`, `./data/app.db` — all gitignored.

**Host Ollama from Docker:**

```text
http://host.docker.internal:11434/v1
```

Run Ollama with `OLLAMA_HOST=0.0.0.0:11434 ollama serve`.

---

## GPU (Docker)

CPU-only works; local LLM/SD performance needs GPU passthrough on the host scheduler side.

```bash
scripts/check-docker-gpu.sh                    # NVIDIA diagnostic
scripts/check-docker-amd-gpu.sh              # AMD diagnostic
```

Enable NVIDIA overlay in `.env`:

```bash
COMPOSE_FILE=docker-compose.yml:docker/gpu.nvidia.yml
```

Verify: `docker compose exec odysseus nvidia-smi -L`

> GPU passthrough ≠ CUDA-enabled llama.cpp build. If Cookbook/scheduler logs show missing `cudart`, reinstall the serve engine via Model Hub dependencies.

---

## Troubleshooting

### ChromaDB HTTP-only fallback

If `chromadb-client` conflicts with full `chromadb`:

```bash
./venv/bin/pip uninstall chromadb-client -y
./venv/bin/pip install --force-reinstall chromadb
```

(TITAN ships `chromadb-client` by default — only needed when running embedded ChromaDB natively.)

### Image gen returns scheduler errors

1. `curl http://127.0.0.1:8150/health`
2. Check `TITAN_SCHEDULER_URL` in override (Docker: `http://host.docker.internal:8150`)
3. Confirm SD checkpoint paths in `data/titan-models.yaml` match files on disk
4. VRAM Scheduler → **Služby** tab: load SD profile

### Fugassa TTS silent

1. `pip install sherpa-onnx` (or `INSTALL_OPTIONAL=true` Docker build)
2. Model Hub → TTS → download Supertonic-3
3. Pause menu → Audio → pick language & voice

### Outlook / Office 365 email

IMAP password auth usually fails — see [email-outlook.md](email-outlook.md).

---

## Security Notes

TITAN is a self-hosted admin console (shell, MCP, email, vault, model serving). See [SECURITY.md](../SECURITY.md).

- Keep `AUTH_ENABLED=true`, `LOCALHOST_BYPASS=false` outside dev.
- Never commit `.env`, `docker-compose.override.yml`, or anything under `data/`.
- Expose only the authenticated web entrypoint — keep ChromaDB, SearXNG, scheduler, and raw model ports internal.

| Port | Service |
|------|---------|
| `7000` | TITAN web app |
| `8150` | titan-scheduler (host) |
| `8080` | SearXNG |
| `8091` | ntfy |
| `8100` | ChromaDB |
| `8000–8020` | Local LLM/SD APIs |

---

## Configuration

### Key `.env` variables

| Variable | Default | Description |
|----------|---------|-------------|
| `APP_BIND` / `APP_PORT` | `127.0.0.1` / `7000` | Docker UI bind |
| `AUTH_ENABLED` | `true` | Login required |
| `DATABASE_URL` | `sqlite:///./data/app.db` | SQLite path |
| `CHROMADB_HOST` / `CHROMADB_PORT` | `localhost` / `8100` | Vector store (Docker overrides) |
| `SEARXNG_INSTANCE` | `http://localhost:8080` | Web search |
| `EMBEDDING_URL` | — | Optional remote embeddings API |
| `FASTEMBED_MODEL` | `all-MiniLM-L6-v2` | Local embedding model name |

### TITAN-specific (usually in `docker-compose.override.yml`)

| Variable | Example | Description |
|----------|---------|-------------|
| `TITAN_SCHEDULER_URL` | `http://host.docker.internal:8150` | VRAM scheduler API |
| `TITAN_IMAGE_VIA_SCHEDULER` | `true` | Route image gen through scheduler |
| `TITAN_MODELS_CONFIG` | `/app/data/titan-models.yaml` | Model catalog path |
| `TITAN_SD_DIR` | `/app/data/sd-models` | SD checkpoints mount |
| `TITAN_HOST_DATA_DIR` | `./data` | Host data root for path resolution |

Upload limits (`ODYSSEUS_*_MAX_BYTES`) — see `.env.example`.

---

## Architecture

```
app.py                     # FastAPI entry
core/                      # auth, database, middleware
src/                       # llm_core, agent_loop, tools
routes/                    # chat, documents, titan hub/scheduler proxies
titan/                     # image pipeline, Fugassa, hub config patches
services/                  # memory, search, TTS (Supertonic)
static/                    # TITAN UI (titanNavChrome, modelHub, fugassa/)
docs/                      # this guide + Fugassa/ControlNet plans
```

**Data (gitignored):** `data/app.db`, sessions, `memory.json`, uploads, `personal_docs/`, `chroma/`, `titan-models.yaml`, SD/TTS model files.

Backup: [backup-restore.md](backup-restore.md).

---

## Contributing

See [CONTRIBUTING.md](../CONTRIBUTING.md). Upstream Odysseus docs remain useful for shared subsystems; TITAN-specific behavior is documented here and in `docs/fugassa-*.md`.
