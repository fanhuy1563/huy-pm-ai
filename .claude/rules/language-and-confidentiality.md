# Language & Confidentiality Rules (Personal Customization)

Owner: Project Manager, FPT Software. Timezone: `Asia/Ho_Chi_Minh`.

## Language

| Output | Language |
|--------|----------|
| Notes, daily, blockers, risks, meetings, reports, coaching, chat replies | **Vietnamese (default)** |
| Customer-facing communication (`/comms`, emails, updates, follow-ups) | **English** |
| File names, slugs, frontmatter keys, folder names | English / ASCII (naming-as-API) |
| Technical terms (sprint, blocker, backlog, release, UAT...) | Keep in English inside Vietnamese text |

- If the user explicitly asks for another language in a request, follow the request for that output only.
- Internal summary of a customer email may be Vietnamese; the email itself stays English.

## Confidentiality — hard rules

Never write any of the following into any note, report, template, commit or export:

- Real customer / company names, people names, emails, phone numbers
- Contract values, rates, pricing, budgets, invoices, salaries
- Credentials: passwords, API keys, tokens, VPN or server addresses
- Source code, internal URLs, ticket text copied verbatim from a customer system
- Personal data (PII) of customers or their end users

Instead:

- Use **aliases**: `Customer-A`, `Vendor-X`, `Stakeholder-1`, `Member-1`.
- Use **synthetic data** in `project-demo` and in all examples.
- Reference tickets by key only (e.g. `DEMO-123`), never paste full customer descriptions.
- If the user pastes something that looks confidential, **stop, warn in one line, and ask to mask it** before saving.
- Customer communication drafts are **drafts only**: never claim they were sent, and keep them out of git (`comms/drafts-private/`).

## Auto-commit

Auto-commit is **disabled** (`GIT_AUTO_COMMIT=false`). Commit and push only when the user runs `/push` or asks explicitly.
