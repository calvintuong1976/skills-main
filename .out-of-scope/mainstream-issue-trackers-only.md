# Issue tracker integrations are limited to mainstream tools

`setup-matt-pocock-skills` only offers first-class support for **mainstream** issue trackers. Requests to add support for niche, new, or single-vendor experimental trackers are out of scope.

## Why this is out of scope

Every issue-tracker backend hard-codes a CLI shape into the skills (commands, flags, output parsing). Each new backend is permanent maintenance surface — it has to keep working as the tool's CLI evolves, and it has to keep being tested against `/to-prd`, `/to-issues`, `/triage`, and friends. That cost is only worth paying for trackers a meaningful fraction of users actually have.

"Mainstream" is a judgment call, not a numeric bar:

- GitHub, GitLab, and Backlog.md are the kind of tools we'd consider mainstream — broadly known, widely used, well past the experimental phase.
- A brand-new agent-focused tool with a few hundred GitHub stars is not, no matter how interesting the design.

Stars, age, and download counts are useful signals when making the call but none of them is the rule. The rule is: would a typical engineer recognise this tool and have plausibly chosen it for their team?

The escape hatches for non-mainstream trackers already exist:

- `local markdown` for lightweight in-repo tracking.
- `other/custom` for users who want to wire something up themselves.

Neither requires the core skills to know about the specific tool.

## Prior requests

- #99 — "Add dex as an issue tracker backend" (dex was ~3 months old and ~300 stars at the time of the request)

------------------------oo0oo--------------------------------
Tích hợp issue tracker chỉ giới hạn ở các công cụ phổ biến
setup-matt-pocock-skills chỉ hỗ trợ trực tiếp cho các issue tracker phổ biến. Các yêu cầu thêm hỗ trợ cho những tracker ít người dùng, mới ra mắt, hoặc thử nghiệm từ một nhà cung cấp duy nhất đều nằm ngoài phạm vi.

Vì sao nằm ngoài phạm vi
Mỗi backend của issue tracker đều hard-code một dạng CLI vào kỹ năng (lệnh, flag, cách phân tích output). Mỗi backend mới sẽ trở thành một bề mặt bảo trì lâu dài — phải đảm bảo hoạt động khi CLI của công cụ thay đổi, và phải liên tục được kiểm thử với /to-prd, /to-issues, /triage, và các kỹ năng liên quan. Chi phí này chỉ đáng bỏ ra cho những tracker mà một phần đáng kể người dùng thực sự sử dụng.

“Phổ biến” là một đánh giá chủ quan, không phải một ngưỡng số liệu:

GitHub, GitLab, và Backlog.md là những công cụ được coi là phổ biến — được biết đến rộng rãi, sử dụng nhiều, và đã vượt qua giai đoạn thử nghiệm.

Một công cụ mới tập trung vào agent với vài trăm sao trên GitHub thì không, dù thiết kế có thú vị đến đâu.

Số lượng sao, tuổi đời, và lượt tải xuống là tín hiệu hữu ích khi đánh giá, nhưng không phải là quy tắc. Quy tắc là: liệu một kỹ sư điển hình có nhận ra công cụ này và có khả năng chọn nó cho nhóm của họ hay không.

Các “lối thoát” cho tracker không phổ biến đã tồn tại:

local markdown cho việc theo dõi nhẹ trong repo.

other/custom cho người dùng muốn tự kết nối công cụ của họ.

Cả hai đều không yêu cầu các kỹ năng cốt lõi phải biết về công cụ cụ thể.

Các yêu cầu trước đây
#99 — “Thêm dex làm backend issue tracker” (dex lúc đó mới ~3 tháng tuổi và có ~300 sao).

Bạn có muốn mình làm thêm một bản tóm tắt ngắn gọn dạng bảng để dễ phân biệt giữa tracker “phổ biến” và “không phổ biến” không?