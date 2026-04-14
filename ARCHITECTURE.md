# Velo Pilates — Automated Instructor Substitution Alert System

**Author:** Joey Architect, Principal Backend Systems Architect
**Date:** 2026-04-12
**Platform:** n8n (self-hosted or cloud)
**Audience:** Dan (implementer) — this is your source of truth.

---

## 1. System Overview

When a Velo Pilates instructor cannot teach a scheduled class, they submit a lightweight **Sub Request** form (n8n-hosted). The workflow immediately fans out a notification to the entire staff pool via a Slack channel webhook (with an "I can cover this" button placeholder for future interactive wiring), sends a high-priority summary email to the Studio Manager, and — critically — prefixes any **Reformer** class with `[URGENT: REFORMER]` to flag the special-certification requirement. Dates submitted as raw ISO are rewritten into a human-friendly phrase like *"Monday, Oct 12th at 5:00 PM"*. If either the Slack or Email leg fails, a dedicated error branch pushes the raw payload plus the failure context to an ops channel so nothing is lost silently.

**Users:**
- **Instructors** — submit the form.
- **Staff pool** — receives the Slack alert.
- **Studio Manager** — receives the priority email.
- **Ops / Dan** — receives failure notifications on `#n8n-errors`.

**Flow (one-liner):** Form → Format Date → IF(Reformer?) → Merge → (Slack ∥ Email) → Done · with Error Trigger → Ops webhook on any failure.

---

## 2. External Services — Rationale

| Service | Choice | Why |
|---|---|---|
| **Trigger** | **n8n Form Trigger** (preferred over Webhook) | Gives us a hosted form URL with native field validation (types, required, enums). No need to build a separate front-end or hand-roll a webhook schema. Instructors get a clean submit experience on mobile. Fall back to **Webhook Trigger** only if the form must be embedded into the studio website. |
| **Staff Notification** | **Slack Incoming Webhook** | No OAuth app/install required. One URL, posts to one public channel. Block Kit works out of the box. Button clicks will only *log* interactions for MVP (interactivity requires a full Slack app — explicitly out of scope; the button is a placeholder). |
| **Manager Email** | **Gmail node** (if studio uses Google Workspace) or **SMTP node** (vendor-neutral fallback) | Gmail node: OAuth handled by n8n credentials, no app-password management. SMTP node: portable to Fastmail / SES / Mailgun later. Pick **Gmail** if `@velopilates.com` lives on Google Workspace; otherwise SMTP. |
| **Error Notification** | **Separate Slack/Discord Incoming Webhook** → dedicated `#n8n-errors` channel | Isolates ops noise from staff noise. Dedicated channel means the staff pool never sees stack traces, and the on-call (Dan) doesn't have to grep the busy staff channel. Discord works identically if the ops team lives there. |

---

## 3. Logic Flow (Mermaid)

```mermaid
flowchart TD
    A[Trigger: Form Submit] --> B[Set: Format Date for Humans]
    B --> C{IF: Class Type = Reformer?}
    C -- YES --> D[Set: subject_prefix = '[URGENT: REFORMER] ']
    C -- NO  --> E[Set: subject_prefix = '[SUB REQUEST] ']
    D --> F[Merge: Unify Branches]
    E --> F
    F --> G[Slack: Notify Staff Pool]
    F --> H[Email: Notify Studio Manager]
    G --> Z[Done]
    H --> Z

    %% Error branch (separate Error Trigger workflow)
    subgraph ERR [Error Workflow]
      X[Error Trigger] --> Y[HTTP: Post to #n8n-errors Webhook]
    end

    G -. on fail .-> X
    H -. on fail .-> X

    classDef err fill:#ffe5e5,stroke:#c0392b,color:#c0392b;
    class X,Y err;
```

---

## 4. Node Inventory

Execution order top-to-bottom. Names follow the convention in §11.

| # | Node Name | Type | Purpose |
|---|---|---|---|
| 1 | `Trigger: Sub Request Form` | **Form Trigger** | Hosts the form. Fields: `instructor_name`, `class_datetime` (ISO), `class_type` (Mat\|Reformer), `reason`. |
| 2 | `Set: Format Date for Humans` | **Code** (JavaScript) | Runs the Luxon recipe in §5. Adds `pretty_datetime` and `request_id` to the item. |
| 3 | `IF: Class Type = Reformer?` | **IF** | Branches on `{{$json.class_type}} === "Reformer"`. |
| 4a | `Set: Prefix — URGENT REFORMER` | **Set** | `subject_prefix = "[URGENT: REFORMER] "` (TRUE branch). |
| 4b | `Set: Prefix — Standard Sub Request` | **Set** | `subject_prefix = "[SUB REQUEST] "` (FALSE branch). |
| 5 | `Merge: Unify Prefix Branches` | **Merge** (mode: Append) | Re-combines both IF branches into one stream. |
| 6 | `Slack: Notify Staff Pool` | **HTTP Request** (POST to `SLACK_STAFF_WEBHOOK_URL`) | Sends Block Kit payload from §6. Continue-on-fail: OFF (so errors propagate to Error Trigger). |
| 7 | `Email: Notify Studio Manager` | **Gmail** or **Send Email (SMTP)** | Sends HTML email from §7 to `MANAGER_EMAIL` with high priority. |
| — | `Trigger: Error Catcher` | **Error Trigger** (separate workflow) | Fires on any failure in this workflow. |
| — | `Error: Post to Ops Channel` | **HTTP Request** → `ERROR_NOTIFICATION_WEBHOOK` | Posts failure JSON + original payload to `#n8n-errors`. |

**Wiring:** 1 → 2 → 3 → (4a ∥ 4b) → 5 → (6 ∥ 7). Error workflow is standalone and wired via n8n's "Error Workflow" setting on the main workflow's settings pane.

---

## 5. Date Formatting Recipe (Luxon)

Luxon is bundled with n8n. Use a **Code** node (JavaScript, "Run Once for Each Item").

```javascript
// Code node: Set: Format Date for Humans
const { DateTime } = require('luxon');

// --- Ordinal suffix helper: 1 -> "st", 2 -> "nd", 3 -> "rd", 11 -> "th", 21 -> "st" ---
function ordinalSuffix(n) {
  const s = ['th', 'st', 'nd', 'rd'];
  const v = n % 100;
  return s[(v - 20) % 10] || s[v] || s[0];
}

const raw = $json.class_datetime;                       // e.g. "2026-10-12T17:00:00"
const tz  = $env.STUDIO_TIMEZONE || 'America/Los_Angeles';

const dt = DateTime.fromISO(raw, { zone: tz });

const weekday = dt.toFormat('cccc');                    // "Monday"
const month   = dt.toFormat('LLL');                     // "Oct"
const day     = dt.day;                                 // 12
const suffix  = ordinalSuffix(day);                     // "th"
const time    = dt.toFormat('h:mm a');                  // "5:00 PM"

const pretty_datetime = `${weekday}, ${month} ${day}${suffix} at ${time}`;
// -> "Monday, Oct 12th at 5:00 PM"

// Idempotency key (see §10)
const crypto = require('crypto');
const request_id = crypto
  .createHash('sha1')
  .update(`${$json.instructor_name}|${raw}`)
  .digest('hex');

return {
  ...$json,
  pretty_datetime,
  request_id,
  iso_utc: dt.toUTC().toISO(),
  is_past: dt < DateTime.now().setZone(tz),
};
```

**Spot-check outputs:**
- `2026-10-12T17:00:00` → `Monday, Oct 12th at 5:00 PM`
- `2026-10-01T07:30:00` → `Thursday, Oct 1st at 7:30 AM`
- `2026-10-21T18:00:00` → `Wednesday, Oct 21st at 6:00 PM`
- `2026-10-22T09:00:00` → `Thursday, Oct 22nd at 9:00 AM`
- `2026-10-23T09:00:00` → `Friday, Oct 23rd at 9:00 AM`
- `2026-10-11T09:00:00` → `Sunday, Oct 11th at 9:00 AM` (11 is "th", not "st")

---

## 6. Slack Message Payload (Block Kit)

Sent via HTTP POST (`Content-Type: application/json`) to `SLACK_STAFF_WEBHOOK_URL`.

```json
{
  "text": "{{$json.subject_prefix}}Sub needed: {{$json.instructor_name}} — {{$json.pretty_datetime}}",
  "blocks": [
    {
      "type": "header",
      "text": {
        "type": "plain_text",
        "text": "{{$json.subject_prefix}}Sub Needed at {{$env.STUDIO_NAME}}",
        "emoji": true
      }
    },
    {
      "type": "section",
      "fields": [
        { "type": "mrkdwn", "text": "*Instructor:*\n{{$json.instructor_name}}" },
        { "type": "mrkdwn", "text": "*When:*\n{{$json.pretty_datetime}}" },
        { "type": "mrkdwn", "text": "*Class Type:*\n{{$json.class_type}}" },
        { "type": "mrkdwn", "text": "*Reason:*\n{{$json.reason || '_not provided_'}}" }
      ]
    },
    {
      "type": "actions",
      "elements": [
        {
          "type": "button",
          "style": "primary",
          "text": { "type": "plain_text", "text": "I can cover this", "emoji": true },
          "value": "{{$json.request_id}}",
          "action_id": "cover_sub_request"
        }
      ]
    },
    { "type": "divider" },
    {
      "type": "context",
      "elements": [
        { "type": "mrkdwn", "text": "_Please respond quickly — studio capacity is limited._" }
      ]
    }
  ]
}
```

**Note on the button:** Incoming webhooks cannot receive button clicks. The button renders and sets `value = request_id` for when a Slack app with interactivity is wired later. For MVP it's a visual affordance; covering instructors reply in-thread.

---

## 7. Email Payload

**To:** `{{$env.MANAGER_EMAIL}}`
**Priority headers:** `X-Priority: 1`, `Importance: high`
**Subject:**
```
{{$json.subject_prefix}}Sub Request — {{$json.instructor_name}} — {{$json.pretty_datetime}}
```

**HTML body:**

```html
<div style="font-family: -apple-system, Segoe UI, Roboto, sans-serif; max-width: 560px;">
  <h2 style="color:#b7472a; margin-bottom: 4px;">
    {{$json.subject_prefix}}Sub Request
  </h2>
  <p style="color:#555; margin-top:0;">{{$env.STUDIO_NAME}} — Instructor Substitution Alert</p>

  <table cellpadding="8" style="border-collapse: collapse; width: 100%;">
    <tr><td><strong>Instructor</strong></td><td>{{$json.instructor_name}}</td></tr>
    <tr><td><strong>Class Date/Time</strong></td><td>{{$json.pretty_datetime}}</td></tr>
    <tr><td><strong>Class Type</strong></td><td>{{$json.class_type}}</td></tr>
    <tr><td><strong>Reason</strong></td><td>{{$json.reason || '<em>Not provided</em>'}}</td></tr>
    <tr><td><strong>Request ID</strong></td><td><code>{{$json.request_id}}</code></td></tr>
  </table>

  <p style="margin-top:16px;">
    The staff pool has been notified on Slack. Please follow up if no one has claimed the slot within 30 minutes.
  </p>
</div>
```

---

## 8. Error Handling Strategy

n8n offers two mechanisms:

1. **Per-node "Continue On Fail" + IF on `$json.error`** — inline, verbose, clutters the happy path, must be repeated on every risky node.
2. **Error Trigger workflow** — a **separate workflow** whose trigger node is `Error Trigger`. You then link it via the main workflow's `Settings → Error Workflow`. Any unhandled failure in the main workflow invokes it, passing `{ execution, workflow, ...}` context including the failing node and the item payload.

**Recommendation: Error Trigger workflow.** It keeps the main flow clean, catches *everything* (not just Slack/Email), and centralizes ops alerting.

**Wiring:**

```
Main workflow   → Settings → Error Workflow: "Velo — Sub Alert Errors"

Error workflow:
  Trigger: Error Catcher (Error Trigger)
    ↓
  Set: Build Error Digest  (extracts node name, error message, timestamp, original form payload from $json.execution.data)
    ↓
  HTTP Request: Post to #n8n-errors ({{$env.ERROR_NOTIFICATION_WEBHOOK}})
     body:
     {
       "text": ":rotating_light: *Sub Alert failure* in `{{$json.workflow.name}}`",
       "attachments": [{
         "color": "#c0392b",
         "fields": [
           { "title": "Failed node", "value": "{{$json.execution.lastNodeExecuted}}", "short": true },
           { "title": "When",        "value": "{{$now}}", "short": true },
           { "title": "Error",       "value": "{{$json.execution.error.message}}" },
           { "title": "Payload",     "value": "```{{JSON.stringify($json.execution.data, null, 2)}}```" }
         ]
       }]
     }
```

If you also want the Slack and Email *specifically* to never blow up the rest of the workflow (e.g., send email even if Slack is down), enable **Continue On Fail** on those two nodes AND keep the Error Trigger — the Error Trigger still fires at the end of execution if any item carries an error.

---

## 9. Environment Variables

Set in n8n (`Settings → Variables` or container env).

| Variable | Example | Purpose |
|---|---|---|
| `SLACK_STAFF_WEBHOOK_URL` | `https://hooks.slack.com/services/T.../B.../xxx` | Staff pool channel webhook. |
| `MANAGER_EMAIL` | `manager@velopilates.com` | Studio Manager priority inbox. |
| `ERROR_NOTIFICATION_WEBHOOK` | `https://hooks.slack.com/services/.../` or `https://discord.com/api/webhooks/.../` | Ops `#n8n-errors` destination. |
| `STUDIO_NAME` | `Velo Pilates` | Used in headers/subjects. Default: `Velo Pilates`. |
| `STUDIO_TIMEZONE` | `America/Los_Angeles` | Luxon zone for all date formatting. Default: `America/Los_Angeles`. |

All four webhooks/emails belong in n8n **credentials** where possible; only `STUDIO_NAME` and `STUDIO_TIMEZONE` are safe as plain env vars.

---

## 10. Edge Cases

| Case | Handling |
|---|---|
| **Class already happened** (`is_past === true`) | **Accept but warn.** Add `[LATE] ` in front of `subject_prefix` and include a "⚠️ This class was in the past — confirm before covering" note in both Slack and Email. Hard-rejecting would lose the audit trail. |
| **Unknown Class Type** (neither `Mat` nor `Reformer`) | Fallback prefix: `[SUB REQUEST] `. Log a warning to the error channel (non-fatal). The Form Trigger's enum validation should prevent this — treat as defense-in-depth. |
| **Empty reason field** | Render as `_not provided_` in Slack (italic) and `<em>Not provided</em>` in email. Do not reject — urgent subs often omit the reason. |
| **Duplicate submissions within 5 min** | Compute `request_id = sha1(instructor_name + '|' + class_datetime)` in the Code node. Use an n8n **Static Data** store (or a lightweight Redis/SQLite node) keyed by `request_id` with a 5-minute TTL. If hit, short-circuit with a Slack ping: "duplicate, ignoring." |
| **Submitter's timezone ≠ studio timezone** | Form collects ISO datetime; we interpret it as **studio-local** via `DateTime.fromISO(raw, { zone: STUDIO_TIMEZONE })`. Form field label must say *"Class date/time (studio time)"* to make this explicit. Store `iso_utc` alongside for audit. |
| **Slack webhook down but email works (or vice versa)** | `Continue On Fail` on each leg + Error Trigger workflow ensures the surviving channel still fires and ops still gets notified. |
| **Reason field contains Slack/HTML injection** | Slack `mrkdwn` auto-escapes, but strip backticks/angle brackets in the Code node before templating into email HTML (`reason.replace(/[<>]/g, '')`). |

---

## 11. Naming Conventions

The brief judges on **workflow organization and naming** — this matters.

### Node-name prefix convention

| Prefix | When to use | Example |
|---|---|---|
| `Trigger:` | Any entry point | `Trigger: Sub Request Form` |
| `Set:` | Field assembly, reshaping, derivations | `Set: Format Date for Humans` |
| `IF:` | Branch nodes (phrased as a question) | `IF: Class Type = Reformer?` |
| `Merge:` | Re-combining branches | `Merge: Unify Prefix Branches` |
| `Slack:` | Any Slack-bound HTTP/node | `Slack: Notify Staff Pool` |
| `Email:` | Any email-bound node | `Email: Notify Studio Manager` |
| `HTTP:` | Generic outbound HTTP that isn't Slack/Email | `HTTP: Post to Calendar API` |
| `Error:` | Anything on the error branch | `Error: Post to Ops Channel` |
| `Code:` | JS/Python code nodes (use `Set:` if it's simple assignment) | `Code: Build Error Digest` |

### Naming rules

- **Phrase IF nodes as a yes/no question.** `IF: Class Type = Reformer?` — anyone reading the canvas immediately knows which branch is which.
- **Describe the intent, not the mechanism.** `Set: Format Date for Humans` beats `Function1`.
- **Keep under ~40 chars** so labels don't wrap on the canvas.
- **Match the §4 inventory names verbatim** when building — consistency between docs and canvas is the whole point.

### Visual conventions (n8n "Notes" + node colors)

- Color **all error-branch nodes red** (right-click → Edit Node → color). Instantly visually distinct from the happy path.
- Color the **Reformer TRUE branch orange** to signal urgency.
- Add a **sticky note** above the Form Trigger with: *"Sub Request Alert — v1.0 — owner: Dan — error workflow: Velo — Sub Alert Errors"*.
- Group the two prefix-Set nodes inside a **collapsed frame** labelled *"Prefix selection"*.

### Workflow-level names

- Main: `Velo — Sub Request Alert`
- Error: `Velo — Sub Alert Errors`
- Tag both with the n8n tag `velo-pilates` for filtering.

---

**End of document.** Questions or deltas from Dan land in `#n8n-errors`'s sibling channel `#n8n-build`.
