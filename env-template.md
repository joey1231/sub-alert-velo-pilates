# Environment Variables — Velo Pilates Sub Request Alert

Set these in **n8n → Settings → Variables** (cloud) or in your container/process env (self-hosted). Secrets (webhook URLs, SMTP creds) should live in n8n **Credentials** where possible; the two plain values (`STUDIO_NAME`, `STUDIO_TIMEZONE`) are safe as raw env.

Copy this block into a `.env` for self-hosted Docker deploys; replace every `CHANGE_ME`.

```bash
# ------------------------------------------------------------------
# Velo Pilates — Sub Request Alert (n8n workflow)
# ------------------------------------------------------------------

# Slack Incoming Webhook for the staff pool channel (e.g. #subs-needed).
# Obtain: https://api.slack.com/apps  → your app → Incoming Webhooks
#   → Add New Webhook to Workspace → pick the staff channel → copy URL.
SLACK_STAFF_WEBHOOK_URL=https://hooks.slack.com/services/TXXXXXXXX/BXXXXXXXX/CHANGE_ME

# Studio Manager's inbox — receives the high-priority HTML email.
# Obtain: studio operations. Typically manager@velopilates.com.
MANAGER_EMAIL=manager@velopilates.com

# Slack OR Discord Incoming Webhook for the ops channel (#n8n-errors).
# Obtain:
#   Slack   — https://api.slack.com/apps  → Incoming Webhooks (separate channel)
#   Discord — Server Settings → Integrations → Webhooks → New Webhook
# The workflow body is shaped to work against either vendor.
ERROR_NOTIFICATION_WEBHOOK=https://hooks.slack.com/services/TXXXXXXXX/BYYYYYYYY/CHANGE_ME

# Display name used in Slack headers and email subjects.
# Default: "Velo Pilates". Override for staging / sister studios.
STUDIO_NAME=Velo Pilates

# IANA timezone used by Luxon to render the submitted ISO datetime.
# Default: "America/Los_Angeles". Change if the studio relocates.
STUDIO_TIMEZONE=America/Los_Angeles
```

---

## Detail per variable

### `SLACK_STAFF_WEBHOOK_URL` — required
- **Purpose:** POST target for the Block-Kit staff notification.
- **Example:** `https://hooks.slack.com/services/T01ABCD/B02EFGH/abc123xyz...`
- **How to obtain:**
  1. `api.slack.com/apps` → **Create New App** → *From scratch* (or reuse an existing studio app).
  2. Sidebar → **Incoming Webhooks** → toggle on.
  3. **Add New Webhook to Workspace** → select the staff pool channel (e.g. `#subs-needed`) → **Allow**.
  4. Copy the generated URL.
- **Rotation:** Re-generate by deleting the webhook row and adding a new one. Update n8n env and restart (or just re-save if using n8n Variables).
- **Security:** Anyone with this URL can post to the channel — store only in n8n, never in git.

### `MANAGER_EMAIL` — required
- **Purpose:** `To:` address on the high-priority email leg.
- **Example:** `manager@velopilates.com`
- **How to obtain:** ask the studio owner. Prefer a shared alias (`manager@…`, `ops@…`) over an individual so coverage survives staff changes.
- **Notes:** On Google Workspace you can create a group (`manager@`) that fans to the owner plus assistant manager.

### `ERROR_NOTIFICATION_WEBHOOK` — required
- **Purpose:** POST target for the ops failure embed. Dedicated channel so staff never see stack traces.
- **Example (Slack):** `https://hooks.slack.com/services/T01ABCD/B09OPS/errorhooksecret`
- **Example (Discord):** `https://discord.com/api/webhooks/123456789/abc-DEF_ghi...`
- **How to obtain:**
  - **Slack:** same steps as the staff webhook but point it at `#n8n-errors` (create the channel first — private, invite Dan + on-call only).
  - **Discord:** *Server Settings → Integrations → Webhooks → New Webhook* → pick `#n8n-errors` → *Copy Webhook URL*.
- **Payload shape:** the workflow sends both `text` (Slack picks this up) and `embeds` (Discord picks these up). No change needed when switching vendors.

### `STUDIO_NAME` — optional (default `Velo Pilates`)
- **Purpose:** Cosmetic — appears in the Slack header ("Sub Needed at **Velo Pilates**") and anywhere else the workflow renders the studio's name.
- **Example:** `Velo Pilates Pacific Heights`
- **How to obtain:** marketing's preferred long-form name.

### `STUDIO_TIMEZONE` — optional (default `America/Los_Angeles`)
- **Purpose:** Luxon zone passed to `DateTime.fromISO(raw, { zone })` so submitted times render in studio-local. Also drives the workflow `settings.timezone`.
- **Example:** `America/Los_Angeles`, `America/New_York`, `Europe/London`.
- **How to obtain:** IANA database (`tzdata`) — whatever zone the physical studio operates in. **Do not** use UTC offsets like `-08:00`; they don't DST.

---

## Credentials (not env — stored in n8n Credentials UI)

| Credential name | Type | Used by | How to obtain |
|---|---|---|---|
| **Velo Pilates Manager Email** | SMTP (or Gmail OAuth2) | `Email: Notify Studio Manager` | SMTP: host/port/user/pass from the studio mail provider (e.g. Google Workspace SMTP relay, Mailgun, SES). Gmail OAuth2: click "Sign in with Google" in the n8n credential form; grant access for the `no-reply@velopilates.com` sending identity. |

If you switch the email node from `emailSend` (SMTP) to `gmail` (OAuth), rename this credential to match — the workflow references it by name.
