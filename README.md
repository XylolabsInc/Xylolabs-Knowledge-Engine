<!-- SPDX-License-Identifier: Apache-2.0
     Copyright (c) 2026 Jiyong Youn (hletrd), Xylolabs Inc. -->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/XylolabsInc/dx-open-runtime/main/assets/xylolabs-lockup-dark.svg">
    <img src="https://raw.githubusercontent.com/XylolabsInc/dx-open-runtime/main/assets/xylolabs-lockup.svg" alt="Xylolabs" width="320">
  </picture>
</p>

<h1 align="center">Xylolabs Knowledge Engine</h1>

<p align="center">
  <a href="https://github.com/XylolabsInc/Xylolabs-Knowledge-Engine/releases"><img src="https://img.shields.io/github/v/release/XylolabsInc/Xylolabs-Knowledge-Engine?color=007ec6" alt="Latest release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-555555" alt="Apache-2.0 license"></a>
  <a href="go.mod"><img src="https://img.shields.io/badge/Go-1.26.1%2B-007ec6" alt="Go 1.26.1 or newer"></a>
  <a href="docs/setup.md"><img src="https://img.shields.io/badge/docs-read-007ec6" alt="Documentation"></a>
</p>

Search messages and documents from Slack, Discord, Google Workspace, and Notion in one SQLite knowledge base. Ask it through a Slack or Discord bot, a web console or a REST API.

[Setup guide](docs/setup.md) · [Xylolabs](https://xylolabs.com)

## Quickstart for humans

You need Git, make, curl and [Go](https://go.dev/doc/install) 1.26.1 or newer. Build the server and start it with an empty database; it needs no accounts or keys for this:

```sh
git clone --branch v0.1.1 --depth 1 https://github.com/XylolabsInc/Xylolabs-Knowledge-Engine.git
cd Xylolabs-Knowledge-Engine
make build
./bin/xylolabs-kb > kb.log 2>&1 &
sleep 5
curl -s http://localhost:8080/health
```

```text
{"checks":{"database":"ok"},"status":"ok","time":"2026-12-23T12:12:40Z"}
```

Stop it with `kill %1`. To load your own data, copy the example settings and fill in the services you use. Each one turns on when its credentials are set:

```sh
cp .env.example .env     # then edit .env
mkdir -p data
set -a; . ./.env; set +a
make run
```

With Docker, `make docker` reads `.env` itself. The [credentials guide](docs/datasource-setup-guide.md) shows where to get each token, and the [setup guide](docs/setup.md) goes through a full deployment.

## Quickstart for agents

Start Claude Code, Codex or another coding agent in an empty folder and paste this:

```text
Set up https://github.com/XylolabsInc/Xylolabs-Knowledge-Engine for me.
Read README.md, AGENTS.md and docs/agent-quickstart.md there first, then follow
docs/agent-quickstart.md. Show me the real output of the smoke test. It should end with:
{"checks":{"database":"ok"},"status":"ok"
Ask me before you use sudo, connect to any service or need a token.
```

[docs/agent-quickstart.md](docs/agent-quickstart.md) has the host checks, install steps with fixed versions and fixes for common errors.

## Overview

| Component | Role |
| --- | --- |
| Connectors | Slack (Socket Mode), Discord (gateway), Google Workspace (Drive/Docs/Sheets/Slides/Calendar), Notion; auto-enabled when credentials are set in `.env`. |
| Extraction & storage | Extracts text from PDFs, images (Gemini vision), Office files, and URLs into SQLite FTS5; `kb-gen` writes curated markdown to Git. |
| Interfaces | Slack and Discord bots grounded in the markdown KB (with optional Gemini tool calls for Drive/Notion writes), web console, and REST API. |

## Documentation

- [docs/reference.md](docs/reference.md): environment variables, REST API, web console, bot scopes, SQLite schema, scripts, Docker, and development conventions
- [docs/datasource-setup-guide.md](docs/datasource-setup-guide.md): Slack, Discord, Google Workspace, and Notion credentials
- [docs/setup.md](docs/setup.md): step-by-step deployment guide
- [docs/architecture.md](docs/architecture.md): architecture and data flow ([diagram](docs/architecture-diagram.svg))
- [docs/slack-bot.md](docs/slack-bot.md): Slack bot setup and usage
- [plugins/daouoffice/README.md](plugins/daouoffice/README.md): optional DaouOffice plugin

## License

[Apache-2.0](LICENSE). Copyright (c) 2026 Jiyong Youn (hletrd), Xylolabs Inc.
