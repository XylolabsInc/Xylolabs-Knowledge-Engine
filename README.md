<!-- SPDX-License-Identifier: Apache-2.0
     Copyright (c) 2026 Jiyong Youn (hletrd), Xylolabs Inc. -->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/XylolabsInc/dx-open-runtime/main/assets/xylolabs-lockup-dark.svg">
    <img src="https://raw.githubusercontent.com/XylolabsInc/dx-open-runtime/main/assets/xylolabs-lockup.svg" alt="Xylolabs" width="320">
  </picture>
</p>

<h1 align="center">Xylolabs Knowledge Engine</h1>

Search messages and documents from Slack, Discord, Google Workspace, and Notion in one SQLite knowledge base. Export the source credentials listed in `.env.example` (see the [setup guide](docs/setup.md)), then start the service.

```sh
make run
```

The [document list API](docs/reference.md#list-documents) returned 1,000 records in one page when queried with its maximum page size against a larger SQLite test dataset, newest first.

[Hugging Face collection](https://huggingface.co/collections/Xylolabs/recent-frontier-releases-6b0445748de2afad46cab424) · [Xylolabs](https://xylolabs.com)

## Overview

| Component | Role |
| --- | --- |
| Connectors | Slack (Socket Mode), Discord (gateway), Google Workspace (Drive/Docs/Sheets/Slides/Calendar), Notion; auto-enabled when credentials are set in `.env`. |
| Extraction & storage | Extracts text from PDFs, images (Gemini vision), Office files, and URLs into SQLite FTS5; `kb-gen` writes curated markdown to Git. |
| Interfaces | Slack and Discord bots grounded in the markdown KB (with optional Gemini tool calls for Drive/Notion writes), web console, and REST API. |

## Quickstart

The service pulls messages and documents from the connectors you configure into one SQLite FTS5 database and answers questions about them through Slack, Discord, a web console and a REST API.

1. Install Go 1.26.1 or newer, or use Docker instead.
2. Clone the repository (`git clone --branch v0.1.1 --depth 1 https://github.com/XylolabsInc/Xylolabs-Knowledge-Engine.git`) and run `make build` to get `bin/xylolabs-kb`.
3. Copy `.env.example` to `.env` and fill in the connectors you want; each one turns on when its credentials are set.
4. Start it with `make docker`, or load `.env` into the shell (`set -a; . ./.env; set +a`) and run `make run`. `curl http://localhost:8080/health` checks that it is up, and `make test` runs the test suite.

[docs/setup.md](docs/setup.md) walks through a full deployment.

[docs/agent-quickstart.md](docs/agent-quickstart.md) has a prompt for coding agents, the host checks and the common failures.

## Documentation

- [docs/reference.md](docs/reference.md): environment variables, REST API, web console, bot scopes, SQLite schema, scripts, Docker, and development conventions
- [docs/datasource-setup-guide.md](docs/datasource-setup-guide.md): Slack, Discord, Google Workspace, and Notion credentials
- [docs/setup.md](docs/setup.md): step-by-step deployment guide
- [docs/architecture.md](docs/architecture.md): architecture and data flow ([diagram](docs/architecture-diagram.svg))
- [docs/slack-bot.md](docs/slack-bot.md): Slack bot setup and usage
- [plugins/daouoffice/README.md](plugins/daouoffice/README.md): optional DaouOffice plugin

## License

[Apache-2.0](LICENSE). Copyright (c) 2026 Jiyong Youn (hletrd), Xylolabs Inc.
