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

## How to start with agents

Start Claude Code, Codex, Antigravity or another coding agent in an empty folder and paste this:

```text
Set up https://github.com/XylolabsInc/Xylolabs-Knowledge-Engine for me.
1. Read its README.md and AGENTS.md on GitHub first; the quickstart clones the repository itself.
2. Run the prerequisite checks and tell me what is missing before you install anything.
3. Follow "Quickstart (for agents)" in the README with the release it names: start the server on a temporary database. Note: do not create or read any credentials.
4. Run the smoke test. It should end with:
   {"checks":{"database":"ok"},"status":"ok"
5. Show me the real output, say whether it matches, and list what you installed and where.
Ask me before you use sudo, connect to any service or need a token.
```

Then ask for what you need, for example:

- "Walk me through connecting one Slack workspace, and tell me which tokens I have to create myself."
- "Load a folder of PDFs and answer a question from them."

The smoke test needs no credentials. Connecting Slack, Discord, Google or Notion needs your tokens: put them in `.env` yourself instead of pasting them into the chat. While cloning a release, git may warn that the tag "is not a commit"; that is harmless. [AGENTS.md](AGENTS.md) has the rules for working on the code.

## Overview

| Component | Role |
| --- | --- |
| Connectors | Slack (Socket Mode), Discord (gateway), Google Workspace (Drive/Docs/Sheets/Slides/Calendar), Notion; auto-enabled when credentials are set in `.env`. |
| Extraction & storage | Extracts text from PDFs, images (Gemini vision), Office files, and URLs into SQLite FTS5; `kb-gen` writes curated markdown to Git. |
| Interfaces | Slack and Discord bots grounded in the markdown KB (with optional Gemini tool calls for Drive/Notion writes), web console, and REST API. |

## Quickstart (for agents)

```sh
uname -sm      # Linux x86_64; any Go target works, the build needs no cgo (SQLite is modernc.org/sqlite)
go version     # go1.26.1 or newer (go.mod: go 1.26.1); go1.27.5 builds it
df -Pk . | awk 'NR==2 {print ($4 >= 4194304) ? "disk-ok" : "need 4 GiB"}'   # disk-ok; module and build caches
```

Install release v0.1.1 (modules pinned by `go.sum`):

```sh
git clone --branch v0.1.1 --depth 1 https://github.com/XylolabsInc/Xylolabs-Knowledge-Engine.git
cd Xylolabs-Knowledge-Engine
go mod download
make build     # bin/xylolabs-kb
```

Smoke test, no credentials: start the server on a temporary database and read `/health`.

```sh
D=$(mktemp -d)
DB_PATH="$D/kb.db" ATTACHMENT_PATH="$D/attachments" API_HOST=127.0.0.1 API_PORT=18080 ./bin/xylolabs-kb > "$D/kb.log" 2>&1 &
PID=$!
curl -s --retry 30 --retry-connrefused --retry-delay 1 http://127.0.0.1:18080/health | cut -d, -f1-2
# {"checks":{"database":"ok"},"status":"ok"
kill "$PID"
```

Needs credentials. The binary reads only its environment: `make run` and `./bin/xylolabs-kb` ignore `.env`, while Docker Compose (`env_file: .env`) and the systemd unit (`EnvironmentFile=/opt/xylolabs-kb/.env`) load it.

```sh
cp .env.example .env   # fill in the connectors you want (docs/datasource-setup-guide.md)
mkdir -p data && set -a && . ./.env && set +a && make run   # or: make docker
```

Common failures:

- `config warning: DB_PATH directory "..." does not exist`, then `unable to open database file: out of memory (14)` → create the directory first; the server does not.
- `bind: address already in use` in the `api server failed` log line → set `API_PORT` to a free port.
- `"msg":"llm client disabled (missing API key)"` with a key in `.env` → run `set -a; . ./.env; set +a` first, or use Docker Compose.
- `"status":"degraded"` with HTTP 503 from `/health` → `KB_REPO_DIR` points at a missing directory.

Outputs: `make build` writes `bin/xylolabs-kb`. The SQLite database is `DB_PATH` (default `xylolabs-kb.db` in the working directory) and files go to `ATTACHMENT_PATH` (default `attachments/`). Logs are JSON lines on stdout. Docker Compose keeps both in the `kb-data` volume at `/data`. Go caches modules in `$(go env GOMODCACHE)` and builds in `$(go env GOCACHE)`.

### Slow start (for humans)

The service pulls messages and documents from the connectors you configure into one SQLite FTS5 database and answers questions about them through Slack, Discord, a web console and a REST API.

1. Install Go 1.26.1 or newer, or use Docker instead.
2. Clone the repository and run `make build` to get `bin/xylolabs-kb`.
3. Copy `.env.example` to `.env` and fill in the connectors you want; each one turns on when its credentials are set.
4. Start it with `make docker`, or load `.env` into the shell (`set -a; . ./.env; set +a`) and run `make run`. `curl http://localhost:8080/health` checks that it is up, and `make test` runs the test suite.

[docs/setup.md](docs/setup.md) walks through a full deployment.

## Documentation

- [docs/reference.md](docs/reference.md): environment variables, REST API, web console, bot scopes, SQLite schema, scripts, Docker, and development conventions
- [docs/datasource-setup-guide.md](docs/datasource-setup-guide.md): Slack, Discord, Google Workspace, and Notion credentials
- [docs/setup.md](docs/setup.md): step-by-step deployment guide
- [docs/architecture.md](docs/architecture.md): architecture and data flow ([diagram](docs/architecture-diagram.svg))
- [docs/slack-bot.md](docs/slack-bot.md): Slack bot setup and usage
- [plugins/daouoffice/README.md](plugins/daouoffice/README.md): optional DaouOffice plugin

## License

[Apache-2.0](LICENSE). Copyright (c) 2026 Jiyong Youn (hletrd), Xylolabs Inc.
