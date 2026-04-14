# Sample Payloads — Velo Pilates Sub Request Alert

Three form submissions that exercise each branch of the workflow. Every payload shows:

1. **Form submission** (what the instructor types / what the Form Trigger emits).
2. **After `Set: Format Date for Humans`** (item shape going into the IF).
3. **Which branch fires** and the resulting `subject_prefix` / context.
4. **Slack body** sent to `SLACK_STAFF_WEBHOOK_URL`.
5. **Email subject + key body fragments** sent to `MANAGER_EMAIL`.

Assumed env: `STUDIO_NAME=Velo Pilates`, `STUDIO_TIMEZONE=America/Los_Angeles`. Today's date: **2026-04-12**.

---

## Sample 1 — Mat class, normal path

**Instructor:** Jenna Patel · **Class:** Wed 2026-04-15 10:00 AM Mat · **Reason:** food poisoning.

### 1a. Form submission (Form Trigger output)

```json
{
  "Instructor Name": "Jenna Patel",
  "Date/Time of Class (studio time)": "2026-04-15T10:00:00",
  "Class Type": "Mat",
  "Reason for Absence": "Called in sick, food poisoning"
}
```

### 1b. After `Set: Format Date for Humans`

```json
{
  "instructor_name": "Jenna Patel",
  "class_datetime":  "2026-04-15T10:00:00",
  "class_type":      "Mat",
  "reason":          "Called in sick, food poisoning",
  "formatted_date":  "Wednesday, Apr 15th at 10:00 AM",
  "pretty_datetime": "Wednesday, Apr 15th at 10:00 AM",
  "request_id":      "8b1a...e2f9",
  "iso_utc":         "2026-04-15T17:00:00.000Z",
  "is_past":         false
}
```

### 1c. Branch taken

`class_type === "Reformer"` → **false** → `Set: Standard Mat Context`.
Result: `subject_prefix = "[SUB REQUEST] "`, emoji `🧘`, color `#059669`, `is_urgent: false`.

### 1d. Slack payload (to staff pool)

```json
{
  "text": "[SUB REQUEST] Sub needed: Jenna Patel — Wednesday, Apr 15th at 10:00 AM",
  "blocks": [
    { "type": "header", "text": { "type": "plain_text", "text": "🧘 [SUB REQUEST] Sub Needed at Velo Pilates", "emoji": true } },
    { "type": "section", "fields": [
      { "type": "mrkdwn", "text": "*Instructor:*\nJenna Patel" },
      { "type": "mrkdwn", "text": "*When:*\nWednesday, Apr 15th at 10:00 AM" },
      { "type": "mrkdwn", "text": "*Class Type:*\nMat" },
      { "type": "mrkdwn", "text": "*Reason:*\nCalled in sick, food poisoning" }
    ]},
    { "type": "actions", "elements": [{
      "type": "button", "style": "primary",
      "text": { "type": "plain_text", "text": "✋ I can cover this", "emoji": true },
      "value": "8b1a...e2f9", "action_id": "cover_sub_request"
    }]},
    { "type": "divider" },
    { "type": "context", "elements": [
      { "type": "mrkdwn", "text": "_Please respond quickly — studio capacity is limited._ · Request ID: `8b1a...e2f9`" }
    ]}
  ]
}
```

### 1e. Email (to `MANAGER_EMAIL`)

- **Subject:** `[SUB REQUEST] Jenna Patel — Wednesday, Apr 15th at 10:00 AM`
- **Header:** `🧘 [SUB REQUEST] Sub Request` (green `#059669`)
- **Urgent callout:** *omitted* (is_urgent is false).
- **Table rows:** Instructor = Jenna Patel · Class Date/Time = Wednesday, Apr 15th at 10:00 AM · Class Type = Mat · Reason = Called in sick, food poisoning · Request ID = `8b1a...e2f9`.

---

## Sample 2 — Reformer class, URGENT path

**Instructor:** Marcus Tan · **Class:** Wed 2026-04-15 5:30 PM Reformer · **Reason:** commute failure.

### 2a. Form submission

```json
{
  "Instructor Name": "Marcus Tan",
  "Date/Time of Class (studio time)": "2026-04-15T17:30:00",
  "Class Type": "Reformer",
  "Reason for Absence": "Light rail down, can't make it"
}
```

### 2b. After `Set: Format Date for Humans`

```json
{
  "instructor_name": "Marcus Tan",
  "class_datetime":  "2026-04-15T17:30:00",
  "class_type":      "Reformer",
  "reason":          "Light rail down, can't make it",
  "formatted_date":  "Wednesday, Apr 15th at 5:30 PM",
  "pretty_datetime": "Wednesday, Apr 15th at 5:30 PM",
  "request_id":      "c7de...9041",
  "iso_utc":         "2026-04-16T00:30:00.000Z",
  "is_past":         false
}
```

### 2c. Branch taken

`class_type === "Reformer"` → **true** → `Set: Urgent Reformer Context`.
Result: `subject_prefix = "[URGENT: REFORMER] "`, emoji `🚨`, color `#DC2626`, `is_urgent: true`.

### 2d. Slack payload

```json
{
  "text": "[URGENT: REFORMER] Sub needed: Marcus Tan — Wednesday, Apr 15th at 5:30 PM",
  "blocks": [
    { "type": "header", "text": { "type": "plain_text", "text": "🚨 [URGENT: REFORMER] Sub Needed at Velo Pilates", "emoji": true } },
    { "type": "section", "fields": [
      { "type": "mrkdwn", "text": "*Instructor:*\nMarcus Tan" },
      { "type": "mrkdwn", "text": "*When:*\nWednesday, Apr 15th at 5:30 PM" },
      { "type": "mrkdwn", "text": "*Class Type:*\nReformer" },
      { "type": "mrkdwn", "text": "*Reason:*\nLight rail down, can't make it" }
    ]},
    { "type": "actions", "elements": [{
      "type": "button", "style": "primary",
      "text": { "type": "plain_text", "text": "✋ I can cover this", "emoji": true },
      "value": "c7de...9041", "action_id": "cover_sub_request"
    }]},
    { "type": "divider" },
    { "type": "context", "elements": [
      { "type": "mrkdwn", "text": "_Please respond quickly — studio capacity is limited._ · Request ID: `c7de...9041`" }
    ]}
  ]
}
```

### 2e. Email

- **Subject:** `[URGENT: REFORMER] Marcus Tan — Wednesday, Apr 15th at 5:30 PM`
- **Header:** `🚨 [URGENT: REFORMER] Sub Request` in red `#DC2626`.
- **Urgent callout (rendered because `is_urgent: true`):**

  > **Priority: Reformer coverage required.**
  > Only Reformer-certified instructors should claim this slot.

- **Priority headers:** `X-Priority: 1`, `Importance: high`.

---

## Sample 3 — Late / same-day edge case

**Instructor:** Priya Singh · **Class:** Tue 2026-04-14 7:00 AM Reformer · **Reason:** child sick. Submitted 2026-04-12 (two days prior — not past, but very same-day-adjacent).

### 3a. Form submission

```json
{
  "Instructor Name": "Priya Singh",
  "Date/Time of Class (studio time)": "2026-04-14T07:00:00",
  "Class Type": "Reformer",
  "Reason for Absence": "Child sick, need emergency cover"
}
```

### 3b. After `Set: Format Date for Humans`

```json
{
  "instructor_name": "Priya Singh",
  "class_datetime":  "2026-04-14T07:00:00",
  "class_type":      "Reformer",
  "reason":          "Child sick, need emergency cover",
  "formatted_date":  "Tuesday, Apr 14th at 7:00 AM",
  "pretty_datetime": "Tuesday, Apr 14th at 7:00 AM",
  "request_id":      "f2a7...11b3",
  "iso_utc":         "2026-04-14T14:00:00.000Z",
  "is_past":         false
}
```

(If the submission landed *after* 7:00 AM on the 14th, `is_past` would be `true` — per Joey §10 "Class already happened", a future enhancement prepends `[LATE] ` and adds a ⚠️ note. v1 accepts either way and does not hard-reject.)

### 3c. Branch taken

Reformer → TRUE branch → `[URGENT: REFORMER]` prefix, red `#DC2626`, `is_urgent: true`. **Same branch as Sample 2.** This is the intentional behavior — a same-day Reformer absence is the most critical case in the system.

### 3d. Slack payload

```json
{
  "text": "[URGENT: REFORMER] Sub needed: Priya Singh — Tuesday, Apr 14th at 7:00 AM",
  "blocks": [
    { "type": "header", "text": { "type": "plain_text", "text": "🚨 [URGENT: REFORMER] Sub Needed at Velo Pilates", "emoji": true } },
    { "type": "section", "fields": [
      { "type": "mrkdwn", "text": "*Instructor:*\nPriya Singh" },
      { "type": "mrkdwn", "text": "*When:*\nTuesday, Apr 14th at 7:00 AM" },
      { "type": "mrkdwn", "text": "*Class Type:*\nReformer" },
      { "type": "mrkdwn", "text": "*Reason:*\nChild sick, need emergency cover" }
    ]},
    { "type": "actions", "elements": [{
      "type": "button", "style": "primary",
      "text": { "type": "plain_text", "text": "✋ I can cover this", "emoji": true },
      "value": "f2a7...11b3", "action_id": "cover_sub_request"
    }]},
    { "type": "divider" },
    { "type": "context", "elements": [
      { "type": "mrkdwn", "text": "_Please respond quickly — studio capacity is limited._ · Request ID: `f2a7...11b3`" }
    ]}
  ]
}
```

### 3e. Email

- **Subject:** `[URGENT: REFORMER] Priya Singh — Tuesday, Apr 14th at 7:00 AM`
- **Header:** `🚨 [URGENT: REFORMER] Sub Request` (red).
- **Urgent callout:** rendered.
- **Priority:** high.

### 3f. Manager follow-up expectation (Joey §7)

> The staff pool has been notified on Slack. Please follow up if no one has claimed the slot within 30 minutes.

Given this is < 24 h out AND Reformer-certified, Joey's runbook suggests the manager should begin direct outreach to certified instructors **immediately** rather than waiting the full 30 minutes.

---

## Failure-branch dry run (Sample 2, with Slack down)

If `SLACK_STAFF_WEBHOOK_URL` 500s while the email succeeds:

1. `Slack: Notify Staff Pool` fails → `continueOnFail: true` → item proceeds carrying `error`.
2. `Email: Notify Studio Manager` succeeds independently (Merge fed both in parallel).
3. `IF: Any Notification Failed?` sees Slack's error → routes to TRUE.
4. `Error: Notify Ops Channel` POSTs to `ERROR_NOTIFICATION_WEBHOOK`:

```json
{
  "username": "n8n Ops",
  "text": ":rotating_light: *Sub Alert notification failure* — request `c7de...9041`",
  "embeds": [{
    "title": "Velo Pilates — Sub Alert: partial failure",
    "color": 12793898,
    "fields": [
      { "name": "Instructor", "value": "Marcus Tan", "inline": true },
      { "name": "When",       "value": "Wednesday, Apr 15th at 5:30 PM", "inline": true },
      { "name": "Class Type", "value": "Reformer", "inline": true },
      { "name": "Slack error", "value": "500 Internal Server Error from hooks.slack.com" },
      { "name": "Email error", "value": "ok" },
      { "name": "Request ID",  "value": "`c7de...9041`" }
    ],
    "footer": { "text": "workflow: Velo Pilates — Sub Request Alert" }
  }]
}
```

The manager still gets the email; ops still knows Slack dropped the ball.
