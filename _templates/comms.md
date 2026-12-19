---
type: comms
project: {{project}}
status: draft
date: {{date}}
audience: {{audience_alias}}
intent: {{intent}}
language: en
tags: []
---

# {{subject}}

> DRAFT — not sent. Use aliases only (Customer-A, Stakeholder-1). No contract values, credentials or personal data.

**To**: {{audience_alias}}
**Subject**: {{subject}}

---

Hi {{greeting_name}},

{{opening_line}}

**Summary**
{{key_message}}

**Status** ({{rag}}): {{status_line}}

**Next steps**

| Owner | Action | Due |
|-------|--------|-----|
{{#each next_steps}}
| {{this.owner}} | {{this.action}} | {{this.due}} |
{{/each}}

{{ask_or_closing}}

Best regards,
{{sender_alias}}

---

## Pre-send checklist (internal, Vietnamese)

- [ ] Đúng người nhận, đúng ngôn ngữ (English)
- [ ] Không có dữ liệu nhạy cảm / tên thật / giá trị hợp đồng
- [ ] Ngày, owner, yêu cầu rõ ràng
- [ ] Giọng điệu phù hợp, không đổ lỗi
- [ ] Đã duyệt nội bộ (nếu là escalation)

---

## Links

### Project
- [[01-index/{{project}}|{{project_name}}]]

### Source (internal)
%% AI links the blocker / meeting / daily notes the draft is based on %%
