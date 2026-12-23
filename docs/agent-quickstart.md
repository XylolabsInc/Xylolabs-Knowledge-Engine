<!-- SPDX-License-Identifier: Apache-2.0
     Copyright (c) 2026 Jiyong Youn (hletrd), Xylolabs Inc. -->

# Set up Xylolabs-Knowledge-Engine with a coding agent

Start Claude Code, Codex, Antigravity or another coding agent in an empty folder and paste this:

```text
Set up https://github.com/XylolabsInc/Xylolabs-Knowledge-Engine for me.
1. Read its README.md, AGENTS.md and docs/agent-quickstart.md on GitHub first; the quickstart clones the repository itself.
2. Run the prerequisite checks and tell me what is missing before you install anything.
3. Follow the steps in docs/agent-quickstart.md with the release they name: start the server on a temporary database. Note: do not create or read any credentials.
4. Run the smoke test. It should end with:
   {"checks":{"database":"ok"},"status":"ok"
5. Show me the real output, say whether it matches, and list what you installed and where.
Ask me before you use sudo, connect to any service or need a token.
```

Then ask for what you need, for example:

- "Walk me through connecting one Slack workspace, and tell me which tokens I have to create myself."
- "Load a folder of PDFs and answer a question from them."

The smoke test needs no credentials. Connecting Slack, Discord, Google or Notion needs your tokens: put them in `.env` yourself instead of pasting them into the chat. While cloning a release, git may warn that the tag "is not a commit"; that is harmless. [AGENTS.md](../AGENTS.md) has the rules for working on the code.

## Steps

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
