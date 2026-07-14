# Contributing to TITAN

Thanks for your interest. **TITAN** is a personal fork of [Odysseus](https://github.com/pewdiepie-archdaemon/odysseus) maintained by Fugarius. Upstream Odysseus has its own contribution flow; changes here land in **this** repository only.

## Branch model

- **`dev`** — active development branch (default for this repo).
- Do **not** open pull requests against upstream Odysseus unless you intentionally contribute back to the original project.

## Before you start

- Search existing issues before opening a duplicate.
- Prefer one focused change per pull request.
- Large features: open an issue first and describe the approach.

## Setup

Docker is the recommended path:

```bash
git clone https://github.com/lukasfuscic19/Titan.git
cd Titan
cp .env.example .env
docker compose up -d --build
```

Local dev overlays (bind mounts, tokens, Vault paths) belong in **`docker-compose.override.yml`** on your machine only. Use `docker-compose.override.example.yml` as a template — **never commit** the real override file.

Manual Python development (3.11+):

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python -m uvicorn app:app --host 127.0.0.1 --port 7000
```

## Running checks

Run the smallest relevant checks for your change:

```bash
python -m pytest
python -m py_compile app.py routes/*.py src/*.py
node --check static/js/<file-you-changed>.js
```

For Docker-related changes:

```bash
docker compose config
docker compose up -d --build
docker compose logs --tail=120 odysseus
```

Mention what you ran in the pull request description.

## Pull requests

Include:

- What changed and why.
- Manual test steps or pytest output from the running app.
- Screenshots for UI changes (desktop and mobile when relevant).

Keep PRs small and reviewable.

## Style and visual changes

TITAN has an intentional visual language (dark theme, Fira Code, inline SVG icons — no emoji in UI). Before UI changes:

1. Run the app locally and verify in a browser.
2. Reuse existing CSS variables and component classes.
3. Attach screenshots in the PR.

## Code conventions

- **Paths:** use named constants from `src/constants.py` — do not hardcode `/app/...` or relative `data/` strings.
- **Internal URLs:** use `internal_api_base()` from `src.constants`, not bare `http://localhost:7000`.
- **Commits:** Conventional Commits (`fix(scope): …`, `feat(fugassa): …`, etc.).

## Security

Do not post secrets, API keys, personal documents, or live `.env` values in issues or PRs. See [SECURITY.md](SECURITY.md).
