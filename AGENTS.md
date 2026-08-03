# AGENTS.md

Guidance for AI agents working in this repository.

## Repository status

**brijwasi-website** is currently a **greenfield placeholder**. The only tracked file is `README.md`. There is no application source, package manifest, Docker setup, CI configuration, or test suite yet.

When application code is added, update this file with stack-specific commands (install, lint, test, dev server).

## Cursor Cloud specific instructions

### Overview

There are **no runnable services** in this repository today. The VM is pre-equipped with common tooling (Node.js via nvm, Python 3, git). No dependency installation is required until a stack is chosen and committed.

### Services

| Service | Required? | Notes |
|---------|-----------|-------|
| Web frontend | No (not implemented) | No `package.json`, static assets, or framework config |
| API / backend | No (not implemented) | No server code |
| Database | No (not implemented) | No DB config or migrations |
| Docker Compose | No (not implemented) | No `docker-compose.yml` |

### Lint / test / build / run

Not applicable until application code exists. Once a stack is added, document the exact commands here, for example:

- **Lint:** `npm run lint` (or project equivalent)
- **Test:** `npm test`
- **Dev:** `npm run dev`

### Gotchas

- Do not assume a framework (React, Next.js, etc.) until manifests and config files exist in the repo.
- The repository name suggests a website; confirm the chosen stack with the user or existing docs before scaffolding.
- `git` remote: `github.com/luxesliceamz-byte/brijwasi-website`, default branch `main`.
