<div align="center">

# Velo Pilates — Automated Instructor Substitution Alert System

### Workflow Documentation

**Date:** 2026-04-12
**Prepared by:** Sage, Technical Writer — Joey Architect (design), Dan (implementation)
**Prepared for:** Velo Pilates — Studio Operations
**Version:** 1.0

</div>

---

## 1. Overview

When a Velo Pilates instructor cannot teach a scheduled class, they submit a hosted n8n Sub Request form. The workflow formats the date into a human-friendly phrase, branches on class type to flag **Reformer** classes as `[URGENT: REFORMER]`, and fans out a Block Kit notification to the staff Slack channel alongside a high-priority HTML email to the Studio Manager. If either notification leg fails, an error branch posts the request payload plus failure context to a dedicated ops webhook so nothing is lost silently.

---

## 2. Prerequisites

Before you start, confirm the following are in place:

- **n8n instance** (self-hosted or cloud), version supporting `formTrigger` typeVersion 2 and `httpRequest` typeVersion 4.2.
- **Slack workspace** with permission to create an Incoming Webhook app targeting the staff pool channel (e.g. `#subs-needed`).
- **Email provider** for the manager notification — Google Workspace (Gmail OAuth2) or any SMTP relay (Mailgun, SES, Fastmail, Workspace SMTP).
- **Dedicated ops channel** for error notifications — either a second Slack Incoming Webhook pointed at `#n8n-errors`, or a Discord webhook on the ops server. The workflow body is shaped to work against either vendor.
- **Admin access** to the n8n workflow and credentials UI.

> [!NOTE]
> Create the private `#n8n-errors` channel first and invite only the on-call rotation. Staff should never see stack traces.

---

## 3. Credentials to Add

Add the following in **n8n → Credentials → New**. Reference the credential by its exact name; the workflow binds to it by name.

| Credential Name in n8n | Type | Fields to provide | Where to get it |
|---|---|---|---|
| **Velo Pilates Manager Email** | SMTP **or** Gmail OAuth2 | **SMTP:** host, port, user, password, secure (TLS). **Gmail OAuth2:** click *Sign in with Google*, grant access for the `no-reply@velopilates.com` sending identity. | **SMTP:** studio mail provider admin console (Google Workspace SMTP relay, Mailgun, SES, Fastmail). **Gmail OAuth2:** Google Cloud project → OAuth client → handled inside the n8n credential form via browser sign-in. |

> [!TIP]
> If you switch the email node from **Send Email (SMTP)** to **Gmail** later, keep the credential's display name exactly `Velo Pilates Manager Email` so the workflow binding continues to resolve.

---

## 4. Environment Variables

Set these in **n8n → Settings → Variables** (cloud) or in the container/process env (self-hosted).

| Variable | Required | Default | Example | Purpose |
|---|---|---|---|---|
| `SLACK_STAFF_WEBHOOK_URL` | Yes | — | `https://hooks.slack.com/services/T01ABCD/B02EFGH/abc123...` | Slack Incoming Webhook for the staff pool channel. |
| `MANAGER_EMAIL` | Yes | — | `manager@velopilates.com` | Studio Manager priority inbox (prefer a shared alias). |
| `ERROR_NOTIFICATION_WEBHOOK` | Yes | — | `https://hooks.slack.com/services/.../...` or `https://discord.com/api/webhooks/.../...` | Ops `#n8n-errors` destination. Works against Slack or Discord. |
| `STUDIO_NAME` | No | `Velo Pilates` | `Velo Pilates Pacific Heights` | Cosmetic — appears in Slack headers and email. |
| `STUDIO_TIMEZONE` | No | `America/Los_Angeles` | `America/New_York` | IANA zone used by Luxon for date rendering. **Do not** use UTC offsets — they don't DST. |

> [!WARNING]
> Secrets (both webhook URLs) belong in n8n Variables or Credentials, **never** in git. Only `STUDIO_NAME` and `STUDIO_TIMEZONE` are safe as plain environment values.

---

## 5. Step-by-Step Setup

### 5.1 Import the workflow

1. Open n8n → **Workflows** → **Import from File**.
2. Select `Velo Pilates — Sub Request Alert.json` from this delivery.
3. Confirm the workflow name resolves to `Velo Pilates — Sub Request Alert` and the tag `velo-pilates` is applied.

### 5.2 Create the staff Slack webhook

1. Go to `https://api.slack.com/apps` → **Create New App** → *From scratch* (or reuse an existing studio app).
2. Sidebar → **Incoming Webhooks** → toggle on.
3. **Add New Webhook to Workspace** → select the staff pool channel (e.g. `#subs-needed`) → **Allow**.
4. Copy the generated URL.
5. In n8n, set the variable `SLACK_STAFF_WEBHOOK_URL` to the copied URL.

### 5.3 Set the manager email

1. Confirm the studio's preferred manager alias (`manager@velopilates.com` or similar).
2. In n8n, set `MANAGER_EMAIL` to that address.

### 5.4 Create the ops error webhook

Create a separate webhook — **do not reuse** the staff webhook.

- **Slack:** same steps as §5.2 but point it at `#n8n-errors` (private, invite on-call only).
- **Discord:** *Server Settings → Integrations → Webhooks → New Webhook* → select `#n8n-errors` → *Copy Webhook URL*.

In n8n, set `ERROR_NOTIFICATION_WEBHOOK` to the copied URL.

### 5.5 Wire the email credential

1. Open the `Email: Notify Studio Manager` node.
2. Under **Credential to connect with**, select **Velo Pilates Manager Email** (created in §3).
3. If using Gmail OAuth2, click the node's **Credential → Sign in with Google** flow and grant consent with the sending identity (`no-reply@velopilates.com`).
4. Confirm **Options → Priority** is set to `high`.

### 5.6 Activate the workflow

1. Click **Save**.
2. Toggle the workflow to **Active**.
3. Open **Workflow Settings** and confirm `Error Workflow` is set to `Velo — Sub Alert Errors` (if you have stood up the separate error workflow from the architecture §8; the inline `Error: Notify Ops Channel` branch works on its own for MVP).

### 5.7 Share the form URL with instructors

1. Open `Trigger: Sub Request Form` and copy the **Production URL** (path: `/form/velo-sub-request`).
2. Distribute the URL via the staff handbook / studio onboarding / Slack pinned message.

> [!TIP]
> Include the phrase "*Enter times in studio local time*" anywhere the URL is shared. The form label already says this, but a second reminder prevents timezone mistakes from remote instructors.

---

## 6. Testing Checklist

Run all four scenarios against a staging webhook before going live.

### Test 1 — Mat class, happy path (Sample 1)

**Submit:**
- Instructor: `Jenna Patel`
- Date/Time: `2026-04-15T10:00:00`
- Class Type: `Mat`
- Reason: `Called in sick, food poisoning`

**Verify:**
- [ ] Slack staff channel receives a message with header `🧘 [SUB REQUEST] Sub Needed at Velo Pilates`.
- [ ] Subject prefix is `[SUB REQUEST] ` (green header color).
- [ ] When field renders `Wednesday, Apr 15th at 10:00 AM`.
- [ ] Email arrives at `MANAGER_EMAIL` with subject `[SUB REQUEST] Jenna Patel — Wednesday, Apr 15th at 10:00 AM`.
- [ ] Email has no urgent red callout.

### Test 2 — Reformer class, URGENT path (Sample 2)

**Submit:**
- Instructor: `Marcus Tan`
- Date/Time: `2026-04-15T17:30:00`
- Class Type: `Reformer`
- Reason: `Light rail down, can't make it`

**Verify:**
- [ ] Slack header reads `🚨 [URGENT: REFORMER] Sub Needed at Velo Pilates`.
- [ ] Email subject starts with `[URGENT: REFORMER] `.
- [ ] Email body renders the red urgent callout: *Priority: Reformer coverage required. Only Reformer-certified instructors should claim this slot.*
- [ ] Email headers include `X-Priority: 1` / `Importance: high`.

### Test 3 — Same-day Reformer (Sample 3)

**Submit:**
- Instructor: `Priya Singh`
- Date/Time: `2026-04-14T07:00:00`
- Class Type: `Reformer`
- Reason: `Child sick, need emergency cover`

**Verify:**
- [ ] Same URGENT treatment as Test 2.
- [ ] `formatted_date` renders `Tuesday, Apr 14th at 7:00 AM` (ordinal = `th`, not `st`).
- [ ] `request_id` is deterministic — re-submitting the same payload yields the same hash.

### Test 4 — Failure-branch dry run

**Setup:** Temporarily set `SLACK_STAFF_WEBHOOK_URL` to an invalid URL (e.g. append `/broken`).
**Submit:** Any valid payload (reuse Sample 2).

**Verify:**
- [ ] Email still arrives at `MANAGER_EMAIL` (parallel Merge fan-out means email is independent of Slack).
- [ ] `#n8n-errors` receives the failure embed with `Slack error` populated and `Email error: ok`.
- [ ] Restore the correct URL after testing.

---

## 7. Logic Map

```mermaid
flowchart TD
    A[Trigger: Sub Request Form] --> B[Set: Format Date for Humans]
    B --> C{IF: Class Type = Reformer?}
    C -- TRUE --> D[Set: Urgent Reformer Context]
    C -- FALSE --> E[Set: Standard Mat Context]
    D --> F[Merge: Continue with Context]
    E --> F
    F --> G[Slack: Notify Staff Pool]
    F --> H[Email: Notify Studio Manager]
    G --> I{IF: Any Notification Failed?}
    H --> I
    I -- TRUE --> J[Error: Notify Ops Channel]
    I -- FALSE --> K[Done]

    classDef urgent fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D;
    classDef err fill:#FEE2E2,stroke:#EF4444,color:#991B1B;
    class D urgent;
    class I,J err;
```

---

## 8. Naming Conventions

The following prefix scheme is used for every node. Preserve it on all future edits — consistency between documentation and canvas is the entire point.

| Prefix | When to use | Example |
|---|---|---|
| `Trigger:` | Any entry point | `Trigger: Sub Request Form` |
| `Set:` | Field assembly, reshaping, derivations (also used for Code nodes that are conceptually a derivation) | `Set: Format Date for Humans` |
| `IF:` | Branch nodes — phrase as a yes/no question | `IF: Class Type = Reformer?` |
| `Merge:` | Re-combining branches | `Merge: Continue with Context` |
| `Slack:` | Any Slack-bound HTTP/node | `Slack: Notify Staff Pool` |
| `Email:` | Any email-bound node | `Email: Notify Studio Manager` |
| `HTTP:` | Generic outbound HTTP not aimed at Slack or Email | `HTTP: Post to Calendar API` |
| `Error:` | Anything on the error branch | `Error: Notify Ops Channel` |
| `Code:` | JS/Python code nodes that are *not* a simple derivation | `Code: Build Error Digest` |

**Additional rules:**

- Describe **intent**, not mechanism — `Set: Format Date for Humans` beats `Function1`.
- Keep node names under ~40 characters so canvas labels don't wrap.
- Color error-branch nodes red (`#EF4444`) and the Reformer TRUE branch orange (`#F59E0B`).
- Workflow-level names: main = `Velo Pilates — Sub Request Alert`; error workflow = `Velo — Sub Alert Errors`. Tag both `velo-pilates`.

---

## 9. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Form URL 404s or does not receive submissions | Workflow not active; wrong URL path; n8n behind a reverse proxy stripping `/form/*`. | Confirm workflow is **Active**. Use the **Production URL** from the `Trigger: Sub Request Form` node (path `velo-sub-request`). If reverse-proxied, verify the proxy forwards `/form/` and `/webhook/` unmodified. |
| Slack webhook returns `404 no_service` / `invalid_token` | Webhook URL was revoked, regenerated, or pasted with trailing whitespace. | Regenerate the Incoming Webhook in the Slack app admin, update `SLACK_STAFF_WEBHOOK_URL`, re-test. Confirm no leading/trailing spaces. |
| Email node fails with `Invalid login` / `535 auth` | SMTP credentials expired, app-password revoked, or Gmail OAuth2 consent lapsed. | Re-open **Velo Pilates Manager Email** credential → re-enter password or re-run the Google sign-in flow. For Google Workspace, confirm SMTP relay is allowlisted for the sending IP. |
| Date renders wrong weekday or hour | `STUDIO_TIMEZONE` unset, set to a UTC offset, or submitter assumed their local time. | Confirm `STUDIO_TIMEZONE` is a valid IANA zone (e.g. `America/Los_Angeles`). Re-check the form label says *"(studio time)"*. Review on DST boundaries (§11). |
| Error branch fires on every execution | `continueOnFail` is on and the IF condition is reading a stale `error` key. | Open `IF: Any Notification Failed?` and confirm both conditions reference `$('Slack: Notify Staff Pool').item.error` / `$('Email: Notify Studio Manager').item.error` using the **exists** operator. If the branches both succeeded and this still fires, inspect the execution log for a genuine transient error. |

> [!NOTE]
> Every failure — genuine or spurious — leaves a record in `#n8n-errors`. Use that channel as the first diagnostic signal, not n8n's execution log.

---

## 10. Acceptance Criteria Checklist

| # | Criterion | Pass / Fail | Evidence |
|---|---|---|---|
| 1 | When a Sub Request form is submitted, a Slack notification is posted to the staff pool channel containing instructor, class date/time, class type, and reason. | ☐ | Test 1 — Slack message received in `#subs-needed` with all four fields populated. |
| 2 | A high-priority email is delivered to `MANAGER_EMAIL` with the same substitution details and `X-Priority: 1` / `Importance: high` headers. | ☐ | Tests 1 & 2 — Email arrives with priority headers; raw source inspected in client. |
| 3 | Reformer class submissions are flagged with the `[URGENT: REFORMER]` prefix on both the Slack message and the email subject line. | ☐ | Test 2 — Slack header `🚨 [URGENT: REFORMER] …` and email subject `[URGENT: REFORMER] Marcus Tan — …`. |
| 4 | Dates are rendered in the human-friendly phrase form (`Monday, Oct 12th at 5:00 PM`) rather than raw ISO, and any Slack/Email failure triggers an alert to the dedicated ops channel. | ☐ | Tests 1–3 — `formatted_date` rendered correctly. Test 4 — `#n8n-errors` embed received with Slack error populated while email succeeded. |

---

## 11. Maintenance Notes

- **Rotate the Slack staff webhook quarterly.** Delete the existing Incoming Webhook in Slack app admin, generate a fresh one, update `SLACK_STAFF_WEBHOOK_URL`. Do the same for `ERROR_NOTIFICATION_WEBHOOK`. Anyone with a leaked URL can post to the channel indefinitely.
- **Monitor `#n8n-errors` for silent failures.** Any steady trickle of errors — especially repeated `Email error` entries — is a canary. Investigate before it becomes a user-visible outage.
- **Review date formatting on daylight-savings boundaries.** The second Sunday in March and the first Sunday in November (US) are the risk windows. Run Test 1 with a datetime crossing 2:00 AM on those days to confirm Luxon handles the spring-forward / fall-back correctly for the configured `STUDIO_TIMEZONE`.
- **Re-verify after n8n upgrades.** Specifically `formTrigger` (typeVersion 2), `httpRequest` (4.2), and `set` (3.4) — if any typeVersion changes, re-run the full testing checklist in §6.
- **Credential hygiene.** Re-authorize Gmail OAuth2 tokens before they expire (Google rotates every 6 months for unverified apps). SMTP passwords should be rotated on the studio mail provider's rotation cadence.

---

*End of setup guide. Questions: post in `#n8n-build`.*
