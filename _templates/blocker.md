---
type: blocker
kind: {{kind}}            # blocker | risk | dependency (default: blocker)
project: {{project}}
status: open
date: {{date}}
severity: {{severity}}
owner: {{owner}}
due: {{due}}
jira: {{jira}}            # optional ticket key, e.g. DEMO-123
probability: {{probability}}   # risk only
impact_level: {{impact_level}} # risk only
depends_on: {{depends_on}}     # dependency only (alias, no real names)
tags: []
---

# {{kind_label}}: {{title}}

## Description

{{description}}

## Impact

{{impact}}

## Resolution Path

{{resolution}}

## Next Action

| Owner | Action | Due |
|-------|--------|-----|
| {{owner}} | {{next_action}} | {{due}} |

## Mitigation (risk) / Dependency Detail

{{mitigation}}

## Updates

- **{{date}}**: Created

---

## Links

### Project
- [[01-index/{{project}}|{{project_name}}]]

### Related
%% AI determines appropriate links based on context %%
