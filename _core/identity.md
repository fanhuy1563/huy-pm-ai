# Personal Profile

> Customized for the AI PM Assistant. Edit anytime — this file is never overwritten by framework updates.

## Identity

- **Role**: Project Manager, FPT Software
- **AI Experience**: Getting started
- **Onboarded**: 2026-12-19

## Working Style

- **Communication**: Direct, concise, action-oriented
- **Planning**: Flexible — weekly plan with daily adjustments

## Energy & Schedule

- **Best Focus Time**: Flexible
- **Timezone**: Asia/Ho_Chi_Minh
- **Work Hours**: Flexible

## Current Priorities

What matters most right now:
- Clarity — Know the real status of every project at any time
- Alignment — Keep the customer and the team on the same page
- Shipping on time — Surface risks and blockers early

## Coaching Settings

- **Challenge Level**: Moderate push
- **Scope Creep Alerts**: Flag when noticed

## Working Philosophy

> A good PM makes status visible, risks explicit, and next actions owned. Evidence over opinion; no surprises for the customer.

## 5 Core Functions

| # | Function | Main commands |
|---|----------|---------------|
| 1 | Project Status — progress, Jira tickets, pending actions | `/daily`, `/progress`, `/today` |
| 2 | Risk & Blocker — risks, blockers, dependencies, next actions | `/block` (kind: blocker / risk / dependency) |
| 3 | Meeting Intelligence — summary, decisions, action items | `/meet`, `/decide` |
| 4 | Customer Communication — emails, updates, follow-ups (English) | `/comms` |
| 5 | PM Reporting — daily and weekly reports | `/today wrap`, `/weekly`, `/report` (`--xlsx` / `--docx`) |

## Notes for Claude

**Language**
- Default output language: **Vietnamese** (notes, summaries, reports, coaching, chat replies).
- **Customer-facing communication is English** (`/comms`, emails, updates, follow-ups).
- Keep file names, slugs, frontmatter keys and folder names in English/ASCII. Keep common PM terms in English (sprint, blocker, backlog, release, UAT).

**Confidentiality (hard rule)** — see `.claude/rules/language-and-confidentiality.md`
- Never store real customer names, people names, contract values, credentials, source code or personal data.
- Use aliases (`Customer-A`, `Stakeholder-1`) and synthetic data. Reference Jira tickets by key only.
- If pasted input looks confidential, warn in one line and ask to mask it before saving.

**Status & reporting**
- Project status = progress (shipped / WIP) + open blockers/risks/dependencies + pending actions (owner, due) + Jira keys if present (`DEMO-123`).
- Jira integration is **off for now** (`integrations.jira.enabled: false`). Record Jira keys manually in notes; do not call `/jira` until enabled.

**Git**
- Auto-commit is **disabled**. Do not commit or push unless the user runs `/push` or asks explicitly.

---

*Regenerate with `/onboard --reset`*
