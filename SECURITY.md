# Security Policy

**TITAN** is a self-hosted AI workspace (fork of [Odysseus](https://github.com/pewdiepie-archdaemon/odysseus)) with privileged local capabilities. Do not run it as a public, unauthenticated service.

## Supported versions

Security fixes are handled on the **`dev`** branch.

## Deployment guidance

- Keep `AUTH_ENABLED=true` for any network-accessible deployment.
- Keep `LOCALHOST_BYPASS=false` outside local development.
- Set `SECURE_COOKIES=true` when TITAN is served through HTTPS behind a trusted reverse proxy.
- Put the authenticated web/API entrypoint behind a reverse proxy or private access layer (Cloudflare Access, Tailscale, VPN, etc.).
- Keep ChromaDB, SearXNG, ntfy, Ollama, vLLM, llama.cpp, databases, and raw model/provider APIs **internal-only**.
- Protect `.env`, `docker-compose.override.yml`, `data/`, `logs/`, uploads, generated media, backups, auth/session files, database files, and API tokens.
- Disable open signup unless you intentionally want new accounts.
- Restrict high-risk agent tools (shell, Python, file I/O, email, MCP, settings, tokens, model serving) to admins where possible.
- Rotate API keys, webhook secrets, and internal tokens if they appear in logs, screenshots, or shared chats.
- Common internal-only ports: app **`7000`**, SearXNG `8080`, ntfy `8091`, ChromaDB `8100`, Ollama `11434`, local model APIs `8000–8020`.

## Publishing this repository

Before pushing software to GitHub, verify nothing personal or secret is staged:

```bash
git status --short
git check-ignore -v .env data/auth.json data/app.db logs/compound.log
git grep -n -I -E "(sk-[A-Za-z0-9_-]{20,}|xox[baprs]-|AIza[0-9A-Za-z_-]{20,}|Bearer [A-Za-z0-9._~+/-]{20,})" -- . ':!static/lib/**' ':!package-lock.json'
```

**Never commit:** live `.env` values, `docker-compose.override.yml`, `data/` contents, databases, uploads, generated media, logs, backups, auth files, API keys, password hashes, Vault paths, or personal documents.

Only source, tests, static assets, `.env.example`, and sanitized templates such as `docker-compose.override.example.yml` belong in Git.

## Reporting

Report vulnerabilities privately via GitHub security advisories on this repository, or open a minimal issue without exploit details.
