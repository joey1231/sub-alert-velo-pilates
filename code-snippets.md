# Code Snippets — Velo Pilates Sub Request Alert

Annotated extracts of every non-trivial expression and Code-node body in `Velo Pilates — Sub Request Alert.json`.

---

## 1. `Set: Format Date for Humans` (Code node — JavaScript)

**Runs:** Once for each item.
**Purpose:** Convert the raw ISO datetime from the Form Trigger into a human phrase like `"Monday, Oct 12th at 5:00 PM"`, compute a stable `request_id` (SHA1) for idempotency + Slack button `value`, and flag `is_past` so downstream logic can add `[LATE]` warnings later.

```javascript
// Code node: Set: Format Date for Humans
const { DateTime } = require('luxon');
const crypto = require('crypto');

// --- Ordinal suffix helper ---
// 1  -> "st"   2  -> "nd"   3  -> "rd"   4..10 -> "th"
// 11 -> "th"   12 -> "th"   13 -> "th"   (the teen exception)
// 21 -> "st"   22 -> "nd"   23 -> "rd"   31 -> "st"   etc.
function ordinalSuffix(n) {
  const s = ['th', 'st', 'nd', 'rd'];
  const v = n % 100;
  return s[(v - 20) % 10] || s[v] || s[0];
}

// The Form Trigger exposes fields by their human label.
// Accept both label and snake_case so this node works under the webhook fallback too.
const instructor_name = $json['Instructor Name'] || $json.instructor_name;
const raw             = $json['Date/Time of Class (studio time)']
                     || $json['Date/Time of Class']
                     || $json.class_datetime;
const class_type      = $json['Class Type'] || $json.class_type;
const reasonRawIn     = $json['Reason for Absence'] || $json.reason || '';

// Defense-in-depth: strip angle brackets before this value ever lands in email HTML.
// Slack mrkdwn escapes on its own side; this is purely for the email leg.
const reason = String(reasonRawIn).replace(/[<>]/g, '');

const tz = $env.STUDIO_TIMEZONE || 'America/Los_Angeles';
const dt = DateTime.fromISO(raw, { zone: tz });

const weekday = dt.toFormat('cccc');      // "Monday"
const month   = dt.toFormat('LLL');       // "Oct"
const day     = dt.day;                   // 12
const suffix  = ordinalSuffix(day);       // "th"
const time    = dt.toFormat('h:mm a');    // "5:00 PM"

const formatted_date = `${weekday}, ${month} ${day}${suffix} at ${time}`;
// -> "Monday, Oct 12th at 5:00 PM"

// Idempotency key + Slack button value.
const request_id = crypto
  .createHash('sha1')
  .update(`${instructor_name}|${raw}`)
  .digest('hex');

const is_past = dt < DateTime.now().setZone(tz);

return {
  instructor_name,
  class_datetime: raw,
  class_type,
  reason,
  formatted_date,
  pretty_datetime: formatted_date, // alias retained for any downstream template that used the architecture's name
  request_id,
  iso_utc: dt.toUTC().toISO(),
  is_past,
};
```

**Spot-check outputs** (from Joey's §5):

| Input ISO | Output |
|---|---|
| `2026-10-12T17:00:00` | `Monday, Oct 12th at 5:00 PM` |
| `2026-10-01T07:30:00` | `Thursday, Oct 1st at 7:30 AM` |
| `2026-10-21T18:00:00` | `Wednesday, Oct 21st at 6:00 PM` |
| `2026-10-22T09:00:00` | `Thursday, Oct 22nd at 9:00 AM` |
| `2026-10-11T09:00:00` | `Sunday, Oct 11th at 9:00 AM` (teen exception — 11th, **not** 11st) |

---

## 2. `IF: Class Type = Reformer?` (IF node)

Inline expression on the left-value of the single condition:

```js
={{ $json.class_type === "Reformer" }}
```

- TRUE branch  → `Set: Urgent Reformer Context`
- FALSE branch → `Set: Standard Mat Context`

Note: we evaluate with strict `===` so accidental `reformer` or `REFORMER` submissions miss the urgent prefix — the Form Trigger's dropdown enum guarantees the canonical casing, and if someone bypasses it via the Webhook fallback, the FALSE path still catches them with the safe `[SUB REQUEST] ` default (per Joey §10 "Unknown Class Type").

---

## 3. `Set: Urgent Reformer Context` (Set node — TRUE branch)

| Field | Value |
|---|---|
| `subject_prefix` | `[URGENT: REFORMER] ` |
| `slack_header_emoji` | `🚨` |
| `slack_header_color` | `#DC2626` |
| `is_urgent` | `true` |

## 4. `Set: Standard Mat Context` (Set node — FALSE branch)

| Field | Value |
|---|---|
| `subject_prefix` | `[SUB REQUEST] ` |
| `slack_header_emoji` | `🧘` |
| `slack_header_color` | `#059669` |
| `is_urgent` | `false` |

Both Set nodes have `includeOtherFields: true` so they pass through all upstream keys (`instructor_name`, `formatted_date`, `request_id`, …) untouched.

---

## 5. `Slack: Notify Staff Pool` — Block Kit body (inline in HTTP Request)

POSTed to `{{ $env.SLACK_STAFF_WEBHOOK_URL }}` as `application/json`. The entire body is a single n8n expression (note the leading `=`):

```json
{
  "text": "{{ $json.subject_prefix }}Sub needed: {{ $json.instructor_name }} — {{ $json.formatted_date }}",
  "blocks": [
    {
      "type": "header",
      "text": {
        "type": "plain_text",
        "text": "{{ $json.slack_header_emoji }} {{ $json.subject_prefix }}Sub Needed at {{ $env.STUDIO_NAME || 'Velo Pilates' }}",
        "emoji": true
      }
    },
    {
      "type": "section",
      "fields": [
        { "type": "mrkdwn", "text": "*Instructor:*\n{{ $json.instructor_name }}" },
        { "type": "mrkdwn", "text": "*When:*\n{{ $json.formatted_date }}" },
        { "type": "mrkdwn", "text": "*Class Type:*\n{{ $json.class_type }}" },
        { "type": "mrkdwn", "text": "*Reason:*\n{{ $json.reason || '_not provided_' }}" }
      ]
    },
    {
      "type": "actions",
      "elements": [
        {
          "type": "button",
          "style": "primary",
          "text": { "type": "plain_text", "text": "✋ I can cover this", "emoji": true },
          "value": "{{ $json.request_id }}",
          "action_id": "cover_sub_request"
        }
      ]
    },
    { "type": "divider" },
    {
      "type": "context",
      "elements": [
        { "type": "mrkdwn", "text": "_Please respond quickly — studio capacity is limited._ · Request ID: `{{ $json.request_id }}`" }
      ]
    }
  ]
}
```

**Reminder (from Joey §6):** Incoming Webhooks cannot *receive* button clicks. The button is a visual affordance — `value = request_id` is pre-wired for when an interactive Slack app is added later.

---

## 6. `Email: Notify Studio Manager` — HTML body + subject

**Subject expression:**

```
={{ $json.subject_prefix }}{{ $json.instructor_name }} — {{ $json.formatted_date }}
```

**HTML body expression** (a single n8n expression; inline ternary for the urgent callout):

```html
<div style="font-family: -apple-system, Segoe UI, Roboto, sans-serif; max-width: 560px;">
  <h2 style="color:{{ $json.slack_header_color }}; margin-bottom: 4px;">
    {{ $json.slack_header_emoji }} {{ $json.subject_prefix }}Sub Request
  </h2>
  <p style="color:#555; margin-top:0;">{{ $env.STUDIO_NAME || 'Velo Pilates' }} — Instructor Substitution Alert</p>

  {{ $json.is_urgent
       ? '<div style="background:#FEE2E2;border-left:4px solid #DC2626;padding:12px;margin:12px 0;"><strong style="color:#B91C1C;">Priority: Reformer coverage required.</strong><br/>Only Reformer-certified instructors should claim this slot.</div>'
       : '' }}

  <table cellpadding="8" style="border-collapse: collapse; width: 100%;">
    <tr><td><strong>Instructor</strong></td><td>{{ $json.instructor_name }}</td></tr>
    <tr><td><strong>Class Date/Time</strong></td><td>{{ $json.formatted_date }}</td></tr>
    <tr><td><strong>Class Type</strong></td><td>{{ $json.class_type }}</td></tr>
    <tr><td><strong>Reason</strong></td><td>{{ $json.reason || '<em>Not provided</em>' }}</td></tr>
    <tr><td><strong>Request ID</strong></td><td><code>{{ $json.request_id }}</code></td></tr>
  </table>

  <p style="margin-top:16px;">
    The staff pool has been notified on Slack. Please follow up if no one has claimed the slot within 30 minutes.
  </p>
</div>
```

`options.priority: high` sets the SMTP `X-Priority: 1` / `Importance: high` headers per Joey §7.

---

## 7. `IF: Any Notification Failed?` — error-gate condition

Two conditions joined with `OR`:

```js
// Condition 1
={{ $('Slack: Notify Staff Pool').item.json.error || $('Slack: Notify Staff Pool').item.error }}
// Condition 2
={{ $('Email: Notify Studio Manager').item.json.error || $('Email: Notify Studio Manager').item.error }}
```

Both Slack and Email nodes have `continueOnFail: true`, so when one fails its output item carries an `error` property. This IF routes to the error branch if **either** is populated.

---

## 8. `Error: Notify Ops Channel` — Slack/Discord-compatible embed

POSTed to `{{ $env.ERROR_NOTIFICATION_WEBHOOK }}`. Works against either Slack Incoming Webhooks (reads `text`) or Discord webhooks (reads `embeds`) — whichever is pointed at `#n8n-errors`.

```json
{
  "username": "n8n Ops",
  "text": ":rotating_light: *Sub Alert notification failure* — request `{{ $json.request_id }}`",
  "embeds": [
    {
      "title": "Velo Pilates — Sub Alert: partial failure",
      "color": 12793898,
      "fields": [
        { "name": "Instructor", "value": "{{ $json.instructor_name }}", "inline": true },
        { "name": "When",       "value": "{{ $json.formatted_date }}", "inline": true },
        { "name": "Class Type", "value": "{{ $json.class_type }}", "inline": true },
        { "name": "Slack error", "value": "{{ ($('Slack: Notify Staff Pool').item.error && $('Slack: Notify Staff Pool').item.error.message) || 'ok' }}" },
        { "name": "Email error", "value": "{{ ($('Email: Notify Studio Manager').item.error && $('Email: Notify Studio Manager').item.error.message) || 'ok' }}" },
        { "name": "Request ID", "value": "`{{ $json.request_id }}`" }
      ],
      "footer": { "text": "workflow: Velo Pilates — Sub Request Alert" }
    }
  ]
}
```

This is the **inline** error branch. Joey §8 also recommends a **separate Error Trigger workflow** named `Velo — Sub Alert Errors` wired via the main workflow's `Settings → Error Workflow` — that catches *any* uncaught failure (not just Slack/Email). Both layers are compatible: inline catches per-leg failures, the Error Trigger catches the rest.
