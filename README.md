<!-- SPDX-License-Identifier: Apache-2.0
     Copyright (c) 2026 Jiyong Youn (hletrd), Xylolabs Inc. -->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/XylolabsInc/dx-open-runtime/main/assets/xylolabs-lockup-dark.svg">
    <img src="https://raw.githubusercontent.com/XylolabsInc/dx-open-runtime/main/assets/xylolabs-lockup.svg" alt="Xylolabs" width="320">
  </picture>
</p>

<h1 align="center">Xylolabs Knowledge Engine</h1>

<p align="center"><b>Team chat and documents in one searchable knowledge base</b></p>

<p align="center">
  <a href="docs/reference.md">Reference</a> ·
  <a href="docs/setup.md">Setup</a> ·
  <a href="docs/datasource-setup-guide.md">Data sources</a> ·
  <a href="docs/architecture.md">Architecture</a> ·
  <a href="docs/slack-bot.md">Slack bot</a> ·
  <a href="https://github.com/XylolabsInc/Xylolabs-Knowledge-Engine/actions/workflows/ci.yml">CI</a>
</p>

Go 1.26+ service that ingests Slack, Discord, Google Workspace, and Notion into SQLite FTS5 (`modernc.org/sqlite`, zero CGO), curates structured markdown into a Git knowledge repo (`kb-gen`), and serves Slack/Discord bots, a web console, and a REST API.

## Overview

| Component | Role |
| --- | --- |
| Connectors | Slack (Socket Mode), Discord (gateway), Google Workspace (Drive/Docs/Sheets/Slides/Calendar), Notion; auto-enabled when credentials are set in `.env`. |
| Extraction & storage | Extracts text from PDFs, images (Gemini vision), Office files, and URLs into SQLite FTS5; `kb-gen` writes curated markdown to Git. |
| Interfaces | Slack and Discord bots grounded in the markdown KB (with optional Gemini tool calls for Drive/Notion writes), web console, and REST API. |

## Quick start

Requires Go 1.26+ (or Docker).

```sh
git clone https://github.com/XylolabsInc/Xylolabs-Knowledge-Engine.git
cd Xylolabs-Knowledge-Engine
cp .env.example .env
# Fill credentials for the connectors you want (see docs/datasource-setup-guide.md)

make build && make run
# Or: make docker

curl http://localhost:8080/health
```

Mention the bot in Slack or Discord to query the knowledge base, or run `go test -race ./...` to verify locally.

## Documentation

- [docs/reference.md](docs/reference.md): environment variables, REST API, web console, bot scopes, SQLite schema, scripts, Docker, and development conventions
- [docs/datasource-setup-guide.md](docs/datasource-setup-guide.md): Slack, Discord, Google Workspace, and Notion credentials
- [docs/setup.md](docs/setup.md): step-by-step deployment guide
- [docs/architecture.md](docs/architecture.md): architecture and data flow ([diagram](docs/architecture-diagram.svg))
- [docs/slack-bot.md](docs/slack-bot.md): Slack bot setup and usage
- [plugins/daouoffice/README.md](plugins/daouoffice/README.md): optional DaouOffice plugin

## License

[Apache-2.0](LICENSE). Copyright (c) 2026 Jiyong Youn (hletrd), Xylolabs Inc.
