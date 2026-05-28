# Hard limits on the number of questions during grilling

The `/grill-me` skill (and grilling sessions inside other skills) does not enforce a maximum number of questions. Requests to add a configurable cap or hard ceiling are out of scope.

## Why this is out of scope

Grilling is intentionally open-ended. The point is to keep digging until each branch of the decision tree is resolved — some plans need three questions, some need fifty. A fixed cap would either cut off useful exploration on hard problems or feel arbitrary on easy ones.

If a session feels too long, the right escape hatches already exist:

- The user can stop the session at any time and accept the current state of the plan.
- The user can tell the model to wrap up, summarise, and move on — natural-language steering is the intended control surface, not a numeric limit.

Adding a hard cap would also conflate two different failure modes: a model that asks too many questions because the plan is genuinely under-specified (working as intended) vs. a model that asks redundant or low-value questions (a prompt-quality issue, not a quantity issue). The fix for the latter belongs in the skill prompt, not in a counter.

## Prior requests

- #44 — "Codex just asked me 200 questions"

------------------------oo0oo--------------------------------
Giới hạn cứng về số lượng câu hỏi trong phiên grill
Kỹ năng /grill-me (và các phiên grill bên trong những kỹ năng khác) không áp dụng giới hạn tối đa số lượng câu hỏi. Các yêu cầu thêm tùy chọn cấu hình hoặc đặt trần cứng nằm ngoài phạm vi.

Vì sao nằm ngoài phạm vi
Grill được thiết kế cố ý để mở. Mục tiêu là tiếp tục đào sâu cho đến khi mỗi nhánh trong cây quyết định được giải quyết — có kế hoạch chỉ cần 3 câu hỏi, có kế hoạch cần đến 50. Một giới hạn cố định sẽ hoặc cắt ngang việc khám phá hữu ích ở vấn đề khó, hoặc trở nên tùy tiện ở vấn đề dễ.

Nếu một phiên cảm thấy quá dài, các “lối thoát” phù hợp đã tồn tại:

Người dùng có thể dừng phiên bất cứ lúc nào và chấp nhận trạng thái hiện tại của kế hoạch.

Người dùng có thể yêu cầu mô hình kết thúc, tóm tắt, và chuyển sang bước tiếp theo — điều khiển bằng ngôn ngữ tự nhiên mới là cách kiểm soát đúng, không phải giới hạn số lượng.

Thêm một giới hạn cứng cũng sẽ làm lẫn lộn hai lỗi khác nhau:

Mô hình hỏi quá nhiều vì kế hoạch thực sự chưa đủ chi tiết (đúng như thiết kế).

Mô hình hỏi thừa hoặc câu hỏi giá trị thấp (vấn đề chất lượng prompt, không phải số lượng).
Giải pháp cho trường hợp thứ hai nằm trong prompt của kỹ năng, không phải bộ đếm.

Các yêu cầu trước đây
#44 — “Codex vừa hỏi tôi 200 câu hỏi”