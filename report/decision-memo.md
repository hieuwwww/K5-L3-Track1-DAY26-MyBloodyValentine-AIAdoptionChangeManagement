# Memo Quyết Định · K5 · L3 · Track 1 · Day26

> **Quyết định:** **SỬA (Đề xuất có điều kiện — chưa mở rộng áp dụng đại trà vì hiện chưa đủ dữ liệu đo thực tế)**

---

## 1. Triệu chứng và nguyên nhân

- **Phạm vi bị ảnh hưởng:** Nhóm **Thành viên phát triển (Developers)** sử dụng **GitHub Copilot** (Code Completion & Copilot Chat) trên 3 quy trình cốt lõi: `W1` (sinh code tính năng theo spec), `W2` (viết unit test) và `W3` (sửa PR theo phản hồi review).
- **Triệu chứng quan sát được:** Dù đã bật và sử dụng Copilot ở `W1` và `W2`, tại bước review PR (`W3`), Reviewer vẫn phải yêu cầu chỉnh sửa nhiều vòng hoặc Developer phải viết lại thủ công vì code gợi ý lệch quy ước/kiến trúc repo và unit test thiên về happy path hoặc mock quá mức.
- **Nguyên nhân gốc đang xử lý *(giả thuyết chờ kiểm chứng)*:**
  - `A1`: Thiếu ngữ cảnh chuẩn và thiếu bước kiểm chứng đầu ra trước khi mở PR ở `W1`/`W2`, khiến lỗi dồn sang `W3`.
  - `A2`: Chưa phân định ranh giới việc người giữ lại vs việc giao AI nháp và chưa có vòng tổng hợp lỗi lặp từ `W3`.

## 2. Bằng chứng và framework đã dùng

- **Tình trạng bằng chứng:** Hiện tại các chỉ số định lượng (`M1`, `M2`, `M3`) đang ở trạng thái **`Chưa đo`** theo quy chuẩn đơn vị 1 PR hợp lệ. Nhóm không dùng số ước lượng hay số giả làm kết quả đo; thay vào đó thiết kế phép đo trên `n = 10` PR hợp lệ gần nhất (ẩn danh tác giả) để kiểm chứng nguyên nhân `A1`, `A2` và loại trừ giả thuyết thay thế (lỗi do spec đầu vào mơ hồ).
- **Framework áp dụng:**
  - **Phân tầng Mollick (`Just Me / Delegated / Automated`):** Giúp tách rõ phần người bắt buộc giữ (`Just Me`: chốt thiết kế, liệt kê tối thiểu 3 edge case trước khi viết test, duyệt PR cuối, tự code module bảo mật) khỏi phần giao AI nháp (`Delegated`: sinh code khung và unit test theo danh sách biên đã chốt).
  - **Chuỗi kiểm soát tin cậy (Trước / Trong / Sau):** Giúp bổ sung 3 điểm chặn trực tiếp (kiểm tra cấu hình loại trừ secret trước khi prompt, **PR Self-Check** trước khi mở `W3`, gắn nhãn `ai-rework` sau review).

## 3. Can thiệp chính

Khớp **Khối A** trong [Dashboard Hành Động v2](dashboard-v2.md):
- **Xử lý `A1`:** Tại cuối `W1`/`W2` (trước khi chuyển sang `W3`), bắt buộc Developer hoàn thành **PR Self-Check** (đối chiếu code với spec, xác nhận danh sách edge case đã được unit test kiểm tra thật). Reviewer chỉ nhận PR khi CI xanh và Self-Check đã điền đủ; SLA phản hồi 24 giờ làm việc.
- **Xử lý `A2`:** Spec Owner / Tech Lead ban hành quy chuẩn ngữ cảnh repo, danh mục module nhạy cảm cấm giao AI viết trọn (`Just Me`), và cơ chế gắn nhãn `ai-rework` tại `W3` để tổng hợp lỗi lặp hàng tuần.
- **Đường lui an toàn:** Khi Copilot lặp sai ≥ 2 lần cho cùng một hàm hoặc đụng module bảo mật/xác thực, Developer ngắt gợi ý AI và chuyển sang viết thủ công hoàn toàn.

## 4. Quyết định và căn cứ

- **Đối chiếu chỉ số Khối B:** Cả chỉ số cấp sản phẩm (`M1`: tỷ lệ PR đạt review ngay vòng đầu, target `≥ 75%`, ngưỡng xấu `< 50%`) và cấp workflow (`M2`: tỷ lệ PR rework `≥ 2` vòng, target `≤ 25%`, ngưỡng xấu `> 45%`; `M3`: thời gian trung vị mở–approve PR, target giảm `≥ 20%`) đều đang **`Chưa đo`**.
- **Vì sao chọn `SỬA` (đề xuất có điều kiện):** Chưa có bằng chứng đo lường cho thấy việc dùng Copilot hiện tại đạt ngưỡng chất lượng (`M1 ≥ 75%`, `M2 ≤ 25%`), trong khi quy trình hiện tại thiếu điểm chặn trước `W3`. Do đó nhóm **không kết luận mở rộng**, mà ưu tiên sửa quy trình theo luồng TO-BE và đo kiểm chứng trước.
- **Quy tắc khi chỉ số trái chiều hoặc có rủi ro:** Chất lượng và tin cậy (`M1`, `M2`) luôn ưu tiên cao hơn tốc độ (`M3`). Nếu xảy ra sự cố đưa dữ liệu nhạy cảm/secret vào prompt hoặc `M1 < 40%` trong 2 tuần liên tiếp dù đã sửa, kích hoạt nhánh **DỪNG** ngay tại module liên quan và quay về quy trình thủ công.

## 5. Việc tiếp theo

| Việc cần làm | Người thực hiện | Hạn hoàn thành | Cách kiểm tra lại | Điều kiện đổi quyết định |
|---|---|---|---|---|
| Đo baseline `M1`, `M2`, `M3` trên `n = 10` PR hợp lệ gần nhất (ẩn danh) | Nguyễn Xuân Hùng (`M1`, `M2`) & Bùi Quang Hiếu (`M3`) | Ngày 7 (chặng 0–30 ngày) | Đối chiếu bảng thống kê PR và log comment review trong nhóm | Có số baseline để phân biệt lỗi do spec vs lỗi do dùng Copilot |
| Rà cấu hình loại trừ `.env`/file nhạy cảm & tạo mẫu **PR Self-Check** trong repo | Bùi Quang Hiếu | Ngày 10 (chặng 0–30 ngày) | Kiểm tra mẫu mô tả PR mới và `.gitignore` trên nhánh chính | Hoàn tất điều kiện nền để bắt đầu pilot luồng TO-BE |
| Chạy pilot luồng TO-BE và tổng hợp nhãn `ai-rework` sau 4 tuần | Hiếu & Hùng (cùng Reviewer) | Mốc ngày 30 & ngày 60 | So sánh `M1`, `M2`, `M3` trước–sau cùng quy tắc vào/ra | Chuyển sang **Tiếp tục/Mở rộng** nếu `M1 ≥ 75%`, `M2 ≤ 25%`, `M3` không xấu đi; ngược lại giữ **Sửa** hoặc **Dừng** |

---

## Ghi nhận sử dụng AI (theo [RULES.md](../RULES.md))

- **Đã dùng vào việc gì:** Dùng trợ lý AI để rà soát yêu cầu theo [RUBRIC.md](../RUBRIC.md), chuẩn hóa cấu trúc bảng biểu Khối A/B, thiết kế luồng AS-IS/TO-BE và viết nháp Dashboard/Memo theo tình huống phát triển phần mềm dùng GitHub Copilot.
- **Đã giữ hoặc sửa gì:** Không sử dụng bất kỳ số đo, log hay phỏng vấn giả nào do AI sinh ra; giữ nguyên trạng thái `Chưa đo` và `Giả thuyết chờ kiểm chứng` cho các phần nhóm chưa trực tiếp đo lường.
- **Kiểm lại bằng cách nào:** Thành viên nhóm kiểm tra lại toàn bộ liên kết giữa phạm vi (`W1`–`W3`), nguyên nhân (`A1`–`A2`), chỉ số (`M1`–`M3`), luật quyết định và tính thống nhất giữa `dashboard-v2.md`, `decision-memo.md`, `TEAM.md` trước khi nộp.
