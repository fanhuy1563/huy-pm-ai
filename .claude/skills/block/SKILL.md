---
name: block
description: Flag a blocker, risk or dependency with severity, owner, due date and next action. Checks for duplicates before creating. Use for "/block project: description --severity high --due friday", "/block project: description --kind risk --probability high --impact high", "/block project: description --kind dependency --on Customer-A".
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, TaskCreate, TaskUpdate, TaskList, TaskGet
user-invocable: true
---

# /block — Flag Blocker, Risk or Dependency

Create or update blocker notes with severity, owner, and due date. Also covers **risks** and **dependencies** (same folder `blockers/{project}/`, same filename pattern). Without `--kind` the behavior is exactly the original: a blocker.

## Context

Today's date: `!date +%Y-%m-%d`
Existing blockers: `!ls blockers/*/*.md 2>/dev/null | tail -10`

Reference template: @_templates/blocker.md
Config: @_core/config.yaml
Processing logic: @_core/PROCESSING.md

## Input

User input: $ARGUMENTS

## Processing Steps

1. **Parse Input**
   - Extract project (before colon)
   - Extract description
   - Parse flags: --severity, --owner, --due
   - Parse extension flags (optional): `--kind blocker|risk|dependency` (default: blocker), `--next "<next action>"`, `--jira KEY-123`
   - Risk only: `--probability high|medium|low`, `--impact high|medium|low`, `--mitigation "<plan>"`. If severity is not given, derive it: high/high → high; high/medium or medium/high → high; medium/medium → medium; otherwise low.
   - Dependency only: `--on "<who/what, alias only>"` (the party or item we depend on), `--needed-by <date>`
   - Default severity: medium
   - Auto-detect kind from wording when `--kind` is absent: "rủi ro / risk / may / có thể trễ" → risk; "phụ thuộc / dependency / waiting on / chờ ... cung cấp" → dependency; otherwise blocker

2. **Severity Mapping**
   - critical/urgent/p0/p1 → high
   - medium/normal/p2 → medium
   - low/minor/p3 → low

3. **Duplicate Check**
   - Search `blockers/{project}/*.md` for similar open blockers
   - If similar found: Prompt user to update existing or create new

4. **Create Blocker Note**
   - Filename: `blockers/{project}/{date}-{slug}.md` (unchanged for all kinds)
   - Apply template with extracted data; set `kind` in frontmatter
   - Always capture a **Next Action** (owner + due). If missing, ask for it in one line or propose one.
   - Add `## Links` section
   - Confidentiality: use aliases only; mask real customer names, contract values and credentials (see `.claude/rules/language-and-confidentiality.md`)

5. **Update References**
   - Add to project index if exists
   - If critical (high severity + due < 2 days): Flag for escalation

6. **Append to Vault Log**
   - Append entry to `01-index/_vault-log.md` (see `.claude/rules/vault-log.md`)
   - Action: `blocker`
   - Details: kind, severity, owner, one-line description

## Output

```
Created: blockers/{project}/{date}-{slug}.md
Kind: {kind} | Severity: {severity} | Owner: {owner} | Due: {due}
Next action: {next_action}
```

Output in Vietnamese by default (per `_core/identity.md`). Do not draft customer-facing text here — suggest `/comms {project}: escalate ...` when the customer needs to know.

## Export (Optional)

Supports `--xlsx` flag. See `.claude/rules/export-formats.md` for layout specs and workflow. Complete normal processing first, then generate the formatted file.
