---
name: comms
description: Draft professional customer-facing English emails, status updates, escalations and follow-ups from vault context (status, blockers, risks, meetings). Drafts only — never sends. Use for "/comms project-demo: weekly update", "/comms project-demo followup meeting 2026-01-15", "/comms project-demo escalate blocker api-access".
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, TaskCreate, TaskUpdate, TaskList, TaskGet
user-invocable: true
---

# /comms — Customer Communication

Draft professional **English** emails and updates for customers, grounded in the vault. Internal explanation to the user is in Vietnamese; the draft itself is English.

## Context

Today's date: `!date +%Y-%m-%d`
Config: @_core/config.yaml
Identity: @_core/identity.md
Rules: @.claude/rules/language-and-confidentiality.md
Template: @_templates/comms.md

## Usage

```
/comms project-demo: weekly status update
/comms project-demo: follow-up on yesterday's meeting
/comms project-demo: escalate blocker api-access
/comms project-demo: request approval for change request
/comms project-demo: delay notice --tone firm
```

Flags: `--tone formal|friendly|firm` (default: formal-friendly), `--to <role-alias>`, `--docx` (export as Word).

## Processing Steps

1. **Parse** project, intent (update / follow-up / escalation / request / delay notice / thank-you), audience (alias only), tone.
2. **Gather context** (read only what is needed):
   - `01-index/{project}.md`, latest `daily/` entries
   - open `blockers/{project}/` (blockers, risks, dependencies)
   - latest `meetings/*-external-*` or relevant meeting
   - decisions in `decisions/{project}/`
3. **Confidentiality check** — before drafting, apply `.claude/rules/language-and-confidentiality.md`. Use aliases; strip names, contract values, credentials, internal-only commentary (e.g. internal risk opinions, team capacity issues).
4. **Draft in English** following the template: subject, greeting, context (1 line), key message, status/RAG, asks & next steps with owner + date, closing.
   - Lead with the outcome or the ask, not the history.
   - One email = one main purpose. Be specific on dates and owners.
   - Bad news: state it early, with impact, mitigation and what you need.
   - Do not over-promise; do not blame; do not expose internal discussions.
5. **Pre-send checklist** (shown to the user in Vietnamese): đúng người nhận, không lộ dữ liệu nhạy cảm, ngày/owner rõ, giọng điệu phù hợp, đã duyệt nội bộ.
6. **Save** (only if the user asks to keep it): `comms/{project}/{date}-{slug}.md` from `_templates/comms.md`, `status: draft`. Add backlink to `01-index/{project}.md`.
7. Append to `01-index/_vault-log.md` (action: `comms`) if a file was saved.

## Output

```
Draft (English) — ready to copy
---
Subject: ...
...
---
Checklist trước khi gửi (VI): ...
Saved: comms/{project}/{date}-{slug}.md   (nếu có lưu)
```

## Safety

- **Never send** or claim to have sent anything. Output is a draft for the user to review.
- Never include real customer data; use aliases. If the input contains confidential data, warn and ask to mask it.
- Escalation drafts must be factual and traceable to a blocker/meeting note (cite the vault note in the internal explanation, not in the email).

## Export (Optional)

Supports `--docx`. See `.claude/rules/export-formats.md`. Complete the draft first, then generate the file into `reports/exports/`.
