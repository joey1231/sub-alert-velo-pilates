# Velo Pilates — Automated Instructor Substitution Alert System

An n8n workflow that routes instructor sub requests to the staff Slack pool and the Studio Manager's inbox, with Reformer-urgency flagging and a dedicated error branch.

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![Slack](https://img.shields.io/badge/Slack-Incoming%20Webhook-4A154B?logo=slack&logoColor=white)
![Email](https://img.shields.io/badge/Email-SMTP%20%7C%20Gmail%20OAuth2-1A73E8?logo=gmail&logoColor=white)
![Luxon](https://img.shields.io/badge/Luxon-date%20formatting-FFCB2B)
![License](https://img.shields.io/badge/License-Confidential-lightgrey)

---

## Architecture

```mermaid
flowchart LR
    I[Instructor] -->|submits form| F[n8n Form Trigger]
    F --> FMT[Set: Format Date]
    FMT --> IFR{Reformer?}
    IFR -- yes --> U[Urgent Context]
    IFR -- no  --> S[Standard Context]
    U --> M[Merge]
    S --> M
    M --> SL[Slack: Staff Pool]
    M --> EM[Email: Studio Manager]
    SL --> G{Any leg failed?}
    EM --> G
    G -- yes --> ERR[Error: Ops Webhook]
    G -- no  --> D((Done))

    classDef urgent fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D;
    classDef err fill:#FEE2E2,stroke:#EF4444,color:#991B1B;
    class U urgent;
    class G,ERR err;
```

---

## Quick Start

- Read **[SETUP-GUIDE.md](./SETUP-GUIDE.md)** end-to-end — it is the source of truth for installation.
- Import `Velo Pilates — Sub Request Alert.json` into n8n.
- Create the `Velo Pilates Manager Email` credential (SMTP or Gmail OAuth2).
- Populate the five environment variables from `env-template.md`.
- Run the four test scenarios in `sample-payloads.md`.
- Activate the workflow and share the form URL with instructors.

---

## File Inventory

| File | Purpose |
|---|---|
| `README.md` | This file — public overview. |
| `SETUP-GUIDE.md` | Full client-ready setup guide (exported to PDF). |
| `ARCHITECTURE.md` | Joey's design document — rationale, logic flow, edge cases, naming conventions. |
| `Velo Pilates — Sub Request Alert.json` | Importable n8n workflow. |
| `env-template.md` | Environment variables and credential sourcing instructions. |
| `code-snippets.md` | Annotated walkthrough of every non-trivial node expression. |
| `sample-payloads.md` | Three end-to-end sample submissions plus a failure-branch dry run. |

---

## Acceptance Criteria

1. Sub Request form submission posts a Block Kit Slack notification to the staff pool with instructor, class date/time, class type, and reason.
2. A high-priority HTML email is delivered to `MANAGER_EMAIL` with `X-Priority: 1` and `Importance: high`.
3. Reformer submissions carry the `[URGENT: REFORMER]` prefix on both Slack and email.
4. Dates render as `Monday, Oct 12th at 5:00 PM`; any notification failure alerts a dedicated ops channel.

Full Pass/Evidence table lives in SETUP-GUIDE.md §10.

---

## License & Confidentiality

Prepared for **Velo Pilates** under contract. This repository and its contents are confidential and are not licensed for redistribution. Webhook URLs, credentials, and the manager email address must never be committed to public source control.
