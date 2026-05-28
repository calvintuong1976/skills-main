# Matt Pocock Skills

A collection of agent skills (slash commands and behaviors) loaded by Claude Code. Skills are organized into buckets and consumed by per-repo configuration emitted by `/setup-matt-pocock-skills`.

## Language

**Issue tracker**:
The tool that hosts a repo's issues — GitHub Issues, Linear, a local `.scratch/` markdown convention, or similar. Skills like `to-issues`, `to-prd`, `triage`, and `qa` read from and write to it.
_Avoid_: backlog manager, backlog backend, issue host

**Issue**:
A single tracked unit of work inside an **Issue tracker** — a bug, task, PRD, or slice produced by `to-issues`.
_Avoid_: ticket (use only when quoting external systems that call them tickets)

**Triage role**:
A canonical state-machine label applied to an **Issue** during triage (e.g. `needs-triage`, `ready-for-afk`). Each role maps to a real label string in the **Issue tracker** via `docs/agents/triage-labels.md`.

## Relationships

- An **Issue tracker** holds many **Issues**
- An **Issue** carries one **Triage role** at a time

## Flagged ambiguities

- "backlog" was previously used to mean both the *tool* hosting issues and the *body of work* inside it — resolved: the tool is the **Issue tracker**; "backlog" is no longer used as a domain term.
- "backlog backend" / "backlog manager" — resolved: collapsed into **Issue tracker**.

-------------------------oo0oo-----------------------------
Đây là bản dịch tiếng Việt của đoạn văn bạn đưa:

Kỹ năng của Matt Pocock
Một tập hợp các kỹ năng của agent (lệnh gạch chéo và hành vi) được Claude Code tải vào. Các kỹ năng được tổ chức thành các nhóm (buckets) và được sử dụng bởi cấu hình theo từng repo, được tạo ra bởi lệnh /setup-matt-pocock-skills.

Ngôn ngữ
Issue tracker:
Công cụ lưu trữ các vấn đề (issues) của repo — GitHub Issues, Linear, một quy ước markdown cục bộ trong .scratch/, hoặc tương tự. Các kỹ năng như to-issues, to-prd, triage, và qa đọc và ghi dữ liệu từ đó.
Tránh dùng: backlog manager, backlog backend, issue host

Issue:
Một đơn vị công việc được theo dõi trong Issue tracker — có thể là bug, task, PRD, hoặc một phần việc được tạo bởi to-issues.
Tránh dùng: ticket (chỉ dùng khi trích dẫn hệ thống bên ngoài gọi chúng là ticket)

Triage role:
Một nhãn trạng thái chuẩn (state-machine label) được gán cho một Issue trong quá trình phân loại (ví dụ: needs-triage, ready-for-afk). Mỗi vai trò ánh xạ tới một chuỗi nhãn thực trong Issue tracker thông qua docs/agents/triage-labels.md.

Mối quan hệ
Một Issue tracker chứa nhiều Issues

Một Issue chỉ mang một Triage role tại một thời điểm

Những điểm mơ hồ đã được xử lý
"backlog" trước đây được dùng để chỉ cả công cụ lưu trữ issues và khối lượng công việc bên trong nó — đã được giải quyết: công cụ gọi là Issue tracker; "backlog" không còn được dùng như một thuật ngữ miền nữa.

"backlog backend" / "backlog manager" — đã được xử lý: gộp lại thành Issue tracker.