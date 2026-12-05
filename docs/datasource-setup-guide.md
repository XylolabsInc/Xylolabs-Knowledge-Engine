# Datasource Setup Guide: xylolabs-kb

xylolabs-kb connects to Slack, Google Workspace, Notion, and Discord, and each needs its own API tokens and credentials.

---

## Table of Contents

1. [Slack Bot Setup](#1-slack-bot-setup)
   - [1.1 Creating a Slack App](#11-creating-a-slack-app)
   - [1.2 Enabling Socket Mode](#12-enabling-socket-mode)
   - [1.3 Bot Token Scopes (OAuth & Permissions)](#13-bot-token-scopes-oauth--permissions)
   - [1.4 Event Subscriptions](#14-event-subscriptions)
   - [1.5 Installing to Workspace](#15-installing-to-workspace)
   - [1.6 Inviting the Bot to Channels](#16-inviting-the-bot-to-channels)
   - [1.7 Environment Variables Summary](#17-environment-variables-summary)
   - [1.8 Verification](#18-verification)
   - [1.9 Common Pitfalls and Troubleshooting](#19-common-pitfalls-and-troubleshooting)

2. [Google Workspace Setup](#2-google-workspace-setup)
   - [2.1 Create or Select a Google Cloud Project](#21-create-or-select-a-google-cloud-project)
   - [2.2 Enable Required APIs](#22-enable-required-apis)
   - [2.3 Option A: Service Account with Domain-Wide Delegation (Recommended)](#23-option-a-service-account-with-domain-wide-delegation-recommended)
   - [2.4 Option B: OAuth2 for Individual User Access](#24-option-b-oauth2-for-individual-user-access)
   - [2.5 Sharing Files with a Service Account](#25-sharing-files-with-a-service-account)
   - [2.6 Environment Variables Summary](#26-environment-variables-summary)
   - [2.7 Verification](#27-verification)
   - [2.8 Common Pitfalls and Troubleshooting](#28-common-pitfalls-and-troubleshooting)

3. [Notion Setup](#3-notion-setup)
   - [3.1 Creating a Notion Integration](#31-creating-a-notion-integration)
   - [3.2 Granting Page Access](#32-granting-page-access)
   - [3.3 Finding Page IDs](#33-finding-page-ids)
   - [3.4 API Version Compatibility](#34-api-version-compatibility)
   - [3.5 Environment Variables Summary](#35-environment-variables-summary)
   - [3.6 Verification](#36-verification)
   - [3.7 Common Pitfalls and Troubleshooting](#37-common-pitfalls-and-troubleshooting)

4. [Discord Setup](#4-discord-setup)
   - [4.1 Create a Discord Application](#41-create-a-discord-application)
   - [4.2 Create a Bot User](#42-create-a-bot-user)
   - [4.3 Invite the Bot to Your Server](#43-invite-the-bot-to-your-server)
   - [4.4 Get Your Server (Guild) ID](#44-get-your-server-guild-id)
   - [4.5 Environment Variables Summary](#45-environment-variables-summary)
   - [4.6 Verification](#46-verification)
   - [4.7 Common Pitfalls and Troubleshooting](#47-common-pitfalls-and-troubleshooting)

5. [Quick Reference: Environment Variables](#5-quick-reference-environment-variables)

6. [Security Best Practices](#6-security-best-practices)

---

## 1. Slack Bot Setup

### Prerequisites

- A Slack workspace where you have **Owner** or **Admin** privileges, or explicit permission to install apps. (Member-level accounts cannot install custom apps unless the workspace allows it.)
- A browser logged in to that workspace at [slack.com](https://slack.com).
- The xylolabs-kb service running or about to be configured.

**App vs. Bot:** A Slack *App* is the container: it holds settings, permissions, and credentials. A *Bot* is a workspace member created when you install the app. The Bot is what joins channels and reads messages. You need two separate credentials: the **Bot User OAuth Token** (identifies the bot user) and the **App-Level Token** (used for the real-time Socket Mode connection). The service reads `SLACK_SIGNING_SECRET` but never uses it, so you can skip the Signing Secret.

---

### 1.1 Creating a Slack App

1. Open [https://api.slack.com/apps](https://api.slack.com/apps) in your browser. You must be signed in to the correct Slack workspace. If you manage multiple workspaces, check the workspace name shown in the top-right corner of the page and switch if needed.

2. Click the green **Create New App** button near the top right of the page.

3. A dialog titled "Create an app" appears with two options. Click **From scratch** (the left option). Do not choose "From an app manifest" unless you already have one.

4. A second dialog appears with two fields:
   - **App Name**: Enter `Xylolabs KB Bot` (or any name meaningful to your team). This name appears in Slack when the bot posts or is mentioned.
   - **Pick a workspace to develop your app in**: Click the dropdown and select your workspace from the list.

5. Click **Create App**.

6. You are now on the **Basic Information** page for your new app. Keep this browser tab open: sections 1.2 to 1.5 use this app's settings pages.

---

### 1.2 Enabling Socket Mode

Socket Mode allows xylolabs-kb to receive real-time Slack events over a persistent WebSocket connection instead of requiring a publicly accessible HTTP endpoint. xylolabs-kb opens an outbound WebSocket to Slack, so the bot can run behind a firewall or inside a private network with no inbound firewall rules, port forwarding, or domain name.

1. In the left sidebar of the app configuration page, scroll down to find **Socket Mode** and click it. (It is in the "Settings" section of the sidebar, below "Features".)

2. On the Socket Mode page, click the **Enable Socket Mode** toggle to turn it **On**.

3. A dialog appears asking you to create an **App-Level Token**. This token authorizes the WebSocket connection itself (separate from the bot token that reads messages).
   - In the **Token Name** field, enter a name such as `socket-mode-token` or `xylolabs-kb-socket`.
   - Under **Scopes**, click **Add Scope** and select `connections:write` from the dropdown. This is the only scope needed for Socket Mode. It allows the token to open and maintain WebSocket connections to Slack's event delivery servers.
   - Click **Generate**.

4. A green banner appears showing your new App-Level Token. It begins with `xapp-` followed by a long alphanumeric string. **Copy this token immediately** and store it somewhere safe (a password manager or directly into your `.env` file as `SLACK_APP_TOKEN`). Slack will not show you this token again after you close this dialog.

5. Click **Done** to close the dialog.

6. The Socket Mode page now shows "Socket Mode is enabled" with a green indicator.

---

### 1.3 Bot Token Scopes (OAuth & Permissions)

Scopes define what data and actions the bot is authorized to perform. If the bot calls an API method it does not have a scope for, the call fails with a `missing_scope` error. Request only the scopes you need (principle of least privilege).

1. In the left sidebar, click **OAuth & Permissions** (in the "Features" section).

2. Scroll down to the **Scopes** section. It has two sub-sections: **Bot Token Scopes** and **User Token Scopes**. You only need Bot Token Scopes, so do not add User Token Scopes.

3. Click **Add an OAuth Scope** under **Bot Token Scopes**. A search dropdown appears. Add each of the following scopes one at a time:

| Scope | What it does | Why xylolabs-kb needs it |
|-------|-------------|--------------------------|
| `channels:history` | Allows reading messages, files, and events in public channels | Required to fetch the message history that is indexed into the knowledge base |
| `channels:read` | Allows listing public channels and reading their metadata (name, topic, member count) | Required to enumerate which channels exist |
| `channels:join` | Allows the bot to join public channels | Required for auto-join: each sync joins the public channels the bot is not in, and the `channel_created` event joins a new channel right away |
| `groups:history` | Allows reading messages in private channels (groups) the bot has been invited to | Required to index private channel content; without this the bot can only read public channels |
| `groups:read` | Allows listing private channels the bot belongs to | Required to enumerate private channels for sync; pairs with `groups:history` |
| `im:history` | Allows reading direct messages sent to the bot | Required for the bot to receive direct messages. A DM that the bot handles is not indexed |
| `im:read` | Allows listing direct message conversations involving the bot | Required to enumerate DM conversations; pairs with `im:history` |
| `mpim:history` | Allows reading group direct messages (multi-party DMs) the bot is part of | Required if you want to index multi-person DM threads |
| `mpim:read` | Allows listing group direct message conversations | Required to look up a group DM's name when one of its messages is indexed; the sync does not list group DMs; pairs with `mpim:history` |
| `users:read` | Allows looking up a user's display name, real name, and profile information by user ID | Required to resolve author attribution: Slack messages contain only user IDs, not names |
| `users:read.email` | Allows reading users' email addresses from their profiles | Required to populate the `author_email` field in the knowledge base |
| `files:read` | Allows reading file metadata and downloading file content that has been shared in channels | Required to download and index file attachments (PDFs, images, documents) shared in Slack |
| `files:write` | Allows uploading files | Required for the bot to upload the files it produces, such as screenshots and attachments |
| `im:write` | Allows opening direct message conversations with users | Required for the bot to open DMs, for example plugin connect prompts and private files |
| `chat:write` | Allows posting and updating messages as the bot | Required for the bot's replies and prompts and for the messages it sends |
| `reactions:write` | Allows adding emoji reactions to messages | Required for the bot's emoji reactions |

> **Minimum scope set:** If you only want to index public channels and do not need DMs, private channel messages, files, or email addresses, the minimum set is: `channels:history`, `channels:read`, `channels:join`, `groups:read`, `users:read`. Every sync also lists private channels and stops if that listing fails, so it needs `groups:read` even when the bot is in no private channel. Add the others as needed.

4. After adding all scopes, the **Bot Token Scopes** list should show all entries above. Scroll back to the top of the OAuth & Permissions page, where a yellow banner says the app needs to be reinstalled. **Do not reinstall yet**: complete the Event Subscriptions setup first.

---

### 1.4 Event Subscriptions

Event Subscriptions tell Slack which real-time events to deliver to your app. In Socket Mode, events are pushed over the WebSocket connection rather than HTTP, but you still configure which event types you want to receive here.

1. In the left sidebar, click **Event Subscriptions** (in the "Features" section).

2. Toggle **Enable Events** to **On**. Because you already enabled Socket Mode, Slack will not ask you for a Request URL. It delivers events over the WebSocket instead.

3. Scroll down to the **Subscribe to bot events** section. Click **Add Bot User Event** and add each of the following:

| Event | What triggers it | Why it is needed |
|-------|-----------------|------------------|
| `message.channels` | A new message is posted in a public channel the bot is a member of | Enables real-time ingestion of new public channel messages without waiting for the next polling cycle |
| `message.groups` | A new message is posted in a private channel the bot has been invited to | Same as above, for private channels |
| `message.im` | A new direct message is sent to the bot | With the bot on (`GEMINI_API_KEY` or `LLM_API_KEY` is set and Slack's `auth.test` call succeeds at startup), the bot answers the DM and the connector does not index it. With the bot off, the connector indexes the DM in real time |
| `message.mpim` | A new message is posted in a group DM the bot is part of | Enables real-time ingestion of group DMs |
| `channel_created` | A new channel is created | Lets the connector join the new channel right away instead of waiting for the next sync |
| `channel_rename` | A channel is renamed | Updates the channel name stored on that channel's documents |

> **Events and polling:** The Socket Mode event subscription ingests new content as it is posted. The periodic sync (`SLACK_SYNC_INTERVAL`) catches anything that may have been missed (e.g., during a brief disconnection) and backfills historical messages from before the bot was running.

4. Click **Save Changes** at the bottom of the page.

---

### 1.5 Installing to Workspace

Install the app to your workspace to generate the Bot User OAuth Token.

1. In the left sidebar, click **OAuth & Permissions**.

2. At the top of the page, click **Install to Workspace** (if this is the first installation) or **Reinstall to Workspace** (if you changed scopes after a previous installation).

3. A Slack permission review page appears listing all the scopes you configured. Review them, then click **Allow**.

4. You are redirected back to the **OAuth & Permissions** page. At the top, under **OAuth Tokens for Your Workspace**, you will see:
   - **Bot User OAuth Token**: a long string beginning with `xoxb-`. Copy it.

   This is your `SLACK_BOT_TOKEN`. Store it securely: it grants the bot all the permissions you configured in the scopes section.

---

### 1.6 Inviting the Bot to Channels

The connector joins public channels on its own. Each sync joins every public channel the bot is not in, except archived ones, and the `channel_created` event joins a new channel right away. Both need the `channels:join` scope. The connector does not join private channels, so invite the bot to each private channel you want indexed. To invite it:

1. Open Slack (the desktop or web app, not the API configuration site).

2. Navigate to the private channel you want the bot to index. Click on the channel name in the left sidebar.

3. In the message input box at the bottom of the channel, type:
   ```
   /invite @Xylolabs KB Bot
   ```
   Replace `Xylolabs KB Bot` with whatever name you gave the app in step 1.1. As you type, Slack's autocomplete will suggest matching bot names. Select the correct one.

4. Press Enter. Slack will confirm the bot has been invited with a message like "Xylolabs KB Bot has joined the channel."

5. Repeat for every private channel you want indexed.

**Which channels are indexed:** `SLACK_CHANNELS` is not read, and no other setting limits the channels. Each sync lists every channel that `conversations.list` returns, public and private, archived ones included, and tries to read the history of each one. The read fails for a channel the bot is not a member of, and the sync logs a warning and moves on. The real-time listener indexes the channel messages the bot receives. A private channel is indexed only if the bot has been invited to it.

---

### 1.7 Environment Variables Summary

Add the following to your `.env` file:

```env
# Slack is auto-enabled when both SLACK_BOT_TOKEN and SLACK_APP_TOKEN are set.

# Bot User OAuth Token — from OAuth & Permissions page after installing to workspace
# Starts with xoxb-
SLACK_BOT_TOKEN=xoxb-your-bot-token-here

# App-Level Token — generated when enabling Socket Mode
# Starts with xapp-
SLACK_APP_TOKEN=xapp-your-app-token-here

# How often to run a full sync pass (backfill / catch-up)
# Valid units: s (seconds), m (minutes), h (hours)
SLACK_SYNC_INTERVAL=60s
```

---

### 1.8 Verification

**Step 1: Verify the Bot Token is valid**

```bash
curl -s -H "Authorization: Bearer xoxb-your-bot-token" \
     https://slack.com/api/auth.test | jq .
```

A successful response looks like:

```json
{
  "ok": true,
  "url": "https://yourworkspace.slack.com/",
  "team": "Your Workspace Name",
  "user": "xylolabs-kb-bot",
  "team_id": "T01XXXXXXX",
  "user_id": "U01XXXXXXX",
  "bot_id": "B01XXXXXXX",
  "is_enterprise_install": false
}
```

If `"ok"` is `false`, check the `"error"` field:
- `"invalid_auth"`: the token value is wrong or was not copied completely
- `"not_authed"`: the `Authorization` header is missing or malformed

**Step 2: Verify the bot can list channels**

```bash
curl -s -H "Authorization: Bearer xoxb-your-bot-token" \
     "https://slack.com/api/conversations.list?limit=5" | jq '.channels[].name'
```

This should return channel names. If you see `"missing_scope"` in the error, the `channels:read` scope was not added correctly. Return to step 1.3.

**Step 3: Start xylolabs-kb and check logs**

```bash
./bin/xylolabs-kb
```

Look for these log lines:

```
{"time":"2025-12-01T09:00:00.412733Z","level":"INFO","msg":"slack connector enabled"}
{"time":"2025-12-01T09:00:00.518264Z","level":"INFO","msg":"starting slack sync","component":"slack-connector"}
{"time":"2025-12-01T09:00:14.803377Z","level":"INFO","msg":"slack sync complete","component":"slack-connector","messages":1247,"channels":12}
```

If you see `WARN` or `ERROR` lines mentioning Slack (a failed Slack sync is logged as `job failed` at `WARN`), the error message will indicate which credential or scope is at fault.

---

### 1.9 Common Pitfalls and Troubleshooting

**"not_in_channel" errors during sync**

The bot is not a member of a channel the sync is attempting to read. The sync joins public channels itself, except archived ones, so for a public channel that is not archived, make sure the `channels:join` scope was added (the sync logs a failed join only at debug level). For a private channel, go to the channel in the Slack app and type `/invite @YourBotName`.

**Socket Mode connection drops immediately on startup**

Check that `SLACK_APP_TOKEN` starts with `xapp-` and not `xoxb-`. These are two different token types. Using the bot token where the app token is expected will cause the WebSocket handshake to fail.

**"missing_scope" API errors in logs**

A required scope was not added before the app was installed, or the app was not reinstalled after adding new scopes. Return to step 1.3, add the missing scope, then reinstall the app (step 1.5). The bot token is regenerated on reinstall, so its value changes. Update `SLACK_BOT_TOKEN` with the new value.

**Bot is in channels but messages are not appearing**

Verify that Event Subscriptions are enabled (step 1.4) and the relevant event types (`message.channels`, `message.groups`) are subscribed. Also verify Socket Mode is enabled (step 1.2). Without Socket Mode, events are delivered to an HTTP endpoint, which xylolabs-kb does not expose.

**Private channels not being indexed**

The bot must be explicitly invited to private channels. It cannot join them on its own. Also ensure `groups:history` and `groups:read` scopes are present.

**"account_inactive" error**

The Slack workspace has been deactivated, or the bot was uninstalled. Reinstall the app following step 1.5.

---

## 2. Google Workspace Setup

### Prerequisites

- A **Google account** with access to [Google Cloud Console](https://console.cloud.google.com). Any Google account works for personal Drive access; domain-wide delegation needs a Google Workspace administrator account.
- If using domain-wide delegation (Option A), you need access to the **Google Workspace Admin Console** at [admin.google.com](https://admin.google.com) with super-admin privileges. This is separate from Google Cloud Console.
- The files or folders you want to index must be accessible to the credential you configure (either owned by the authenticated user, or shared with the service account email).

**Service Account vs. OAuth2:**

| Method | Best for | Requires |
|--------|----------|---------|
| Service Account + Domain-Wide Delegation | Server-to-server; no interactive login; Calendar, Tasks and Gmail can act as one user (`GOOGLE_IMPERSONATE_EMAIL`) | Google Workspace admin access for delegation setup, plus the Drive folder sharing in 2.5 |
| Service Account only (no delegation) | Server-to-server; no interactive login; Drive folders shared explicitly with the service account | No admin access needed; must share each folder manually (see 2.5) |
| OAuth2 (personal credentials) | Individual user's Drive; development/testing | A token file created outside xylolabs-kb, which has no consent flow |

---

### 2.1 Create or Select a Google Cloud Project

All Google API credentials live inside a **Google Cloud Project**. If you already have a project for internal tooling, you can use it. Otherwise, create a new one to keep credentials isolated.

1. Go to [https://console.cloud.google.com](https://console.cloud.google.com). Sign in with the Google account you want to use (use a Google Workspace admin account if you plan to use domain-wide delegation).

2. At the top of the page, next to the Google Cloud logo, click the **project selector** dropdown (it shows the current project name or "Select a project" if none is active).

3. In the dialog that appears:
   - To use an existing project: find it in the list and click it.
   - To create a new project: click **New Project** in the top-right of the dialog. Enter a **Project name** (e.g., `xylolabs-kb`). Leave the **Organization** and **Location** fields at their defaults unless your organization requires specific placement. Click **Create**.

4. Wait a few seconds for the project to be created, then select it from the project dropdown so it becomes the active project. The project name will appear in the top bar.

---

### 2.2 Enable Required APIs

Google APIs must be explicitly enabled before your credentials can call them.

1. In the left sidebar, click **APIs & Services**, then click **Library** in the submenu. (Or go directly to [console.cloud.google.com/apis/library](https://console.cloud.google.com/apis/library).)

2. In the search box at the top, search for and enable each of the following APIs. For each one: search for it, click on it in the results, then click the blue **Enable** button.

| API | Why it is needed |
|-----|-----------------|
| **Google Drive API** | List files and folders in Drive; download raw file content; export Google Docs, Sheets and Slides as text; query for recently modified files |
| **Google Calendar API** | The calendar sync (every Google sync reads Calendar after Drive) and the bot's calendar tools |
| **Google Tasks API** | (Optional) Only for the bot's task tools |
| **Google Docs API** | (Optional) Only for the bot's `read_google_doc` and `append_to_google_doc` tools. Indexing exports Docs text through the Drive API |
| **Google Sheets API** | (Optional) Only for the bot's Sheets tools (read, write, append, clear, metadata, add tab, initial data on creation). Indexing exports Sheets as CSV through the Drive API |
| **Google Slides API** | (Optional) Only for the bot's Slides tools (read, create, add slide, delete slide). Indexing exports Slides text through the Drive API |
| **Gmail API** | (Optional) Used only by the bot's `send_email` tool to send mail. xylolabs-kb does not read or index Gmail |

3. After enabling each API, use the browser's back button to return to the API Library and search for the next one.

4. To verify all APIs are enabled: go to **APIs & Services > Enabled APIs & services**. Every API you enabled should appear in the list.

---

### 2.3 Option A: Service Account with Domain-Wide Delegation (Recommended)

This method is recommended for production deployments in a Google Workspace organization. The service account is a non-human identity. With domain-wide delegation and `GOOGLE_IMPERSONATE_EMAIL`, the Calendar, Tasks and Gmail clients act as one user in your domain. Drive, Docs, Sheets and Slides run as the service account itself, with no subject.

**Part 1: Create the Service Account**

1. In the left sidebar of Google Cloud Console, click **IAM & Admin**, then click **Service Accounts**.

2. Click **+ Create Service Account** at the top.

3. Fill in the form:
   - **Service account name**: `xylolabs-kb` (this creates a display name; the email will be auto-generated)
   - **Service account ID**: This is auto-filled based on the name. The resulting email will look like `xylolabs-kb@your-project-id.iam.gserviceaccount.com`. Note this email. You will need it later.
   - **Service account description**: `Service account for xylolabs-kb knowledge base indexer`

4. Click **Create and Continue**.

5. On the "Grant this service account access to project" step: you do not need to assign any project-level IAM roles for this use case (Drive access is controlled by sharing with the service account, not IAM). Click **Continue** without selecting any roles.

6. On the "Grant users access to this service account" step: leave blank. Click **Done**.

7. You are now on the Service Accounts list page and can see your new service account.

**Part 2: Create and Download a JSON Key**

1. Click on the service account email you just created to open its details page.

2. Click the **Keys** tab at the top of the service account detail page.

3. Click **Add Key**, then click **Create new key** in the dropdown.

4. In the dialog, select **JSON** as the key type. Click **Create**.

5. Your browser downloads a file named something like `your-project-id-abc123def456.json`. This is your service account credentials file. Move it to a secure location inside the xylolabs-kb directory, for example:
   ```bash
   mv ~/Downloads/your-project-*.json /path/to/xylolabs-kb/credentials.json
   ```

6. **Immediately restrict the file permissions:**
   ```bash
   chmod 600 /path/to/xylolabs-kb/credentials.json
   ```
   This file is equivalent to a password: anyone with it can access all the data the service account can access.

7. Note the `client_id` field inside the JSON file. You will need it in the next part. You can view it with:
   ```bash
   jq .client_id /path/to/xylolabs-kb/credentials.json
   ```

**Part 3: Enable Domain-Wide Delegation on the Service Account**

1. Back on the service account detail page (click the service account in the list), click the **Details** tab.

2. Scroll down to find **Domain-wide delegation**. Click **Edit** (the pencil icon).

3. Check the checkbox labeled **Enable Google Workspace Domain-wide Delegation**.

4. In the **Product name for the consent screen** field, enter `Xylolabs KB Bot`.

5. Click **Save**.

6. You will now see a **View Client ID** link or the Client ID displayed directly. Note this number. It is a long numeric string like `123456789012345678901`.

**Part 4: Authorize the Service Account in Google Workspace Admin Console**

This step requires Google Workspace super-admin access. This is the step that lets the Calendar, Tasks and Gmail clients act as the user in `GOOGLE_IMPERSONATE_EMAIL`.

1. Open a new browser tab and go to [https://admin.google.com](https://admin.google.com). Sign in with your Google Workspace super-admin account (this may be a different account than the one you used for Google Cloud Console).

2. In the Admin Console, click **Security** in the left sidebar. If you do not see it, click **Show more** to expand the full menu.

3. Click **Access and data control**, then click **API controls**.

4. Scroll down to the **Domain wide delegation** section and click **Manage Domain Wide Delegation**.

5. Click **Add new** at the top of the delegation list.

6. A dialog appears with two fields:
   - **Client ID**: Enter the numeric Client ID you noted in Part 3 (from the service account's Details tab).
   - **OAuth Scopes (comma-delimited)**: Enter these three scopes on one line, separated by commas with no spaces. They are the scopes the impersonated Calendar, Tasks and Gmail clients request:

```
https://www.googleapis.com/auth/calendar,https://www.googleapis.com/auth/tasks,https://www.googleapis.com/auth/gmail.send
```

| Scope | What it allows |
|-------|---------------|
| `calendar` | Used by the Calendar client: the calendar sync and the bot's calendar tools. |
| `tasks` | Used by the Tasks client: the bot's task tools. |
| `gmail.send` | Used by the Gmail client: the `send_email` tool. xylolabs-kb never reads Gmail messages. |

7. Click **Authorize**.

8. The delegation entry appears in the list. Domain-wide delegation can take up to 10 minutes to propagate across Google's systems.

**Part 5: Configure the Impersonation Subject**

Set `GOOGLE_IMPERSONATE_EMAIL` to the Workspace user the Calendar, Tasks and Gmail clients should act as (for example `kb-bot@yourcompany.com`). The calendar sync and the bot's calendar and task tools then run as that user. Impersonation needs service account credentials: with OAuth2 credentials the connector logs a warning, skips it and runs those clients as the OAuth2 user.

The same variable is the sender of `send_email`, which fails when it is empty, whatever the credential type, and sends only to addresses in the sender's domain. `kb-gen --fetch-people` also falls back to it as the subject of its Admin SDK directory request.

Drive, Docs, Sheets and Slides do not use this setting. The connector calls them as the service account itself, with no subject, so the files it indexes are the ones the service account can reach (see 2.5), not the ones the impersonated user can reach. Leave `GOOGLE_IMPERSONATE_EMAIL` empty and every client runs as the service account.

---

### 2.4 Option B: OAuth2 for Individual User Access

Use this option when you want to index the Drive files of a specific user account. This is simpler to set up (no Admin Console access needed) but only indexes what that one user can see.

**Part 1: Configure the OAuth Consent Screen**

Before creating OAuth credentials, you must configure the OAuth consent screen that users see when authorizing the app.

1. In Google Cloud Console, go to **APIs & Services > OAuth consent screen** in the left sidebar.

2. Choose the **User Type**:
   - **Internal**: Only users within your Google Workspace organization can authorize. Choose this if the account granting access is in your org. Requires a Google Workspace account.
   - **External**: Any Google account can authorize. Choose this for personal Gmail accounts or testing.

3. Click **Create**.

4. Fill in the required fields on the "App information" page:
   - **App name**: `Xylolabs KB Bot`
   - **User support email**: Your email address
   - **Developer contact information**: Your email address

5. Click **Save and Continue**.

6. On the "Scopes" page, click **Add or Remove Scopes**. In the filter box, search for and add each of the following:
   - `https://www.googleapis.com/auth/drive`
   - `https://www.googleapis.com/auth/documents`
   - `https://www.googleapis.com/auth/spreadsheets`
   - `https://www.googleapis.com/auth/presentations`
   - `https://www.googleapis.com/auth/calendar`
   - `https://www.googleapis.com/auth/tasks`

   (Add `https://www.googleapis.com/auth/gmail.send` if the bot should send email with `send_email`. That tool also needs `GOOGLE_IMPERSONATE_EMAIL` set as the sender. With OAuth2 credentials the connector skips impersonation with a warning, so the Gmail client runs as the OAuth2 user.)

7. Click **Update**, then **Save and Continue**.

8. On the "Test users" page (shown only for External apps): click **+ Add Users** and add your own Google account email. This allows your account to approve the consent screen when you create the token, even though the app is not yet published. Click **Save and Continue**.

9. Click **Back to Dashboard**.

**Part 2: Create OAuth2 Client Credentials**

1. In the left sidebar, click **APIs & Services > Credentials**.

2. Click **+ Create Credentials** at the top, then select **OAuth client ID** from the dropdown.

3. In the "Application type" dropdown, select **Desktop app**.

4. In the **Name** field, enter `xylolabs-kb-desktop`.

5. Click **Create**.

6. A dialog shows your new **Client ID** and **Client Secret**. Click **Download JSON** to download the credentials file. (You can also close this dialog and re-download later from the Credentials page by clicking the download icon next to the credential.)

7. Save the downloaded file as `credentials.json` in the xylolabs-kb directory:
   ```bash
   mv ~/Downloads/client_secret_*.json /path/to/xylolabs-kb/credentials.json
   chmod 600 /path/to/xylolabs-kb/credentials.json
   ```

**Part 3: Provide the Token File**

xylolabs-kb has no consent flow. It never prints an authorization URL, never exchanges a code and never writes `GOOGLE_TOKEN_FILE`. With OAuth2 credentials it only reads a token file that already exists.

1. Create the token outside xylolabs-kb. Use the OAuth client from `GOOGLE_CREDENTIALS_FILE`, because the service refreshes the token with that client's ID and secret. Sign in with the Google account whose Drive you want to index, approve the consent screen you configured in Part 1, and save the token as JSON that decodes into the `oauth2.Token` type of `golang.org/x/oauth2`.

2. Set `GOOGLE_CREDENTIALS_FILE` to the credentials file from Part 2 and `GOOGLE_TOKEN_FILE` to the token file (default: `./token.json`).

3. Start xylolabs-kb. It reads the token file when it starts. The token auto-refreshes using the refresh token stored in this file.

4. If the token file is missing or cannot be parsed, the Google connector does not start. The log shows `failed to initialize google connector` and the other connectors keep running.

---

### 2.5 Sharing Files with a Service Account

xylolabs-kb calls Drive as the service account itself, with or without domain-wide delegation, so share the Drive folders you want indexed with the service account's email address.

1. Find the service account's email address. It looks like `xylolabs-kb@your-project-id.iam.gserviceaccount.com`. You can see it on the Service Accounts page in Google Cloud Console, or in the `client_email` field of the downloaded JSON key.

2. Open Google Drive in a browser ([drive.google.com](https://drive.google.com)).

3. Right-click the folder you want to share with the bot.

4. Click **Share**.

5. In the "Share with people and groups" dialog, paste the service account email address into the search field.

6. Set the permission level to **Viewer** (read-only). Never give Editor or Owner access unless needed.

7. Uncheck "Notify people" (the service account cannot receive email notifications).

8. Click **Share**.

9. The service account can now read all files in that folder and its subfolders.

10. Repeat for each folder you want indexed.

> **Limitation:** This approach requires manual re-sharing whenever new top-level folders are created. Domain-wide delegation does not remove the need to share, because Drive requests carry no subject.

---

### 2.6 Environment Variables Summary

```env
# Google is auto-enabled when the file named by GOOGLE_CREDENTIALS_FILE exists.

# Path to your credentials file:
# - For service account: the downloaded JSON key file
# - For OAuth2: the downloaded client_secret_*.json file
GOOGLE_CREDENTIALS_FILE=./credentials.json

# Path to an existing OAuth2 token file (JSON). The service only reads it.
# Not used for service accounts.
GOOGLE_TOKEN_FILE=./token.json

# How often to poll Google Drive for new or modified files
# Valid units: s (seconds), m (minutes), h (hours)
GOOGLE_SYNC_INTERVAL=5m

# Comma-separated Drive folder IDs to index.
# Leave empty to index all files accessible to the credential.
# Find folder IDs from the URL when viewing the folder in Drive:
#   https://drive.google.com/drive/folders/1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVE2upms
#   Folder ID: 1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVE2upms
GOOGLE_DRIVE_FOLDERS=

# Comma-separated OAuth scopes. Leave unset to use the defaults:
# drive, documents, spreadsheets, presentations, calendar, tasks, gmail.send
# (each under https://www.googleapis.com/auth/)
# GOOGLE_SCOPES=

# Workspace user that the Calendar, Tasks and Gmail clients act as.
# Service account credentials only. The send_email tool needs it.
GOOGLE_IMPERSONATE_EMAIL=
```

---

### 2.7 Verification

**Step 1: Verify service account credentials are valid**

```bash
# Install the Google Cloud CLI if not already installed, then:
gcloud auth activate-service-account \
    --key-file=/path/to/xylolabs-kb/credentials.json

gcloud auth list
# Should show your service account as active
```

**Step 2: Verify the bot can list Drive files**

Start xylolabs-kb and check the logs for the Google connector:

```
{"time":"2025-12-01T09:00:00.412733Z","level":"INFO","msg":"google connector enabled"}
{"time":"2025-12-01T09:00:00.518264Z","level":"INFO","msg":"starting google sync","component":"google-connector"}
{"time":"2025-12-01T09:00:09.226051Z","level":"INFO","msg":"google sync complete","component":"google-connector","files":356}
```

If you see errors, check the troubleshooting section below.

**Step 3: Verify via the API**

With `CONSOLE_PASSWORD` set, the `/api/v1/` routes answer 401 to a request without a console session unless it comes directly from a loopback address.

```bash
curl "http://localhost:8080/api/v1/search?q=test&source=google&limit=1"
```

If documents appear with `"source": "google"`, the connector is working.

```bash
curl http://localhost:8080/api/v1/stats
# Check documents_by_source.google is greater than 0
```

---

### 2.8 Common Pitfalls and Troubleshooting

**"Error 403: The caller does not have permission"**

Possible causes:
- The required API (Drive, Docs, or Sheets) is not enabled in Google Cloud Console. Return to step 2.2 and enable all required APIs.
- For OAuth2: the account you signed in with when you created the token does not have access to the file or folder being requested.
- The service account was not shared on the specific file/folder.

**"Error 401: Invalid Credentials" or "invalid_grant"**

For OAuth2: the token file (`GOOGLE_TOKEN_FILE`) is stale, corrupted, or the refresh token has been revoked. xylolabs-kb has no OAuth flow to trigger and never writes this file. Replace it with a new token created outside xylolabs-kb and restart the bot:
```bash
cp /path/to/new-token.json ./token.json
./bin/xylolabs-kb
```

For service accounts: the JSON key file has been deleted from Google Cloud Console, or the file path in `GOOGLE_CREDENTIALS_FILE` is wrong.

**"Error 404: File not found"**

The file ID stored in the bot's database no longer exists in Drive (it was deleted or moved to Trash). The bot will skip the file on next sync.

**"insufficientPermissions" when reading Docs, Sheets or Slides content**

Indexing exports Docs, Sheets and Slides files as text through the Drive API, so it needs the Drive scope (`drive` by default). The bot's tools for these files call the Docs, Sheets and Slides APIs and need the `documents`, `spreadsheets` and `presentations` scopes. Make sure the scope for the failing call is in `GOOGLE_SCOPES` (a service account requests exactly that list) or, for OAuth2, on the consent screen (step 2.4 Part 1). For OAuth2 you will also need to create the token file again with the new scope included.

**OAuth2 consent screen shows `This app isn't verified`**

For External user type apps, Google shows a warning screen. Click **Advanced** (small link at the bottom), then **Go to Xylolabs KB Bot (unsafe)**. For internal use you can safely proceed. To remove the warning permanently, you would need to go through Google's app verification process, which is only needed for public-facing applications.

**Service account impersonation fails with "Client is unauthorized to retrieve access tokens using this method"**

Domain-wide delegation is not enabled on the service account, it is not yet propagated (this can take up to 10 minutes after setup in the Admin Console), or the Client ID used in the Admin Console does not match the service account's actual Client ID. Verify by re-checking the Client ID in the service account's Details tab in Google Cloud Console, and compare it to what is entered in the Admin Console delegation entry.

---

## 3. Notion Setup

### Prerequisites

- A Notion workspace where you have **Owner** or **Workspace Member** access.
- The pages you want indexed must be accessible to you (you can view them in Notion).
- A Notion account. Integrations are per-workspace, not per-user.

---

### 3.1 Creating a Notion Integration

Notion integrations are **internal** (private to your workspace) and use a single long-lived API key. There is no OAuth flow or public app approval process, so the token is generated immediately.

1. Open [https://www.notion.so/my-integrations](https://www.notion.so/my-integrations) in your browser. Sign in if prompted.

2. Click **+ New integration** at the top of the page.

3. You are on the integration creation form. Fill in the following fields:

   - **Name**: `Xylolabs KB` (this name will appear to workspace members when you add the integration to a page, so make it recognizable).
   - **Logo**: Optional. You can upload an icon to make the integration visually identifiable.
   - **Associated workspace**: Click the dropdown and select the Notion workspace you want to index. If you manage multiple workspaces, make sure this is the correct one.

4. Under **Capabilities**, select:
   - **Read content** (required to read page content)
   - **Read comments** (optional)
   - **Read user information including email addresses** (optional; include for author attribution)
   - **Insert content**: leave unchecked for indexing only (the sync only reads). Check it if the bot should create or append to Notion pages, because `create_notion_page` and `update_notion_page` use the same `NOTION_API_KEY`
   - **Update content**: leave unchecked for indexing only. Check it together with **Insert content** if the bot should write to Notion
   - **No user information** / **No email addresses**: leave unchecked if you want author info

5. Click **Submit** at the bottom.

6. You are taken to the integration's configuration page. At the top under **Secrets**, you will see the **Internal Integration Token**. Click **Show** to reveal it, then click the copy icon.

   The token begins with `ntn_` followed by a long alphanumeric string (the newer token format). Older integrations may use a token beginning with `secret_`. Both are valid.

   This is your `NOTION_API_KEY`. Store it securely.

> **Token behavior:** This token does not expire on its own. If you delete the integration from the Notion settings, the token is immediately revoked. You can also regenerate the token at any time from this page (click **Regenerate** next to the token), which invalidates the old token immediately. Update `NOTION_API_KEY` in your `.env` whenever you regenerate.

---

### 3.2 Granting Page Access

**Notion integrations have no access to any page by default.** You must explicitly connect the integration to each page you want it to access. Connecting a parent page grants access to all child pages.

1. Open Notion (browser or desktop app).

2. Navigate to the page you want the integration to access. Click on it in the left sidebar to open it.

3. In the top-right corner of the page, click the **...** button (three horizontal dots, also called the "More" menu). In newer Notion versions this may appear as a settings icon or be accessible via the top-right menu.

4. In the dropdown menu that appears, click **Connections** (in some Notion versions this is labeled "Add connections" or found under "Settings").

5. A search box appears labeled "Search for connections". Type the name of your integration (e.g., `Xylolabs KB`).

6. Click on your integration in the results. Notion will ask you to confirm: "Xylolabs KB will be able to read content from this page and subpages." Click **Confirm**.

7. A confirmation message appears briefly. The integration now has read access to this page and recursively to all pages and databases nested under it.

8. Repeat for each root-level page or database you want indexed.

**Strategy for broad access:** To grant access to most of your workspace content, connect the integration to your top-level pages (the pages that appear directly in your sidebar without indentation). This will recursively grant access to everything nested beneath them.

**Strategy for selective access:** Connect only specific sections, for example only the "Engineering" and "Product" top-level pages, excluding "HR" and "Finance".

---

### 3.3 Finding Page IDs

The `NOTION_ROOT_PAGES` environment variable takes the **page IDs** of the root pages you have shared with the integration. It is optional: when it is empty, the connector lists every page the integration can access through the Notion Search API. A page ID is a 32-character hexadecimal string that uniquely identifies a page in Notion.

**Method 1: From the browser URL**

1. Open a page in Notion in your web browser.

2. Look at the URL in the address bar. It will look like one of these formats:
   - `https://www.notion.so/Your-Workspace/Page-Title-abc123def456abc123def456abc123de`
   - `https://www.notion.so/abc123def456abc123def456abc123de`
   - `https://www.notion.so/yourworkspace/Page-Title-abc123def456abc123def456abc123de`

3. The page ID is the **last 32 characters** of the URL, potentially preceded by a hyphen and a title prefix. In the example above: `abc123def456abc123def456abc123de`.

4. The ID may or may not have hyphens in the URL. Notion's API accepts both formats:
   - With hyphens: `abc123de-f456-abc1-23de-f456abc123de`
   - Without hyphens: `abc123def456abc123def456abc123de`

   Both work in `NOTION_ROOT_PAGES`.

**Method 2: From the Notion desktop app**

1. Right-click on a page in the sidebar.

2. Select **Copy link** from the context menu.

3. Paste the link somewhere and extract the 32-character hex string from the end of the URL.

**Method 3: From the API**

After configuring your API key, you can search for pages using the API:

```bash
curl -s \
     -H "Authorization: Bearer ntn_your-api-key" \
     -H "Notion-Version: 2022-06-28" \
     -H "Content-Type: application/json" \
     -d '{"query": "Your Page Title"}' \
     https://api.notion.com/v1/search | jq '.results[] | {id: .id, title: (.properties.title.title[0].plain_text // .title[0].plain_text // "untitled")}'
```

This returns page IDs alongside their titles.

---

### 3.4 API Version Compatibility

xylolabs-kb uses the Notion API version **`2022-06-28`**. This version string must be sent in the `Notion-Version` header on every API request.

Notion uses date-based versioning. Each version introduces changes to the API response format; specifying a version ensures the connector receives a predictable response structure.

If you are building on top of xylolabs-kb or writing custom scripts to interact with the Notion API, always include `Notion-Version: 2022-06-28` in your headers.

---

### 3.5 Environment Variables Summary

```env
# Notion is auto-enabled when NOTION_API_KEY is set.

# Internal Integration Token — from notion.so/my-integrations
# Starts with ntn_ (newer) or secret_ (older)
NOTION_API_KEY=ntn_your-notion-api-key-here

# How often to poll Notion for new or updated pages
# Valid units: s (seconds), m (minutes), h (hours)
NOTION_SYNC_INTERVAL=5m

# Optional. Comma-separated root page IDs to index. When empty, every page the integration can access is indexed.
# The connector recursively indexes all child pages and databases under each root.
# Example:
#   NOTION_ROOT_PAGES=abc123def456abc123def456abc123de,fedcba987654fedcba987654fedcba98
NOTION_ROOT_PAGES=
```

---

### 3.6 Verification

**Step 1: Verify the API key is valid**

```bash
curl -s \
     -H "Authorization: Bearer ntn_your-api-key" \
     -H "Notion-Version: 2022-06-28" \
     https://api.notion.com/v1/users/me | jq .
```

A successful response:

```json
{
  "object": "user",
  "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "Xylolabs KB",
  "avatar_url": null,
  "type": "bot",
  "bot": {
    "owner": {
      "type": "workspace",
      "workspace": true
    },
    "workspace_name": "Your Workspace Name"
  }
}
```

If you see `{"object":"error","status":401,"code":"unauthorized","message":"..."}`, the API key is wrong. Check that you copied the full token including the `ntn_` prefix.

**Step 2: Verify page access**

```bash
# Replace PAGE_ID with one of your root page IDs
curl -s \
     -H "Authorization: Bearer ntn_your-api-key" \
     -H "Notion-Version: 2022-06-28" \
     https://api.notion.com/v1/pages/YOUR-PAGE-ID | jq '{id: .id, title: (.properties.title.title[0].plain_text // "check .title field")}'
```

If you see `{"object":"error","status":404}`, the page either does not exist at that ID or the integration has not been connected to it. Return to step 3.2 and connect the integration to that page.

**Step 3: Verify in xylolabs-kb**

Start the service and check the logs:

```
{"time":"2025-12-01T09:00:00.412733Z","level":"INFO","msg":"notion connector enabled"}
{"time":"2025-12-01T09:00:00.518264Z","level":"INFO","msg":"starting notion sync","component":"notion-connector"}
{"time":"2025-12-01T09:00:21.640918Z","level":"INFO","msg":"notion sync complete","component":"notion-connector","pages":84}
```

Then verify via the search API:

```bash
curl "http://localhost:8080/api/v1/search?q=test&source=notion&limit=1"
curl http://localhost:8080/api/v1/stats
# Check documents_by_source.notion is greater than 0
```

---

### 3.7 Common Pitfalls and Troubleshooting

**Pages not being indexed / "Could not find page" error**

The most common cause: the integration was not connected to the page. Return to step 3.2 and connect the integration to each root page.

**Page ID is wrong**

Notion page URLs contain the page title (hyphenated) before the ID. For example: `https://www.notion.so/Your-Page-Title-abc123def456abc123def456abc123de`. Only the last 32 characters (`abc123def456abc123def456abc123de`) are the ID. Everything before and including the last hyphen is the title. Do not include hyphens unless you are using the UUID format (`abc123de-f456-abc1-23de-f456abc123de`).

**"API token is invalid" (401 error)**

The token was not copied fully, or the integration was deleted from the workspace. Go back to [notion.so/my-integrations](https://www.notion.so/my-integrations) and copy the token again. If the integration was deleted, create a new one and reconnect it to all pages.

**"Insufficient permissions" (403 error)**

The integration does not have the capability required for the operation. Return to [notion.so/my-integrations](https://www.notion.so/my-integrations), click on your integration, and enable the required capabilities under the "Capabilities" section.

**Databases not being indexed**

Databases must also be connected to the integration the same way as pages. In Notion, navigate to the database view, click **...** at the top right, go to **Connections**, and add the integration.

**Child pages are accessible but content is empty**

Some Notion page types (Synced Blocks, Linked Databases) may not export content via the API. This is a Notion API limitation: the content is stored in the source page, not the synced copy. Index the original source page instead.

**Rate limiting (HTTP 429)**

The Notion API has a rate limit of approximately 3 requests per second per integration. If you are indexing a large workspace (thousands of pages), you may encounter 429 errors. xylolabs-kb throttles its own requests to that rate, so a large workspace takes longer to sync.

---

## 4. Discord Setup

### Prerequisites

- A Discord account with a server where you have admin permissions.
- A Discord application with a bot user (created in the steps below).

**App vs. Bot:** A Discord *Application* is the container that holds your bot's configuration, credentials, and permissions. A *Bot User* is the member that appears in your server and sends/reads messages. You need two credentials: the **Bot Token** (used to authenticate as the bot user) and the **Guild ID** (identifies which server to monitor).

---

### 4.1 Create a Discord Application

1. Open [https://discord.com/developers/applications](https://discord.com/developers/applications) in your browser. Sign in with your Discord account if prompted.

2. Click the **New Application** button near the top right of the page.

3. In the dialog that appears, enter a name for your application, for example `Xylolabs Knowledge Bot`. This name is visible to users when the bot is added to a server.

4. Accept the Developer Terms of Service if prompted, then click **Create**.

5. You are now on the **General Information** page for your new application.

6. Keep this browser tab open. You will navigate to other sections of this panel throughout the setup.

---

### 4.2 Create a Bot User

1. In the left sidebar, click **Bot**.

2. Click **Add Bot** (if a bot user has not already been created for this application). Confirm when prompted.

3. Under the bot's username, click **Reset Token** (or **Copy** if a token is already visible). A dialog will warn you that the existing token will be invalidated. Confirm and then **copy the new token immediately**. This is your `DISCORD_BOT_TOKEN`. Store it in a password manager or directly into your `.env` file. Discord will not show you this token again after you navigate away.

4. Scroll down to the **Privileged Gateway Intents** section. These intents require explicit opt-in because they expose sensitive data:
   - **MESSAGE CONTENT INTENT**: Required. Without this, the bot can see that a message was sent but cannot read its text content. Turn this **On**.
   - **SERVER MEMBERS INTENT**: Optional. Required only if you need to resolve user display names or member metadata. Turn this **On** if you need author attribution beyond user IDs.

5. Click **Save Changes** at the bottom of the page.

The bot token is equivalent to a password. Anyone with this token can act as your bot. Never commit it to version control, share it in chat, or include it in client-side code.

---

### 4.3 Invite the Bot to Your Server

The bot must be explicitly invited to your server with the correct permissions before it can read or interact with any channels.

1. In the left sidebar, click **OAuth2**, then click **URL Generator** in the submenu.

2. Under **Scopes**, select the following checkboxes:
   - `bot`: Grants the application permission to join as a bot user.
   - `applications.commands`: Required if you plan to register slash commands (optional for read-only indexing).

3. A **Bot Permissions** panel appears below once `bot` is selected. Check the following permissions:
   - **Read Messages/View Channels**: Required to see channels and their contents.
   - **Read Message History**: Required to backfill historical messages. Without this, the bot can only see new messages sent after it joined.
   - **Send Messages**: Required if the bot needs to respond or confirm actions.
   - **Add Reactions**: Optional. Useful for reaction-based acknowledgment flows.
   - **Attach Files**: Optional. Required if the bot sends file attachments in responses.

4. Scroll to the bottom of the page to find the **Generated URL**. Copy this URL and open it in a new browser tab.

5. A Discord authorization page appears. From the **Add to Server** dropdown, select the server where you want to install the bot. Click **Continue**, review the permissions, and click **Authorize**.

6. Complete any CAPTCHA if shown. The bot now appears in your server's member list, though it will show as offline until the service starts.

---

### 4.4 Get Your Server (Guild) ID

Discord refers to servers internally as "guilds". The Guild ID is required to tell xylolabs-kb which server to monitor.

1. Open the Discord client (desktop app or browser at [discord.com/app](https://discord.com/app)).

2. Open **User Settings** by clicking the gear icon near the bottom left, next to your username.

3. Go to **App Settings** → **Advanced**.

4. Enable the **Developer Mode** toggle. This adds copy-ID options to right-click menus.

5. Close Settings and return to your server list on the left sidebar.

6. Right-click your server's icon or name. A context menu appears with a **Copy Server ID** option at the bottom. Click it.

7. Paste the copied value somewhere safe. This is your `DISCORD_GUILD_ID`, a long numeric string (for example, `123456789012345678`).

---

### 4.5 Environment Variables Summary

Add the following to your `.env` file (or equivalent secrets configuration):

```bash
# Required: Discord is auto-enabled when both of these are set
DISCORD_BOT_TOKEN=your-bot-token-here
DISCORD_GUILD_ID=your-guild-id-here

# Optional
DISCORD_SYNC_INTERVAL=5m       # How often to poll for new messages (default: 5m)
```

| Variable | Required | Description | Example Value |
|----------|----------|-------------|---------------|
| `DISCORD_BOT_TOKEN` | Yes (if Discord enabled) | Bot User Token | (long alphanumeric string) |
| `DISCORD_GUILD_ID` | Yes (if Discord enabled) | Server (Guild) ID | `123456789012345678` |
| `DISCORD_SYNC_INTERVAL` | No | Polling interval for new messages | `5m` (e.g., 30s, 2m, 1h) |

---

### 4.6 Verification

**Step 1: Verify the bot token**

```bash
curl -s \
     -H "Authorization: Bot YOUR_DISCORD_BOT_TOKEN" \
     https://discord.com/api/v10/users/@me | jq '{id: .id, username: .username, bot: .bot}'
```

A successful response looks like:

```json
{
  "id": "123456789012345678",
  "username": "Xylolabs Knowledge Bot",
  "bot": true
}
```

If you see `{"code": 0, "message": "401: Unauthorized"}`, the token is wrong or has been reset. Return to step 4.2 and copy a fresh token.

**Step 2: Verify the bot is in the server**

After starting the service, the bot should appear **online** in your server's member list (under a role or in the members panel). If it shows as offline, the service is not running or is failing to connect. Check the service logs for `DISCORD_BOT_TOKEN` or websocket connection errors.

**Step 3: Verify in xylolabs-kb**

Start the service and check the logs:

```
{"time":"2025-12-01T09:00:00.412733Z","level":"INFO","msg":"discord connector enabled"}
{"time":"2025-12-01T09:00:00.518264Z","level":"INFO","msg":"starting discord sync","component":"discord-connector"}
{"time":"2025-12-01T09:01:12.095772Z","level":"INFO","msg":"discord sync complete","component":"discord-connector","messages":2310}
```

Then verify via the search API:

```bash
curl "http://localhost:8080/api/v1/search?q=test&source=discord&limit=1"
curl http://localhost:8080/api/v1/stats
# Check documents_by_source.discord is greater than 0
```

---

### 4.7 Common Pitfalls and Troubleshooting

**Bot doesn't appear online / service fails to connect**

The most common cause is a wrong or expired `DISCORD_BOT_TOKEN`. Tokens are invalidated when you click "Reset Token" in the Developer Portal. Verify the token value in your `.env` and restart the service.

**Messages are visible in server but content is not being indexed**

The **MESSAGE CONTENT INTENT** is not enabled. Go to [discord.com/developers/applications](https://discord.com/developers/applications) → your application → **Bot** → enable **MESSAGE CONTENT INTENT** → Save Changes. Restart the service.

**"Missing Access" or "Missing Permissions" errors in logs**

The bot does not have the required channel permissions. Either the server-level permissions granted during the OAuth2 invite are insufficient, or a channel has overrides that block the bot. In Discord, go to the channel settings → **Permissions** and ensure the bot's role allows **View Channel** and **Read Message History**.

**Messages not being backfilled / only new messages are indexed**

The bot is missing the **Read Message History** permission. This must be granted both at the server level (during the OAuth2 invite) and at the channel level (no deny overrides). See "Missing Access" troubleshooting above.

**`DISCORD_GUILD_ID` is wrong or not found**

Confirm Developer Mode is enabled in Discord settings (step 4.4), then right-click the server name and re-copy the ID. Guild IDs are numeric strings. If yours contains letters, it is not a valid Guild ID.

**Rate limiting (HTTP 429) during initial sync**

Discord's API enforces per-route rate limits. xylolabs-kb throttles its own sync requests, so a large server with many channels and message history takes longer on the first sync. Subsequent incremental syncs are faster.

---

## 5. Quick Reference: Environment Variables

| Variable | Required | Description | Example Value | Where to Obtain |
|----------|----------|-------------|---------------|-----------------|
| `LOG_LEVEL` | No | Log verbosity | `info` | n/a (choose: debug/info/warn/error) |
| `DB_PATH` | No | SQLite database file path | `./data/xylolabs-kb.db` | n/a (choose a path) |
| `ATTACHMENT_PATH` | No | Not used; nothing is written to it | `./data/attachments` | n/a |
| `API_HOST` | No | HTTP server bind address | `0.0.0.0` | n/a |
| `API_PORT` | No | HTTP server port | `8080` | n/a |
| `SLACK_BOT_TOKEN` | Yes (if Slack enabled) | Bot User OAuth Token | `xoxb-...` | api.slack.com/apps → OAuth & Permissions → Bot User OAuth Token |
| `SLACK_APP_TOKEN` | Yes (if Slack enabled) | App-Level Token for Socket Mode | `xapp-...` | api.slack.com/apps → Socket Mode → App-Level Token |
| `SLACK_SIGNING_SECRET` | No | Read from the environment but not used | n/a | n/a |
| `SLACK_SYNC_INTERVAL` | No | Polling interval for backfill | `60s` | n/a (e.g., 30s, 2m, 1h) |
| `GOOGLE_CREDENTIALS_FILE` | Yes (if Google enabled) | Path to credentials JSON | `./credentials.json` | Google Cloud Console → Credentials → Download |
| `GOOGLE_TOKEN_FILE` | Yes (OAuth2 credentials only) | Path to the OAuth2 token file | `./token.json` | n/a (create it outside xylolabs-kb, which only reads it) |
| `GOOGLE_SYNC_INTERVAL` | No | Polling interval for Drive changes | `5m` | n/a |
| `GOOGLE_DRIVE_FOLDERS` | No | Folder IDs to index (empty = all) | `1BxiMV...` | Drive folder URL: last segment |
| `GOOGLE_SCOPES` | No | Comma-separated OAuth scopes the connector requests (replaces the defaults) | `https://www.googleapis.com/auth/drive,https://www.googleapis.com/auth/calendar` | n/a (default: drive, documents, spreadsheets, presentations, calendar, tasks, gmail.send) |
| `GOOGLE_IMPERSONATE_EMAIL` | No | Workspace user the Calendar, Tasks and Gmail clients act as, and the sender of `send_email` | `kb-bot@yourcompany.com` | A user in your Google Workspace domain |
| `NOTION_API_KEY` | Yes (if Notion enabled) | Internal Integration Token | `ntn_...` | notion.so/my-integrations → [integration] → Internal Integration Token |
| `NOTION_SYNC_INTERVAL` | No | Polling interval for page changes | `5m` | n/a |
| `NOTION_ROOT_PAGES` | No | Root page IDs to crawl (empty = every page the integration can access) | `abc123...,def456...` | Notion page URL → last 32-char hex segment |
| `DISCORD_BOT_TOKEN` | Yes (if Discord enabled) | Bot User Token | (long alphanumeric string) | discord.com/developers/applications → [app] → Bot → Reset Token |
| `DISCORD_GUILD_ID` | Yes (if Discord enabled) | Server (Guild) ID | `123456789012345678` | Discord client → Developer Mode → right-click server → Copy Server ID |
| `DISCORD_SYNC_INTERVAL` | No | Polling interval for new messages | `5m` | n/a (e.g., 30s, 2m, 1h) |

---

## 6. Security Best Practices

### Never commit tokens to version control

All tokens (`SLACK_BOT_TOKEN`, `SLACK_APP_TOKEN`, `NOTION_API_KEY`, `DISCORD_BOT_TOKEN`, `credentials.json`, `token.json`) must never be committed to git. The `.gitignore` in xylolabs-kb already excludes `.env` and common credential files, but always verify:

```bash
git status
# If .env or credentials.json appears, do NOT git add them
```

If you accidentally commit a secret, **rotate it immediately** (generate a new token and revoke the old one). Do not rely on git history rewriting to protect it, as the secret may already be in remote logs.

### Use `.env` files properly

The `.env` file is for local development. For production:
- Use a secrets manager such as **HashiCorp Vault**, **AWS Secrets Manager**, **GCP Secret Manager**, or **Azure Key Vault** to inject environment variables at runtime.
- For Docker deployments, use Docker secrets or your orchestrator's secret management (Kubernetes Secrets, Docker Swarm secrets).
- For systemd services, use `EnvironmentFile` pointing to a file with restricted permissions (`chmod 600`).

### Principle of least privilege

- **Slack**: Only add the scopes you use. If the bot does not need to answer direct messages, do not add `im:history` and `im:read`. If you do not need file attachments, omit `files:read`.
- **Google**: Set `GOOGLE_SCOPES` to only the scopes you use. The defaults are `drive`, `documents`, `spreadsheets`, `presentations`, `calendar` and `tasks` (all read-write) and `gmail.send`. xylolabs-kb only sends mail through Gmail and never reads it, so `gmail.readonly` is not needed. Share only the Drive folders you want indexed with the service account. `GOOGLE_DRIVE_FOLDERS` limits only the full sync that runs when no cursor is saved (the first sync). The change syncs after it have no folder filter.
- **Notion**: For indexing only, enable "Read content". Add "Read user information" only if you need author attribution. Add "Insert content" and "Update content" only if the bot should create or append to Notion pages.
- **Discord**: Only grant the bot permissions it needs. For read-only indexing, omit **Send Messages**, **Add Reactions**, and **Attach Files** if those features are not used. Disable **SERVER MEMBERS INTENT** if user name resolution is not required.

### Rotate tokens periodically

| Token | Recommended rotation | How to rotate |
|-------|---------------------|---------------|
| `SLACK_BOT_TOKEN` | Annually or on team member departure | Reinstall the Slack app; a new token is generated |
| `SLACK_APP_TOKEN` | Annually | Delete the App-Level Token in Socket Mode settings and create a new one |
| `NOTION_API_KEY` | Annually | Click "Regenerate" in the integration settings |
| Google service account key | Every 90 days | Create a new key in Cloud Console; delete the old one |
| Google OAuth2 token | Auto-refreshes | Manually revoke at [myaccount.google.com/permissions](https://myaccount.google.com/permissions) if needed |
| `DISCORD_BOT_TOKEN` | Annually or if compromised | Click "Reset Token" in Developer Portal → Bot; update `.env` and restart |

### Audit access logs

- **Slack**: Workspace owners can view app activity in the Slack Admin dashboard under **Apps** → your app.
- **Google**: Go to Google Cloud Console → **APIs & Services** → **Credentials** to see last-used timestamps. Enable **Cloud Audit Logs** for detailed access logging.
- **Notion**: Go to [notion.so/my-integrations](https://www.notion.so/my-integrations) → your integration → **Activity** (if available) to see recent API calls.
- **Discord**: Go to [discord.com/developers/applications](https://discord.com/developers/applications) → your application → **OAuth2** to review authorized scopes. Use Discord's **Server Audit Log** (Server Settings → Audit Log) to review bot actions within your server.

### Secure the credentials files

```bash
# Service account JSON key
chmod 600 /path/to/xylolabs-kb/credentials.json

# OAuth2 token cache
chmod 600 /path/to/xylolabs-kb/token.json

# Environment file
chmod 600 /path/to/xylolabs-kb/.env
```

Do not run xylolabs-kb as root. Use a dedicated system user with access only to the data directory and credential files.

### Production secrets management

For production deployments, avoid using a `.env` file and instead inject secrets directly as environment variables from your secrets manager:

```bash
# Example: AWS Secrets Manager + systemd
ExecStartPre=/usr/local/bin/fetch-secrets.sh
# Where fetch-secrets.sh retrieves secrets and exports them

# Or use a tool like chamber, envconsul, or bank-vaults
# that injects secrets from your vault at process start time
```
