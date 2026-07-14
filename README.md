<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/titan-wordmark-dark.svg">
    <img src="docs/titan-wordmark.svg" alt="TITAN by Fugarius" width="280">
  </picture>
</p>

<p align="center">
  Self-hosted AI workspace — chat, agents, documents, image pipeline, and <strong>Fugassa</strong> (D&amp;D campaign engine).
</p>

<p align="center">
  <a href="#quick-start">Quick Start</a> ·
  <a href="docs/setup.md">Setup</a> ·
  <a href="CONTRIBUTING.md">Contributing</a> ·
  <a href="CONTRIBUTORS.md">Contributors</a>
</p>

<p align="center">
  Forked from <a href="https://github.com/pewdiepie-archdaemon/odysseus">Odysseus</a> (AGPL-3.0). Credits: <a href="CONTRIBUTORS.md">Contributors</a> · <a href="ACKNOWLEDGMENTS.md">Acknowledgments</a>.
</p>

---

## Quick Start

```bash
git clone https://github.com/lukasfuscic19/Titan.git
cd Titan
cp .env.example .env
docker compose up -d --build
```

Open `http://localhost:7000` when the containers are healthy. The first admin password is printed in `docker compose logs odysseus`.

For GPU notes, native installs, HTTPS, and local dev overlays see [docs/setup.md](docs/setup.md). Copy `docker-compose.override.example.yml` to `docker-compose.override.yml` only on your machine — never commit it.

## What TITAN adds

On top of the Odysseus workspace baseline:

- **TITAN UI** — rebrand, icon rail, model hub, scheduler panel, image studio wiring.
- **Image pipeline** — sd.cpp scheduler integration, ControlNet, gallery provenance.
- **Fugassa** — D&amp;D 5e campaign wizard, gameplay HUD, TTS (Supertonic), asset jobs.
- **TTS** — Supertonic pipeline and voice manifest for GM narration.

## Features (workspace)

- **Chat + Agents** — local/API models, tools, MCP, files, shell, skills, memory.
- **Documents, Email, Notes, Tasks, Calendar** — writing-first editor, IMAP/SMTP, CalDAV.
- **Research + Compare** — multi-step web research, blind model comparison.
- **Gallery + Image editor** — generation, edits, themes, uploads, sessions, 2FA.

## Contributing

This is a personal fork. See [CONTRIBUTING.md](CONTRIBUTING.md) for branch model and checks. People and upstream credits: [CONTRIBUTORS.md](CONTRIBUTORS.md).

## Security

TITAN is a self-hosted workspace with powerful local tools. Keep auth enabled, keep private data out of Git (`data/` is gitignored), and do not expose raw model/service ports publicly. Details in [SECURITY.md](SECURITY.md) and [docs/setup.md](docs/setup.md#security-notes).

## License

AGPL-3.0-or-later — see [LICENSE](LICENSE) and [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md).
