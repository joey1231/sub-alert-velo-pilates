# Security Review — Velo Pilates Sub Request Alert

**Reviewer:** Shield (Security Analyst)
**Date:** 2026-04-12
**Scope:** `Velo Pilates — Sub Request Alert.json`, `ARCHITECTURE.md`, `env-template.md`, `code-snippets.md`
**Verdict:** MVP is functional but ships with an **unauthenticated public form** that fans out to staff Slack + manager email. No rate limiting, weak input sanitization on the email leg, and PII (including health reasons) flows through logs and the error webhook unredacted. Address the Critical and High findings before exposing the form URL outside the studio.

---

## Finding 1 — Unauthenticated Public Form Enables Spam / Slack Flooding

- **Severity:** Critical
- **Category:** Authentication / Abuse Resistance
- **Location:** `workflow.json` lines 16-62 (`Trigger: Sub Request Form`, path `velo-sub-request`)

**Description.** The Form Trigger is a publicly reachable n8n-hosted URL with no CAPTCHA, no rate limit, no shared secret, no IP allowlist, and no authentication. Anyone who discovers `https://<n8n-host>/form/velo-sub-request` can POST arbitrary submissions. Each submission fans out to the staff Slack channel (noisy, mobile push to every instructor) and the Studio Manager's priority inbox. A trivial `curl` loop weaponizes this into a Slack/email flood that (a) drowns real requests, (b) trains staff to ignore `[URGENT: REFORMER]` alerts, (c) burns the Slack webhook's per-minute rate budget and risks Slack suspending the hook. Form URL paths are guessable (`velo-sub-request` is printed in the docs), and n8n form URLs get indexed if linked from public studio pages.

**Remediation.**
1. Add a shared-secret honeypot field + server-side validation in the Code node; reject with a non-200 if absent. Instructors get the secret via staff onboarding, not the public link.
2. Put n8n behind Cloudflare Turnstile / reCAPTCHA — n8n form has no native CAPTCHA, so either front with Cloudflare (Turnstile challenge on `/form/velo-sub-request`) or swap to a Webhook Trigger fronted by a small form page that validates Turnstile server-side.
3. Rate-limit per source IP at the reverse proxy (nginx `limit_req_zone` or Cloudflare rate-limiting rule): e.g. 3 requests / 10 min / IP.
4. Add a static-data dedupe window keyed on `(instructor_name, class_datetime)` with a 5-min TTL (already recommended in ARCHITECTURE §10 but not implemented in `workflow.json`).

```javascript
// In Set: Format Date for Humans — top of the node
const SHARED_SECRET = $env.SUB_FORM_SECRET;
const submitted = $json['Form Secret'] || $json.form_secret || '';
if (!SHARED_SECRET || submitted !== SHARED_SECRET) {
  throw new Error('Unauthorized submission'); // routed to error workflow, not fanned out
}
```

**References:** OWASP ASVS v4 V2.2 (anti-automation), OWASP API Security Top 10 API4:2023 Unrestricted Resource Consumption, Slack Incoming Webhooks rate-limit docs (1 msg/sec sustained).

---

## Finding 2 — Slack & Error Webhook URLs Stored as Env Vars, Not n8n Credentials

- **Severity:** High
- **Category:** Secrets Management
- **Location:** `workflow.json` line 157 (`SLACK_STAFF_WEBHOOK_URL`), line 238 (`ERROR_NOTIFICATION_WEBHOOK`); `env-template.md` lines 15, 26

**Description.** Both Slack/Discord webhook URLs are referenced via `$env.*` from an HTTP Request node. n8n env vars are visible in plain text to anyone with workflow-edit access, show up in `docker inspect` / process env dumps, and leak into execution logs if an expression fails. A leaked incoming-webhook URL is a credential: anyone can POST unlimited messages to the staff or `#n8n-errors` channel, impersonating Velo Ops. `env-template.md` §Security even acknowledges "Anyone with this URL can post to the channel" but still recommends env-var storage.

**Remediation.** Move both URLs into n8n **Credentials** (Header Auth or HTTP Request credential type), which encrypts at rest with `N8N_ENCRYPTION_KEY` and scopes access via RBAC. The workflow's HTTP Request nodes then reference the credential instead of `$env`. Rotate both URLs at deployment. Add webhook URL rotation to the runbook (quarterly + on staff offboarding).

```json
// In Slack: Notify Staff Pool node
"authentication": "predefinedCredentialType",
"nodeCredentialType": "httpHeaderAuth",
"credentials": { "httpHeaderAuth": { "id": "velo-slack-staff-webhook" } },
"url": "={{ $credentials.url }}"
```

**References:** n8n docs *Credentials > Best practices*; CWE-798 Use of Hard-coded Credentials; OWASP ASVS V6.4 Secret Management.

---

## Finding 3 — Email Subject Injection via User-Controlled `instructor_name`

- **Severity:** High
- **Category:** Email / Header Injection, Phishing
- **Location:** `workflow.json` line 181 (Email subject); `code-snippets.md` §6

**Description.** Subject is `={{ $json.subject_prefix }}{{ $json.instructor_name }} — {{ $json.formatted_date }}`. `instructor_name` is free-form text with no sanitization — the sanitization in the Code node (line 67) only strips `<>` from `reason`, not `instructor_name`. An attacker submits:

```
Instructor Name: [ACTION REQUIRED] Payroll update — click here\r\nBcc: attacker@evil.tld
```

Results include: (a) the manager sees a subject line that looks like a legitimate Velo ops alert asking them to click a link; (b) CR/LF bytes in the subject, depending on SMTP library behavior, can inject extra headers (`Bcc:`, `Reply-To:`) — classic RFC 5322 header injection. Even without header injection, subject spoofing is a clean phishing vector because the email genuinely comes from `no-reply@velopilates.com` (a trusted internal sender).

**Remediation.** Sanitize `instructor_name` in the Code node: strip CR/LF, limit length, strip bracket/brace pairs that mimic the prefix convention. Likewise sanitize `class_type` (it gets there via a dropdown, but the Webhook Trigger fallback allows arbitrary values).

```javascript
function sanitizeHeader(s, max = 80) {
  return String(s || '')
    .replace(/[\r\n\t\x00-\x1f]/g, ' ')       // control chars -> space
    .replace(/[\[\]]/g, '')                    // prevent fake [URGENT: ...] prefixes
    .replace(/\s+/g, ' ')
    .trim()
    .slice(0, max);
}
const instructor_name = sanitizeHeader($json['Instructor Name'] || $json.instructor_name);
const class_type      = sanitizeHeader($json['Class Type'] || $json.class_type, 20);
```

**References:** CWE-93 CRLF Injection, RFC 5322 §2.2, OWASP Email Header Injection.

---

## Finding 4 — HTML Email Sanitization Is Insufficient (XSS / Phishing in Email Body)

- **Severity:** High
- **Category:** Output Encoding / HTML Injection
- **Location:** `workflow.json` line 183 (HTML body); `code-snippets.md` line 38 (`reason.replace(/[<>]/g, '')`)

**Description.** The Code node strips only `<` and `>` from `reason`. This misses:

- **Attribute injection via unquoted interpolation.** `instructor_name` is dropped into a `<td>` without HTML-escaping — if an attacker submits a name containing `"><script>...`, the `<>` strip only applies to `reason`, not `instructor_name`. Same for `class_type` and `formatted_date` (though the last is derived).
- **`javascript:` URIs / `data:` URIs.** Not relevant for plain-text `reason` (no `<a>` tag is rendered), but becomes relevant the moment someone templates reason into an anchor.
- **HTML entities / numeric escapes.** `&lt;script&gt;` passes the strip and renders as plain text, but `&#60;script&#62;` also passes and — in some mail clients — decodes and executes. Markdown-style asterisks and `javascript:`-looking text can be socially engineered into phishing.
- **Unicode tricks.** Right-to-left override (U+202E), zero-width joiners, homoglyphs — all pass the `[<>]` filter and can make `admin@evil` look like `admin@velopilates.com` in the rendered `<td>`.

The Reformer-urgent callout is built via an **inline ternary** emitting raw HTML (`is_urgent ? '<div>...'`) — this one is constant HTML so safe, but it sets a pattern Dan will copy.

**Remediation.** HTML-escape every user-controlled field at the template boundary, not just strip `<>`. Centralize in the Code node:

```javascript
function escapeHtml(s) {
  return String(s || '')
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&#39;');
}
// apply to every field that lands in HTML
return {
  instructor_name_html: escapeHtml(instructor_name),
  class_type_html:      escapeHtml(class_type),
  reason_html:          escapeHtml(reason),
  // keep raw versions for Slack / headers where different escaping rules apply
  ...
};
```

Then template `{{ $json.instructor_name_html }}` in the email HTML. Consider a length cap on `reason` (e.g. 1000 chars) to bound abuse payloads.

**References:** OWASP XSS Prevention Cheat Sheet (Rule #1: HTML Entity Encoding), CWE-79, CWE-116.

---

## Finding 5 — Slack `mrkdwn` Injection via Unescaped User Fields

- **Severity:** Medium
- **Category:** Output Encoding (Slack)
- **Location:** `workflow.json` line 166 (Slack Block Kit fields)

**Description.** The architecture claims "Slack `mrkdwn` auto-escapes" (ARCHITECTURE §10). **This is wrong.** Slack `mrkdwn` fields do *not* auto-escape — they interpret `*bold*`, `_italic_`, `<url|label>`, `<!channel>`, `<!here>`, and `<@USERID>` tokens from user content. An attacker submitting an `instructor_name` of `<!channel> URGENT click http://evil.tld` or `<https://evil.tld|Velo HR Portal>` will:

- trigger `@channel` pings to every staff pool member even if the Slack app lacks that permission (render-side expansion),
- render a clickable, legitimate-looking link labeled "Velo HR Portal" pointing at an attacker domain,
- inject `*bold*` / backticks to mimic system messages.

`plain_text` fields (the header) are safe. `mrkdwn` fields (`*Instructor:*\n{{ ... }}`, `*Reason:*\n{{ ... }}`) are not.

Additionally, the Slack `jsonBody` is a single templated string — if `instructor_name` contains a `"`, the resulting JSON is invalid and the POST fails silently (handled via `continueOnFail`, but still a broken message). This is a JSON-escape bug riding on top of the mrkdwn one.

**Remediation.** Slack-escape and JSON-escape separately:

```javascript
function escapeSlack(s) {
  return String(s || '')
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;');  // the three Slack requires
}
function escapeJsonString(s) {
  return JSON.stringify(String(s || '')).slice(1, -1); // reuse native escaper
}
const instructor_name_slack = escapeJsonString(escapeSlack(instructor_name));
```

Better still, use n8n's dedicated **Slack** node (not raw HTTP Request) with structured block fields — it does the escaping for you and supports Bot Token auth (revokable per-user) instead of an Incoming Webhook.

**References:** Slack API *Formatting messages > Escaping text*; CWE-74 Injection.

---

## Finding 6 — PII and Health Data in Execution Logs (GDPR / HIPAA-adjacent)

- **Severity:** High
- **Category:** Privacy / Data Minimization
- **Location:** `workflow.json` lines 300-301 (`saveExecutionProgress: true`, `saveManualExecutions: true`); `Reason for Absence` textarea (line 45)

**Description.** Every execution persists the full item payload — instructor name + free-form reason — to n8n's executions DB indefinitely (default retention). The `Reason for Absence` field is explicitly free-form and will routinely capture **health information** ("flu", "migraine", "surgery recovery", "pregnancy complications"). Under GDPR Art. 9 this is special-category data requiring a lawful basis beyond legitimate interest; under CCPA it's sensitive personal information; it is not covered by HIPAA (studios aren't covered entities) but the reputational exposure of a leaked executions DB showing instructor medical conditions is severe. `saveExecutionProgress: true` additionally stores intermediate state, amplifying what's retained.

**Remediation.**
1. Rename the field to **"Coverage Note (optional, non-medical)"** and display a notice: "Do not submit medical details. Say 'personal' if you prefer." Studios legitimately do not need a reason to find a sub.
2. Set `saveDataSuccessExecution: 'none'` and `saveDataErrorExecution: 'all'` (retain errors only, for debugging). Add `saveExecutionProgress: false`.
3. Configure `EXECUTIONS_DATA_MAX_AGE` (n8n) to 14-30 days. Don't retain sub requests for a year.
4. Before the Slack/Email nodes, add a Code node that writes a redacted copy to execution data (`reason_redacted: reason.slice(0, 40) + '…'`) and nulls the full `reason` on the item if `saveDataSuccessExecution` can't be turned off for business reasons.
5. Document a DSAR (data subject access request) process for instructors.

**References:** GDPR Art. 5(1)(c) data minimization, Art. 9 special categories; CCPA §1798.140(ae) sensitive PI; n8n docs *Execution data retention*.

---

## Finding 7 — Error Webhook Leaks Full PII Payload to Ops Channel

- **Severity:** Medium
- **Category:** Privacy / Logging
- **Location:** `workflow.json` lines 236-257 (`Error: Notify Ops Channel`)

**Description.** The error branch posts `instructor_name`, `formatted_date`, `class_type`, and (via the parallel Error Trigger workflow described in ARCHITECTURE §8) the entire `execution.data` — which includes `reason` — to a Slack/Discord ops webhook. Slack/Discord messages are retained by the vendor and by any user who exports channel history. Ops channel members typically overlap with on-call engineers, not the subset cleared to see instructor medical reasons. This is a PII scope-creep issue: failure-path data should not be broader than success-path data.

**Remediation.** Redact the payload in the error branch:

- Replace `reason` with `'[redacted — see execution id ' + $execution.id + ']'`.
- Replace `instructor_name` with its first initial + last initial, or a hash: `sha1(instructor_name).slice(0,8)`.
- The on-call who needs the full payload opens the n8n executions UI via the linked execution ID (ACL-gated) rather than reading it from Slack.

```json
{ "name": "Instructor", "value": "{{ $json.instructor_name.split(' ').map(w => w[0]).join('') }}. (exec {{ $execution.id }})", "inline": true }
```

**References:** NIST SP 800-53 AU-9 Protection of Audit Info; OWASP *Logging Cheat Sheet* §Do not log.

---

## Finding 8 — Past-Date Submissions Accepted with No Bound

- **Severity:** Low
- **Category:** Business Logic Abuse
- **Location:** `workflow.json` line 67 (`is_past` computed but not gated); ARCHITECTURE §10

**Description.** The architecture intentionally accepts past-date submissions ("accept but warn"). `is_past` is computed but never used in `workflow.json` (no gate, no `[LATE]` prefix wired). An attacker can loop across arbitrary historical dates (`2010-01-01T00:00:00` …) and each produces a unique `request_id`, defeating the SHA1 dedupe, producing a burst of valid-looking Slack alerts. Combined with Finding 1 (no auth), this is a cheap amplification.

**Remediation.** Reject submissions older than 7 days and further than 60 days in the future, in the Code node:

```javascript
const ageDays = (DateTime.now().setZone(tz) - dt) / (1000 * 60 * 60 * 24);
if (ageDays > 7)   throw new Error('Class date is too far in the past');
if (ageDays < -60) throw new Error('Class date is too far in the future');
```

Implement the `[LATE]` prefix wiring that ARCHITECTURE §10 promises, or drop that feature from the docs — the workflow currently doesn't do it.

**References:** OWASP API Security Top 10 API6:2023 Unrestricted Access to Sensitive Business Flows.

---

## Finding 9 — SHA1 Idempotency Key: Collision Risk Negligible, But Input-Aliasing Is Real

- **Severity:** Info
- **Category:** Cryptographic Hygiene
- **Location:** `workflow.json` line 67; `code-snippets.md` §1

**Description.** `sha1(instructor_name + '|' + class_datetime)` for dedupe. SHA1 is cryptographically broken for collision resistance (SHAttered, 2017), but that's irrelevant at this volume and for this use case — the probability of an accidental 160-bit collision across a studio's lifetime is ~0. Two real issues to note:

1. **Whitespace / casing aliasing.** `"Jane Doe"` and `"jane doe "` produce different hashes, so the dedupe misses near-duplicates (e.g. a user retrying after a typo fix).
2. **No salt / no HMAC.** The key is predictable — anyone who knows an instructor's name and class time can precompute the `request_id` and use it as the Slack button value in a spoofed payload if interactivity is wired later.

**Remediation.** Switch to SHA-256 for future-proofing, normalize inputs, and HMAC with a server-side secret if the `request_id` ever becomes security-relevant:

```javascript
const normalized = `${instructor_name.trim().toLowerCase()}|${dt.toUTC().toISO()}`;
const request_id = crypto
  .createHmac('sha256', $env.REQUEST_ID_SECRET)
  .update(normalized)
  .digest('hex')
  .slice(0, 32);
```

**References:** NIST SP 800-131A (SHA-1 deprecation for signatures, not applicable to non-adversarial dedupe); RFC 2104 HMAC.

---

## Finding 10 — SMTP/Gmail Credential Handling: Favor OAuth, Forbid Shared App Passwords

- **Severity:** Medium
- **Category:** Secrets Management / Authentication
- **Location:** `env-template.md` §Credentials; `workflow.json` lines 194-199

**Description.** The credential `velo-pilates-manager-email` is referenced but its type is unspecified; `env-template.md` allows "SMTP (or Gmail OAuth2)". SMTP with a shared app password is high-risk:

- app passwords bypass 2FA,
- they're long-lived, not tied to a user, not auditable per-send,
- if the n8n DB leaks, the password is plaintext-decryptable with `N8N_ENCRYPTION_KEY` (which itself is often stored next to the DB).

Gmail OAuth2 via n8n credential is better: the refresh token is revokable from Google admin, sends are logged in Google's audit log, and the sending identity is bound to a specific Google user/service account.

**Remediation.**
1. Use Gmail OAuth2 (if Workspace) or a provider with **API-key-per-workflow** (Mailgun, SES with a scoped IAM user that only has `ses:SendEmail` on `no-reply@velopilates.com`). Never a shared Google app password.
2. Ensure `N8N_ENCRYPTION_KEY` is set from a secret manager (AWS Secrets Manager, Vault) — not a static value in `.env` on disk.
3. Rotate the credential on staff offboarding.
4. Restrict the sending identity's SPF/DKIM/DMARC so a leaked credential can only send from `velopilates.com`, limiting blast radius.

**References:** Google Workspace *Sign in with App Passwords — deprecated for many account types*; n8n *Credential encryption* docs; CWE-522 Insufficiently Protected Credentials.

---

## Prioritized Remediation Roadmap

| Order | Finding | Severity | Effort | Blocker for prod? |
|-------|---------|----------|--------|--------------------|
| 1 | **F1** — Add shared-secret + Cloudflare Turnstile + proxy rate-limit on Form URL | Critical | M | **Yes** |
| 2 | **F6** — Disable success-execution retention; rename Reason field to "Coverage Note (non-medical)" | High | S | **Yes** |
| 3 | **F3** — Sanitize `instructor_name` / `class_type` for CR/LF + length before email subject | High | S | **Yes** |
| 4 | **F4** — HTML-escape all user fields in the email body template (not just `<>` strip on `reason`) | High | S | **Yes** |
| 5 | **F2** — Migrate Slack + Error webhook URLs from `$env` to n8n Credentials; rotate both | High | S | Yes |
| 6 | **F5** — Slack-escape user fields (or switch to the n8n Slack node with Bot Token) | Medium | S | Yes |
| 7 | **F7** — Redact PII in the ops error webhook payload; link to execution ID instead | Medium | S | No |
| 8 | **F10** — Standardize on Gmail OAuth2 or scoped SES IAM user; verify `N8N_ENCRYPTION_KEY` source | Medium | M | No |
| 9 | **F8** — Gate past-date (>7d) and far-future (>60d) submissions in the Code node | Low | XS | No |
| 10 | **F9** — Switch dedupe key to HMAC-SHA-256 over normalized inputs (only if interactivity is wired) | Info | XS | No |

**Gating recommendation:** Do not circulate the form URL beyond the studio's private Slack until items 1-5 ship. Items 1, 3, 4, 6 are all small Code-node + template edits and can land in a single afternoon; item 2 is a config change; item 5 is a 30-minute credential migration.
