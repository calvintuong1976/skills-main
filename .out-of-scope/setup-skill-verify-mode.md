# Verify/Check Mode for `setup-matt-pocock-skills`

This project will not add a dedicated verify/check mode (or a separate verify skill) for `setup-matt-pocock-skills`.

## Why this is out of scope

A second skill — or a `--verify` flag — for checking whether `docs/agents/*.md` artifacts still match the seed-template schema would duplicate work the existing setup skill already handles in conversation.

The intended workflow is: **run `/setup-matt-pocock-skills` and tell it to verify your current setup.** The skill is prompt-driven, so the maintainer can scope it to a verification pass ("don't rewrite anything, just check my existing files against the current seed templates and report drift") without needing a separate code path. Adding a flag or a sibling skill would split the surface area of a feature that's already expressible through the natural-language entry point.

Keeping configuration management to a single skill also avoids the maintenance cost of two skills drifting from each other when seed templates evolve.

## Prior requests

- #106 — Feature request: verify/check mode for setup-matt-pocock-skills

-------------------------oo0oo------------------------------
Chế độ xác minh/kiểm tra cho setup-matt-pocock-skills
Dự án này sẽ không thêm chế độ xác minh/kiểm tra riêng (hoặc kỹ năng xác minh riêng biệt) cho setup-matt-pocock-skills.

Vì sao nằm ngoài phạm vi
Một kỹ năng thứ hai — hoặc một flag --verify — để kiểm tra xem các tệp tạo tác trong docs/agents/*.md có còn khớp với schema mẫu gốc hay không sẽ trùng lặp công việc mà kỹ năng setup hiện tại đã xử lý trong cuộc hội thoại.

Quy trình làm việc dự kiến là: chạy /setup-matt-pocock-skills và yêu cầu nó xác minh thiết lập hiện tại của bạn. Kỹ năng này được điều khiển bằng prompt, nên người duy trì có thể giới hạn nó ở chế độ xác minh (“đừng viết lại gì cả, chỉ kiểm tra các tệp hiện tại của tôi so với seed template và báo cáo sự sai lệch”) mà không cần một nhánh code riêng. Thêm một flag hoặc kỹ năng song song sẽ chia nhỏ bề mặt của một tính năng vốn đã có thể biểu đạt qua điểm vào ngôn ngữ tự nhiên.

Giữ việc quản lý cấu hình trong một kỹ năng duy nhất cũng tránh được chi phí bảo trì khi hai kỹ năng bị lệch nhau lúc seed template thay đổi.

Các yêu cầu trước đây
#106 — Yêu cầu tính năng: chế độ xác minh/kiểm tra cho setup-matt-pocock-skills

Quy trình sử dụng /setup-matt-pocock-skills
Code
Bắt đầu
   │
   ▼
Chạy lệnh /setup-matt-pocock-skills
   │
   ├──► Thiết lập mới
   │       - Chọn issue tracker (GitHub, Linear, local)
   │       - Định nghĩa nhãn triage
   │       - Chọn nơi lưu tài liệu
   │       - Hoàn tất cấu hình repo
   │
   └──► Xác minh thiết lập hiện tại
           - Yêu cầu skill kiểm tra file hiện có
           - So sánh với seed template
           - Báo cáo sự sai lệch (drift)
           - Không ghi đè, chỉ kiểm tra

