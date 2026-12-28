# Setup Guide: xylolabs-kb

## Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| Go | 1.26+ | [go.dev/dl](https://go.dev/dl/) |
| Git | any | for cloning |
| Docker & Docker Compose | v2+ | optional; for containerized deployment |
| A Slack workspace | n/a | with permission to install apps |
| A Google Cloud project | n/a | optional; for Google Workspace indexing |
| A Notion workspace | n/a | optional; for Notion indexing |

xylolabs-kb uses `modernc.org/sqlite` (pure Go), so no system SQLite installation is required.

---

## 1. Clone and Build

```bash
git clone https://github.com/XylolabsInc/Xylolabs-Knowledge-Engine.git
cd Xylolabs-Knowledge-Engine

# Build the binary
go build -o bin/xylolabs-kb ./cmd/xylolabs-kb/
```

---

## 2. Create a Slack App

### 2a. Create the app

1. Go to [api.slack.com/apps](https://api.slack.com/apps) and click **Create New App**
2. Choose **From scratch**
3. Give it a name (e.g., `xylolabs-kb`) and select your workspace
4. Click **Create App**

### 2b. Configure Bot Token Scopes

1. In the left sidebar, click **OAuth & Permissions**
2. Scroll to **Bot Token Scopes** and add all of the following:

| Scope | Purpose |
|-------|---------|
| `channels:history` | Read messages in public channels |
| `channels:join` | Auto-join public channels |
| `channels:read` | List public channels |
| `chat:write` | Post bot replies to channels and threads |
| `groups:history` | Read messages in private channels (where invited) |
| `groups:read` | List private channels |
| `files:read` | Download file attachments |
| `files:write` | Upload screenshots and files the bot produces |
| `im:history` | Read DM message history |
| `im:read` | Access DM channels |
| `im:write` | Send DM replies |
| `reactions:write` | Add emoji reactions to messages |
| `users:read` | Look up user display names |
| `users:read.email` | Look up user email addresses |

### 2c. Enable Socket Mode

1. In the left sidebar, click **Socket Mode**
2. Toggle **Enable Socket Mode** to On
3. You will be prompted to create an App-Level Token. Give it a name (e.g., `socket-token`) and add the scope `connections:write`
4. Click **Generate** and copy the token (starts with `xapp-`). This is your `SLACK_APP_TOKEN`

### 2d. Subscribe to Events

1. In the left sidebar, click **Event Subscriptions**
2. Toggle **Enable Events** to On
3. Under **Subscribe to bot events**, add:
   - `message.channels`
   - `message.groups`
   - `message.im`
   - `channel_created`
   - `channel_rename`
4. Click **Save Changes**

The bot joins all public channels during sync and new channels in real-time.

### 2e. Install to Workspace

1. In the left sidebar, click **OAuth & Permissions**
2. Click **Install to Workspace** (or **Reinstall** if already installed)
3. Approve the permissions
4. Copy the **Bot User OAuth Token** (starts with `xoxb-`). This is your `SLACK_BOT_TOKEN`

---

## 3. Set Up Google Workspace (Optional)

Skip this section if you do not need Google Workspace indexing. Google stays off unless the file named by `GOOGLE_CREDENTIALS_FILE` (default `credentials.json`) exists.

### 3a. Create or select a Google Cloud project

1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Create a new project or select an existing one

### 3b. Enable APIs

In **APIs & Services > Library**, enable:
- **Google Drive API**
- **Google Docs API**
- **Google Sheets API**
- **Google Slides API**
- **Google Calendar API**
- **Google Tasks API**
- **Gmail API**

Each Google sync reads Drive and then Calendar. The other APIs serve the bot's tools.

### 3c. Option A: OAuth2 (individual user access)

Best for indexing a personal or small team workspace.

1. Go to **APIs & Services > Credentials**
2. Click **Create Credentials > OAuth 2.0 Client ID**
3. Application type: **Desktop app**
4. Click **Create** and download the JSON file
5. Set `GOOGLE_CREDENTIALS_FILE` to the path of that JSON file
6. Create the OAuth token outside the service, for the Google account whose Drive you want to index. Use the OAuth client from `GOOGLE_CREDENTIALS_FILE`, because the service refreshes the token with that client's ID and secret. Save the token at the path in `GOOGLE_TOKEN_FILE` as JSON that decodes into the Go `oauth2.Token` type. The service has no consent flow: it reads that file when it starts and never writes it. If the file is missing or cannot be parsed, the Google connector does not start.

**Default OAuth scopes** (set `GOOGLE_SCOPES` to a comma-separated list to replace them):
- `https://www.googleapis.com/auth/drive`
- `https://www.googleapis.com/auth/documents`
- `https://www.googleapis.com/auth/spreadsheets`
- `https://www.googleapis.com/auth/presentations`
- `https://www.googleapis.com/auth/calendar`
- `https://www.googleapis.com/auth/tasks`
- `https://www.googleapis.com/auth/gmail.send`

### 3c. Option B: Service Account (domain-wide delegation)

Best for a server-to-server setup with no interactive login. Domain-wide delegation applies only to Calendar, Tasks and Gmail (`GOOGLE_IMPERSONATE_EMAIL`). Drive, Docs, Sheets and Slides run as the service account itself.

1. Go to **IAM & Admin > Service Accounts**
2. Click **Create Service Account**, give it a name, and click **Done**
3. Click the service account, go to **Keys**, click **Add Key > Create new key**, choose JSON, and download the file
4. To use `GOOGLE_IMPERSONATE_EMAIL`, go to **Security > API Controls > Domain-wide delegation** in the **Google Workspace Admin Console**
5. Click **Add new**, enter the service account's **Client ID**, and add the scopes the impersonated clients request:
   ```
   https://www.googleapis.com/auth/calendar,
   https://www.googleapis.com/auth/tasks,
   https://www.googleapis.com/auth/gmail.send
   ```
6. Set `GOOGLE_CREDENTIALS_FILE` to the path of the service account JSON key file
7. Leave `GOOGLE_TOKEN_FILE` unset (service accounts do not use token files)
8. Share the Drive folders you want indexed with the `client_email` address in the key file. Drive requests run as the service account itself, with or without delegation.
9. Set `GOOGLE_IMPERSONATE_EMAIL` to the Workspace user the Calendar, Tasks and Gmail clients act as. The `send_email` tool needs it.

---

## 4. Create a Notion Integration (Optional)

Skip this section if you do not need Notion indexing. Notion stays off unless `NOTION_API_KEY` is set, and `.env.example` ships that line commented out.

### 4a. Create the integration

1. Go to [notion.so/my-integrations](https://www.notion.so/my-integrations)
2. Click **New integration**
3. Name it (e.g., `xylolabs-kb`), select your workspace
4. Under **Capabilities**, enable:
   - **Read content**
   - **Insert content** and **Update content** (optional; only if the bot should create or append to Notion pages)
5. Click **Submit**
6. Copy the **Internal Integration Token** (starts with `ntn_`). This is your `NOTION_API_KEY`

### 4b. Share pages with the integration

For each Notion page or database you want indexed:

1. Open the page in Notion
2. Click **...** (three dots) in the top-right corner
3. Click **Connections**
4. Find and add your integration by name

You only need to share root pages. The connector recursively crawls child pages.

### 4c. Get page IDs

For each root page you share with the integration:
1. Open the page in Notion
2. Copy its URL. It looks like `https://notion.so/Workspace-Name-abc123def456...`
3. The page ID is the last segment of the URL (the hex string)

Set `NOTION_ROOT_PAGES` to a comma-separated list of these IDs.

---

## 4b. Set Up Gemini AI (Optional)

The Slack bot (question answering) and image content extraction use the Gemini API. Without it, the bot does not respond to messages but KB ingestion still works.

### Get an API key

1. Go to [Google AI Studio](https://aistudio.google.com/apikey)
2. Click **Create API Key**
3. Select your Google Cloud project (or create one)
4. Copy the key. This is your `GEMINI_API_KEY`

### Enable App Home for DMs

To receive DMs, enable the **Messages Tab** in your Slack app:

1. Go to your Slack app settings → **App Home**
2. Under **Show Tabs**, enable **Messages Tab**
3. Check **Allow users to send Slash commands and messages from the messages tab**

---

## 5. Configure Environment

```bash
cp .env.example .env
```

Edit `.env` and fill in the values you collected in steps 2 to 4:

```env
# General
LOG_LEVEL=info
DB_PATH=./data/xylolabs-kb.db
ATTACHMENT_PATH=./data/attachments

# API
API_HOST=0.0.0.0
API_PORT=8080

# Gemini AI (optional — enables bot and image extraction)
GEMINI_API_KEY=your-api-key
GEMINI_MODEL=gemini-4-hydrogen
# Optional: route through an OpenAI-compatible endpoint (e.g. OpenRouter) instead of native Gemini.
# When set, use a provider-prefixed model id in GEMINI_MODEL (e.g. google/gemini-4-hydrogen).
# LLM_ENDPOINT=https://openrouter.ai/api/v1/chat/completions
# LLM_API_KEY=your-openrouter-key

# Knowledge Base Repo (markdown Git repo)
KB_REPO_DIR=/opt/knowledge

# Slack (auto-enabled when both SLACK_BOT_TOKEN and SLACK_APP_TOKEN are set)
SLACK_BOT_TOKEN=xoxb-...
SLACK_APP_TOKEN=xapp-...
# Code default: 1h; .env.example overrides to 60s
SLACK_SYNC_INTERVAL=60s

# Google (optional; auto-enabled when the file named by GOOGLE_CREDENTIALS_FILE exists)
GOOGLE_CREDENTIALS_FILE=./credentials.json
GOOGLE_TOKEN_FILE=./token.json
# Code default: 15m; .env.example overrides to 5m
GOOGLE_SYNC_INTERVAL=5m
# leave empty for all accessible
GOOGLE_DRIVE_FOLDERS=
# Workspace user for Calendar, Tasks and Gmail (service account credentials only). The send_email tool needs it.
GOOGLE_IMPERSONATE_EMAIL=

# Notion (optional; auto-enabled when NOTION_API_KEY is set)
NOTION_API_KEY=ntn_...
# Code default: 10m; .env.example overrides to 5m
NOTION_SYNC_INTERVAL=5m
NOTION_ROOT_PAGES=abc123,def456
```

> The application has no `SLACK_ENABLED`, `GOOGLE_ENABLED`, or `NOTION_ENABLED` variable and ignores them if they are set. It auto-detects enabled connectors based on credential presence: Slack requires both `SLACK_BOT_TOKEN` and `SLACK_APP_TOKEN`, Google requires `GOOGLE_CREDENTIALS_FILE` to exist on disk, and Notion requires `NOTION_API_KEY` to be set.

---

## 6. First Run

The binary reads its settings from the environment and does not open `.env` itself, so export the file first. Docker Compose (`env_file`) and the systemd unit (`EnvironmentFile`) load it for you.

```bash
# Create data directory
mkdir -p data

# Export .env and start the service
set -a; . ./.env; set +a
./bin/xylolabs-kb
```

Expected startup log output (abridged; the service writes one JSON object per line to standard output):

```
{"time":"2025-12-01T09:00:00.101423Z","level":"INFO","msg":"starting xylolabs-kb","db_path":"./data/xylolabs-kb.db","api_port":8080,"log_level":"info"}
{"time":"2025-12-01T09:00:00.118902Z","level":"INFO","msg":"slack connector enabled"}
{"time":"2025-12-01T09:00:00.119377Z","level":"INFO","msg":"scheduler started","component":"scheduler","jobs":1}
{"time":"2025-12-01T09:00:00.119841Z","level":"INFO","msg":"api server starting","component":"api-server","addr":"0.0.0.0:8080"}
{"time":"2025-12-01T09:00:00.120216Z","level":"INFO","msg":"starting slack sync","component":"slack-connector"}
{"time":"2025-12-01T09:00:15.320587Z","level":"INFO","msg":"slack sync complete","component":"slack-connector","messages":1247,"channels":12}
```

If you use Google OAuth2 credentials, the token file at `GOOGLE_TOKEN_FILE` must already exist. The service has no consent flow and does not create it. When the file is missing or cannot be parsed, the log has a `failed to initialize google connector` error and the service runs without Google.

### Verify the API is up

```bash
curl http://localhost:8080/health
# {"checks":{"database":"ok","kb_repo":"ok"},"status":"ok","time":"..."}

curl http://localhost:8080/api/v1/stats
# {...,"total_documents":1247}
```

`checks.kb_repo` appears only when `KB_REPO_DIR` is set. If that directory does not exist, `status` is `degraded` and the response is HTTP 503.

With `CONSOLE_PASSWORD` set, the `/api/v1/` routes answer 401 to a request without a console session unless it comes directly from a loopback address; `/health` needs no login. Under Docker Compose, run curl inside the container: `docker compose exec xylolabs-kb curl -s http://localhost:8080/api/v1/stats`.

---

## 7. Running as a System Service

### systemd (Linux)

Create `/etc/systemd/system/xylolabs-kb.service`:

```ini
[Unit]
Description=Xylolabs Knowledge Base Worker
After=network.target

[Service]
Type=simple
User=ubuntu
Group=ubuntu
WorkingDirectory=/opt/xylolabs-kb
ExecStart=/opt/xylolabs-kb/bin/xylolabs-kb
EnvironmentFile=/opt/xylolabs-kb/.env
Restart=always
RestartSec=5
StandardOutput=journal
StandardError=journal
AmbientCapabilities=CAP_NET_BIND_SERVICE

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable xylolabs-kb
sudo systemctl start xylolabs-kb
sudo journalctl -u xylolabs-kb -f
```

### Automated Deployment

`scripts/deploy.sh` automates deployment. Set `SERVER_HOST` to the deploy server's host name before running these commands:

```bash
export SERVER_HOST=kb.example.com

# Build ARM64 binaries, upload to server, restart service
./scripts/deploy.sh

# Also upload .env configuration
./scripts/deploy.sh --with-env

# Also install crontab for KB generation
./scripts/deploy.sh --with-cron
```

This script:
1. Cross-compiles `xylolabs-kb` and `kb-gen` for linux/arm64
2. Uploads binaries and scripts to the AWS server
3. Installs the systemd service file
4. Restarts the service and verifies health

### KB Generation Crontab

When deployed with `--with-cron`, the following cron jobs are installed:

```cron
# Incremental KB generation — every 6 hours (run as ubuntu to avoid permission issues)
7 */6 * * *  ubuntu  cd /opt/knowledge && /opt/xylolabs-kb/scripts/generate-kb.sh

# Weekly full rebuild — Sunday 3 AM
17 3 * * 0   ubuntu  /opt/xylolabs-kb/scripts/regenerate-kb.sh
```

### launchd (macOS)

Create `~/Library/LaunchAgents/com.xylolabs.kb.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.xylolabs.kb</string>
    <key>ProgramArguments</key>
    <array>
        <string>/opt/xylolabs-kb/bin/xylolabs-kb</string>
    </array>
    <key>WorkingDirectory</key>
    <string>/opt/xylolabs-kb</string>
    <key>EnvironmentVariables</key>
    <dict>
        <!-- add your env vars here or use KeepAlive with a wrapper script -->
    </dict>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
    <key>StandardOutPath</key>
    <string>/var/log/xylolabs-kb.log</string>
    <key>StandardErrorPath</key>
    <string>/var/log/xylolabs-kb.log</string>
</dict>
</plist>
```

```bash
launchctl load ~/Library/LaunchAgents/com.xylolabs.kb.plist
```

---

## Troubleshooting

### Slack: "not_in_channel" errors during sync

The sync joins public channels itself, which needs the `channels:join` scope. The bot must be invited to each private channel it indexes: in Slack, run `/invite @xylolabs-kb` in each private channel you want indexed.

### Slack: Socket Mode connection drops repeatedly

Check that `SLACK_APP_TOKEN` starts with `xapp-` (not `xoxb-`). App-level tokens are distinct from bot tokens.

### Google: "invalid_grant" on token refresh

The OAuth token has expired or been revoked. The service has no consent flow and never writes `GOOGLE_TOKEN_FILE`. Replace the file with a new token created outside the service, then restart the service. With the file deleted, the Google connector does not start.

### Google: "insufficientPermissions"

The scope for the failing call is missing. With a service account, Drive, Docs, Sheets and Slides use the scopes in `GOOGLE_SCOPES` and no delegation; only the Calendar, Tasks and Gmail clients use the delegation entry from Option B. With OAuth2, the token must include the scope. Also make sure the API for that call is enabled (step 3b).

### Notion: pages not being indexed

Ensure you have explicitly shared each root page with the integration (step 4b). Notion does not grant integrations access to all pages by default. Each page must be connected individually.

### Notion: "Could not find page" for a page ID

Double-check the page ID from the URL. Notion page URLs end in a hyphenated title followed by a 32-character hex ID. Only the hex part is the page ID.

### High disk usage

The indexing pipeline keeps no attachment files on disk (`ATTACHMENT_PATH` is read but not used), so the SQLite database at `DB_PATH` holds the indexed content. To reduce disk usage:
- Set `GOOGLE_DRIVE_FOLDERS` to index only specific folders

### Database locked errors

SQLite allows only one writer at a time. If you see `SQLITE_BUSY` or "database is locked" errors, check that only one instance of xylolabs-kb is running against the same `DB_PATH`.

### Sync falling behind

If a source has a large backlog on first run, initial sync can take many minutes. Monitor progress with:

```bash
curl http://localhost:8080/api/v1/stats
curl http://localhost:8080/api/v1/sources
```

The API remains available while the service syncs.
