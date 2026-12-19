# My Customizations (AI PM Assistant — FPT Software PM)

Ghi lại mọi thay đổi so với PM-Kit gốc (v2026.10.11) để merge khi cập nhật framework.
Mục tiêu: giữ nguyên chức năng PM-Kit, chỉ thêm/tùy biến.

## Quyết định

- Project `project-demo`, chỉ dùng dữ liệu giả lập (synthetic).
- `/block` mở rộng: blocker + risk + dependency (cùng thư mục `blockers/{project}/`).
- Skill: cách hybrid — rule ngôn ngữ/bảo mật đặt ở `_core/identity.md` + rules; chỉ sửa skill/template khi cần.
- Báo cáo: Markdown, Excel (`--xlsx`), Word (`--docx`).
- Ngôn ngữ: tiếng Việt mặc định; giao tiếp khách hàng: English.
- Múi giờ: Asia/Ho_Chi_Minh. Auto-commit: tắt. Jira: sau.

## File được SỬA

| File | Thay đổi | Rủi ro khi `/update` |
|------|----------|----------------------|
| `_core/identity.md` | Hồ sơ cá nhân, 5 chức năng, rule ngôn ngữ/bảo mật | Không bị ghi đè |
| `_core/config.yaml` | project-demo, `comms` path/note type, `kind` cho blocker, keyword tiếng Việt, `preferences` | Hybrid: tự merge diff |
| `.gitignore` | Chặn `comms/drafts-private/`, `*.confidential.*`, `customer-raw/`, file export, secret | Hybrid: tự merge diff |
| `.claude/settings.json` | `GIT_AUTO_COMMIT=false`, quyền ghi `comms/**` | Bị ghi đè — làm lại |
| `CLAUDE.md` | Bảng skill (`/comms`), `comms/`, mục Personal Setup | Bị ghi đè — làm lại |
| `.claude/output-styles/pm-coach.md` | Thêm Delivery Context | Bị ghi đè — làm lại |
| `.claude/skills/block/SKILL.md` | `--kind`, risk/dependency, next action, bảo mật | Bị ghi đè — làm lại |
| `_templates/blocker.md` | Thêm `kind`, `jira`, `probability`, `impact_level`, `depends_on`, Next Action | Bị ghi đè — làm lại |
| `_templates/meeting.md` | Thêm mục `## Summary` | Bị ghi đè — làm lại |
| `.claude/rules/naming-conventions.md`, `vault-log.md`, `export-formats.md` | Thêm dòng `comms` / report | Bị ghi đè — làm lại |

## File MỚI

- `.claude/skills/comms/SKILL.md` — `/comms` (email/update/follow-up bằng English, chỉ là bản nháp)
- `_templates/comms.md`
- `.claude/rules/language-and-confidentiality.md`
- `comms/.gitkeep`, `comms/project-demo/`
- Dữ liệu giả lập: `01-index/project-demo.md`, `daily/2026-12-18.md`, `blockers/project-demo/*` (3 file), `meetings/2026-12-18-external-demo-weekly-sync.md`, `comms/project-demo/2026-12-19-api-spec-followup.md`, `01-index/_vault-log.md`
- `MY_CUSTOMIZATIONS.md` (file này)

## Cách dùng 5 chức năng

| # | Chức năng | Lệnh mẫu |
|---|-----------|----------|
| 1 | Project Status | `/daily project-demo: hoàn thành DEMO-103, đang làm DEMO-110, bị chặn bởi UAT` · `/progress project-demo` |
| 2 | Risk & Blocker | `/block project-demo: UAT down --severity high --owner Member-1 --due 2026-12-21 --next "Infra khôi phục"` · `/block project-demo: scope change --kind risk --probability medium --impact high` · `/block project-demo: chờ API spec --kind dependency --on Customer-A` |
| 3 | Meeting Intelligence | `/meet project-demo external weekly-sync` rồi dán ghi chú (đã ẩn danh) |
| 4 | Customer Communication | `/comms project-demo: follow-up API spec` (English, chỉ là bản nháp) |
| 5 | PM Reporting | `/today wrap` · `/weekly` · `/report project-demo` · thêm `--xlsx` / `--docx` |

## Việc cần làm sau khi copy vào repo

1. Chạy `./scripts/setup-export.sh` nếu cần xuất Excel/Word.
2. Mở thư mục trong Obsidian; chạy `claude`; thử `/help` và các lệnh mẫu ở trên.
3. Khi dùng dự án thật: thêm vào `_core/config.yaml` bằng **alias** (không dùng tên khách hàng thật), tạo `01-index/{id}.md`, `docs/{id}/`, `decisions/{id}/`, `blockers/{id}/`, `comms/{id}/`. Xóa dữ liệu mẫu `project-demo` nếu không cần.
4. Không chạy `pm-kit update` / `./scripts/update.sh` mà không dùng `--dry-run` trước: các file "bị ghi đè" ở trên sẽ mất chỉnh sửa. Dùng danh sách này để áp lại.
5. Jira (sau này): bật `integrations.jira` trong `_core/config.yaml`, điền site/project_mapping rồi dùng `/jira`.
