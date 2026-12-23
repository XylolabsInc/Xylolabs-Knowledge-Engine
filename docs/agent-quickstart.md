<!-- SPDX-License-Identifier: Apache-2.0
     Copyright (c) 2026 Jiyong Youn (hletrd), Xylolabs Inc. -->

# Set up Xylolabs-Knowledge-Engine with a coding agent

```sh
claude "Set up https://github.com/XylolabsInc/Xylolabs-Knowledge-Engine by following its docs/agent-quickstart.md"
```

Start it in an empty folder. Codex and other coding agents take the same text.

## For the agent

- Ask the user before you use sudo, connect to any service or need a token.
- Read [README.md](../README.md) and [AGENTS.md](../AGENTS.md) first. The steps below clone the repository themselves; git may warn that the release tag "is not a commit", which is harmless.
- Run the prerequisite checks. If something is missing, tell the user and ask before you install it. If not, carry on without asking.
- Follow [Steps](#steps) with the release they name, as far as the smoke test. Start the server on a temporary database. Do not create or read any credentials. Stop there; the rest of the page is for later requests. The last output line should be:

  ```text
  {"checks":{"database":"ok"},"status":"ok"
  ```

- Show the user the real output, say whether it matches, and list what you installed and where.

## What to ask for next

- "Walk me through connecting one Slack workspace, and tell me which tokens I have to create myself."
- "Load a folder of PDFs and answer a question from them."

The smoke test needs no credentials. Connecting Slack, Discord, Google or Notion needs the user's tokens: they put them in `.env` themselves and never paste them into the chat.

## Steps

```sh
uname -sm      # Linux x86_64; any Go target works, the build needs no cgo (SQLite is modernc.org/sqlite)
git --version && make --version && curl --version   # any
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
