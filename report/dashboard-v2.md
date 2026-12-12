# Dashboard Hành Động v2 · K5 · L3 · Track 1 · Day26

> **Nhóm thực hiện:** MyBloodyValentine (Bùi Quang Hiếu – `2A202603639`, Nguyễn Xuân Hùng – `2A202603599`)
> **Trạng thái dữ liệu:** Bản thiết kế can thiệp & đo lường theo tình huống nhóm phát triển phần mềm dùng **GitHub Copilot**. Các số đo thực tế và phỏng vấn chưa thực hiện được đánh dấu rõ **`Chưa đo`** / **`Giả thuyết chờ kiểm chứng`** kèm kế hoạch thu thập cụ thể (không sử dụng số liệu ước lượng hoặc dữ liệu giả).

---

## 1. Khóa phạm vi (`P1` · `P2`)

| Hạng mục | Chi tiết phạm vi |
|---|---|
| **Công cụ AI & chức năng** | **GitHub Copilot** (Code Completion & Copilot Chat trong IDE) |
| **Nhóm người dùng chính** | **Thành viên phát triển (Developers)** trong nhóm phát triển phần mềm (người trực tiếp viết code và unit test cho Pull Request) |
| **Các vai trò liên quan khác** | - **Người quyết định (Tech Lead / Maintainer):** phê duyệt và merge PR vào nhánh chính<br>- **Người chịu trách nhiệm dữ liệu/tài liệu (Spec Owner):** quản lý tài liệu đặc tả, quy ước repo và quy tắc bỏ qua file nhạy cảm<br>- **Người nhận ca chuyển cấp (Reviewer / QA):** xử lý các PR có lỗi lặp lại hoặc liên quan module nhạy cảm |
| **Mục tiêu công việc** | Tạo code tính năng và unit test bám sát đặc tả (spec), vượt qua kiểm tra tự động (CI/lint/test) và review để merge an toàn vào nhánh chính; một ca được tính là **xong** khi PR vượt qua CI và được Reviewer phê duyệt merge. |
| **Đơn vị quan sát (1 ca)** | **1 Pull Request (PR)** thuộc phạm vi `W1`–`W3` có sử dụng GitHub Copilot trong quá trình thực hiện. |
| **Quy tắc đưa vào / loại ra** | - **Đưa vào:** PR phát triển tính năng hoặc sửa lỗi logic thuộc `W1`–`W3`.<br>- **Loại ra:** PR chỉ sửa tài liệu/Markdown, cập nhật phiên bản thư viện đơn lẻ; PR mở trùng hoặc đóng không phát triển tiếp (không tính 2 lần).<br>- **Ca ngoại lệ:** PR khẩn cấp (hotfix) hoặc PR đụng module bảo mật/xác thực/thanh toán được tách dòng theo dõi riêng để không bị hòa lẫn vào giá trị trung bình. |

### Danh sách Workflow trong phạm vi (`W1`–`W3`)

| Mã & Tên (`W#`) | Điểm bắt đầu | Đầu vào & nguồn được phép | Các bước chính hiện tại (AI ở đâu?) | Đầu ra & điểm kết thúc | Ngoài phạm vi |
|---|---|---|---|---|---|
| `W1` · **Sinh code tính năng theo đặc tả** | Task/Issue được gán cho Developer | Spec của task, schema/API và cấu trúc code trong repo *(cấm đưa file `.env`, API key hoặc dữ liệu người dùng thật vào prompt)* | 1. Đọc spec → 2. Dùng **Copilot** gợi ý/sinh đoạn code → 3. Chạy thử cục bộ → 4. Mở PR | Code tính năng trên nhánh PR chạy được và khớp đặc tả; xong khi Reviewer approve & merge | Thiết kế lại kiến trúc hệ thống, cấu hình hạ tầng/CI-CD |
| `W2` · **Viết unit test cho code mới** | Code tính năng ở `W1` có bản nháp chạy được | Hàm/module ở `W1` và danh sách điều kiện biên (edge cases) từ spec | 1. Dùng **Copilot Chat** sinh bộ unit test → 2. Chạy test runner → 3. Sửa lỗi cú pháp nếu có → 4. Đẩy lên cùng PR | Bộ unit test chạy xanh, phủ đúng ca biên; xong khi CI pass và Reviewer xác nhận test có giá trị kiểm lỗi | E2E test toàn hệ thống, load/performance test |
| `W3` · **Sửa PR theo phản hồi review** | Reviewer để lại comment yêu cầu chỉnh sửa trên PR | Diff PR hiện tại và danh sách comment của Reviewer | 1. Đọc comment → 2. Dùng **Copilot** gợi ý bản sửa → 3. Push commit mới → 4. Yêu cầu review lại | Mọi comment được xử lý triệt để, không phát sinh lỗi hồi quy; xong khi PR được approve | Yêu cầu thay đổi nghiệp vụ ngoài spec ban đầu (chuyển lại Spec Owner) |

### Triệu chứng quan sát được (`P2`)

- **Mô tả triệu chứng:** Trong quá trình làm `W1` và `W2`, Developer đã bật và nhận gợi ý từ **GitHub Copilot**, nhưng khi chuyển sang bước **review PR (`W3`)**, Reviewer vẫn thường xuyên phải yêu cầu sửa lại hoặc Developer phải viết lại thủ công do code sinh ra lệch quy ước/kiến trúc repo và unit test thiên về kiểm tra trường hợp chuẩn (happy path) hoặc mock quá mức khiến lỗi logic không bị chặn trước khi mở PR.
- **Tình trạng đo hiện tại:** `Chưa đo` tỷ lệ PR bị trả lại và thời gian sửa trung vị trên mẫu chuẩn hóa (kế hoạch đo `n = 10` PR gần nhất được thiết lập tại Khối B).

---

## 2. Chẩn đoán năm vùng (`C1`)

| Vùng | Tín hiệu đã thấy / Bối cảnh hiện tại | Điều chưa biết | Trạng thái | Cách thu thập bổ sung |
|---|---|---|---|---|
| **Sẵn sàng** | Repo chưa có file hướng dẫn ngữ cảnh chuẩn cho Copilot và chưa có checklist bắt buộc riêng cho code/test có AI hỗ trợ | Tỷ lệ thành viên đã cấu hình loại trừ file nhạy cảm (`.env`, config nội bộ) khỏi Copilot | `Chưa đủ dữ liệu` | Kiểm tra cấu hình IDE/repo của nhóm và rà quy định bảo mật dữ liệu đầu vào |
| **Workflow** | Copilot được chèn tự do ở `W1`/`W2` trước khi chốt thiết kế/edge case, đẩy chi phí kiểm tra và sửa sai sang khâu review `W3` | Số bước làm lại (rework) trung bình trên mỗi PR và bước nào tốn nhiều thời gian sửa nhất | `Có tín hiệu` *(cần đo kiểm chứng)* | Theo dõi tuần tự 10 PR từ lúc mở đến lúc merge theo đơn vị quan sát |
| **Con người** | Có biểu hiện nhận nhanh gợi ý hoặc bỏ qua gợi ý khi kết quả dài/phức tạp, nhưng chưa xác định rõ do thiếu kỹ năng viết prompt hay không tin kết quả | Lý do cụ thể khiến Developer chấp nhận hoặc bỏ qua gợi ý của Copilot ở `W1`/`W2` | `Chưa đủ dữ liệu` | Phỏng vấn nhanh các Developer (ẩn danh theo vai trò) về thói quen kiểm tra trước khi tạo PR |
| **Tin cậy** | Thiếu lớp kiểm chứng chất lượng bắt buộc giữa lúc Copilot sinh code/test và lúc mở PR; lỗi lặp lại không được ghi nhận có hệ thống | Tỷ lệ lỗi bị bỏ lọt qua test tự tạo ở `W2` và các dạng lỗi Copilot hay lặp lại nhất | `Có tín hiệu` *(cần đo kiểm chứng)* | Gắn nhãn phân loại comment review trên 10 PR mẫu (lỗi logic/spec, lỗi kiến trúc, test thiếu biên) |
| **Đo lường** | Mới dừng ở nhận biết có bật/dùng Copilot, chưa tách riêng đầu ra AI thô với đầu ra đã được Developer kiểm tra; chưa có baseline | Baseline tỷ lệ PR pass review lần đầu và thời gian vòng đời PR trước can thiệp | `Chưa đủ dữ liệu` | Thiết lập bảng đo `M1`–`M3` trong Khối B trên `n = 10` PR |

---

## 3. Nguyên nhân gốc, Bằng chứng & Framework (`C2` · `C3`)

### 3.1. Nguyên nhân gốc (`A1`, `A2` — Giả thuyết chờ kiểm chứng bằng số đo)

- **`A1` *(Giả thuyết chính)* — Thiếu context chuẩn và thiếu bước kiểm chứng trước khi mở PR ở `W1`/`W2`:**
  - **Cơ chế gây ra triệu chứng:** Khi Developer gọi Copilot sinh code (`W1`) hoặc unit test (`W2`) mà chưa tự chốt ranh giới hàm/edge case và chưa đối chiếu quy ước repo, AI tạo ra code trông hợp lý về cú pháp nhưng sai ngữ cảnh dự án hoặc test bỏ sót nhánh lỗi; lỗi không được chặn ở IDE nên dồn toàn bộ sang bước review `W3`.
  - **Bằng chứng & trạng thái:** `Chưa đo` trên mẫu chuẩn hóa *(mới có quan sát định tính về việc phát sinh vòng sửa ở `W3`)*.
  - **Kế hoạch kiểm chứng bắt buộc:** Rà lịch sử `n = 10` PR gần nhất (ẩn danh người tạo), ghi số vòng review (`review rounds`) và phân loại comment lỗi thuộc `W1` (lệch spec/kiến trúc) hay `W2` (test thiếu biên/mock sai); hỏi nhanh Developer của từng PR.
  - **Giả thuyết thay thế cần loại trừ:** Tỷ lệ sửa ở `W3` cao có thể bắt nguồn từ tài liệu spec đầu vào ở `W1` vốn thiếu rõ ràng ngay từ đầu (cần tách riêng comment "spec thay đổi/mơ hồ" khỏi comment "code/test AI sai").

- **`A2` *(Giả thuyết phụ)* — Thiếu phân định mức độ giao việc Người–AI và thiếu vòng phản hồi lỗi lặp:**
  - **Cơ chế gây ra triệu chứng:** Mọi phần việc (từ thiết kế luồng, viết logic chính đến viết test) đều giao lẫn lộn cho Copilot ở chế độ gợi ý tự do; đồng thời các lỗi lặp lại khi dùng AI không được tổng hợp lại vào quy tắc chung của repo nên từng thành viên lặp lại cùng một lỗi.
  - **Bằng chứng & trạng thái:** `Chưa đo` *(chưa có log ghi nhận lỗi lặp theo nhóm)*.
  - **Kế hoạch kiểm chứng bắt buộc:** Kiểm tra sự hiện diện của bộ quy ước repo/checklist PR và phỏng vấn nhanh thành viên về cách xử lý khi gặp gợi ý sai lặp lại.

### 3.2. Framework phân tích đã chọn (`C3`)

| Framework chọn dùng | Lý do chọn (gắn câu hỏi cần giải) | Kết quả áp dụng & thay đổi trực tiếp tới thiết kế |
|---|---|---|
| **Phân tầng Mollick (`Just Me / Delegated / Automated`)** | Trả lời câu hỏi ở vùng Workflow/Con người: bước nào Developer phải giữ lại trước khi dùng AI, bước nào giao AI nháp | Buộc tách quy trình `W1`/`W2`: **(1) `Just Me`:** chốt thiết kế giao diện hàm, luồng dữ liệu, danh sách edge case và duyệt PR cuối; **(2) `Delegated`:** Copilot sinh code khung và unit test dựa trên danh sách edge case đã chốt, Developer bắt buộc kiểm từng nhánh; **(3) `Automated`:** chỉ áp dụng cho lint/format/autocomplete cú pháp rủi ro thấp có CI chặn. |
| **Chuỗi kiểm soát tin cậy (Trước / Trong / Sau đầu ra AI)** | Trả lời câu hỏi ở vùng Tin cậy: vì sao lỗi không được chặn trước khi sang `W3` | Thiết kế 3 điểm chặn bắt buộc trong `TO-BE`: **Trước AI** (lọc dữ liệu nhạy cảm + nạp context/quy ước repo), **Khi có đầu ra AI** (checklist tự kiểm + xác minh test fail trước khi pass / kiểm edge case), **Sau đầu ra** (gắn nhãn lỗi lặp tại `W3` để cập nhật rule hoặc ngắt gợi ý AI ở module rủi ro cao). |

---

## 4. Khối A · Chẩn đoán – Can thiệp (`T1` · `D1`)

| Mã (`A#`) | Triệu chứng, Vùng & Workflow (`W#`) | Bằng chứng & Nguyên nhân gốc | Framework & Lý do chọn | Can thiệp chính (bước, người phụ trách, dấu hiệu hoàn thành) | Chỉ số liên kết (`M#`) |
|---|---|---|---|---|---|
| `A1` | Code/test có Copilot hỗ trợ phải sửa nhiều vòng ở khâu review PR · Vùng: **Workflow, Tin cậy** · `W1`, `W2`, `W3` | **Trạng thái:** `Chưa đo` *(cần lấy mẫu `n = 10` PR)*.<br>**Giả thuyết gốc `A1`:** Thiếu context chuẩn và thiếu bước kiểm chứng trước khi mở PR khiến code lệch quy ước và test thiếu edge case dồn sang `W3`. | **Mollick + Chuỗi kiểm soát tin cậy:** Tách bước `Just Me` (chốt spec/edge case) trước bước `Delegated` (AI sinh nháp) và thêm cổng tự kiểm trước khi mở PR. | **Thay đổi tại bước:** Đầu `W1`, giữa `W2` và cổng trước `W3`.<br>**Hành động:** (1) Bắt buộc Developer liệt kê nhanh kiến trúc/edge case trước khi prompt; (2) Áp dụng **PR Self-Check** (kiểm tra logic, edge case test, không có mock giả) trước khi gán Reviewer.<br>**Người phụ trách:** Developer mở PR (thực hiện), Tech Lead/Reviewer (duyệt).<br>**Hoàn thành khi:** 100% PR mở mới điền đủ mục Self-Check trong mô tả PR. | `M1`, `M2`, `M3` |
| `A2` | Lỗi gợi ý AI tái diễn qua nhiều PR, không rõ phần việc cấm/hạn chế giao AI · Vùng: **Sẵn sàng, Đo lường** · `W1`, `W2` | **Trạng thái:** `Chưa đo` *(chưa có log lỗi lặp)*.<br>**Giả thuyết gốc `A2`:** Chưa phân vùng rủi ro giao việc Người–AI và chưa có vòng cập nhật lỗi lặp vào quy chuẩn repo. | **Mollick + Chuỗi kiểm soát tin cậy:** Cần ranh giới `Just Me` cho tác vụ nhạy cảm và vòng phản hồi sau QA (`W3`) quay lại quy chuẩn đầu vào. | **Thay đổi tại bước:** Chuẩn bị trước `W1` và sau review `W3`.<br>**Hành động:** (1) Ban hành file quy chuẩn ngữ cảnh repo + danh mục module cấm giao AI viết trọn (`Just Me` hoàn toàn); (2) Reviewer gắn tag `ai-rework` khi gặp lỗi do gợi ý AI để cập nhật quy chuẩn hàng tuần.<br>**Người phụ trách:** Spec Owner / Tech Lead.<br>**Hoàn thành khi:** Có tài liệu quy chuẩn trong repo và quy trình gắn nhãn lỗi ở `W3`. | `M1`, `M2` |

---

## 5. Thiết kế Workflow AS-IS / TO-BE & Kiểm soát (`T1` · `T2`)

### 5.1. So sánh AS-IS và TO-BE (giữ cùng điểm đầu/cuối để đo trước–sau)

| Mục so sánh | AS-IS (Trước can thiệp) | TO-BE (Sau can thiệp) |
|---|---|---|
| **Điểm bắt đầu & kết thúc** | **Bắt đầu:** Task được gán ở `W1`.<br>**Kết thúc:** PR pass CI và được Reviewer approve merge sau `W3`. | **Giữ nguyên** điểm bắt đầu và kết thúc để đảm bảo so sánh trước–sau cùng đơn vị 1 PR. |
| **Từng bước & Ranh giới Người–AI** | **1. (`W1`)** Dev đọc spec → gọi Copilot sinh code tự do → mở PR.<br>**2. (`W2`)** Dùng Copilot Chat sinh unit test → chạy xanh → đẩy lên PR.<br>**3. (`W3`)** Reviewer phát hiện lệch quy ước/thiếu edge case → Dev dùng Copilot sửa nhiều vòng. | **1. (`W1` – `Just Me`)** Dev tự kiểm điều kiện đầu vào, chốt hướng thiết kế theo quy chuẩn repo; module nhạy cảm tự viết.<br>**2. (`W1` – `Delegated`)** Copilot sinh khung code theo ngữ cảnh repo → Dev rà từng dòng & chạy cục bộ.<br>**3. (`W2` – `Just Me` → `Delegated`)** Dev liệt kê tối thiểu 3 edge case từ spec → Copilot sinh test theo danh sách đó → Dev kiểm tra test thực sự bắt được lỗi.<br>**4. (Cổng trước `W3` – `Just Me`)** Dev tick **PR Self-Check** trước khi request review.<br>**5. (`W3` – `Just Me` kiểm soát)** Reviewer kiểm theo spec + gắn nhãn `ai-rework` nếu lỗi lặp từ AI. |
| **Bàn giao (`W1`/`W2` → `W3`)** | Dev đẩy code lên và gắn tên Reviewer, không có danh sách biên đã kiểm hay ghi chú phạm vi AI hỗ trợ. | **Trigger:** CI (lint + unit test) xanh và điền đủ PR Self-Check.<br>**Người chuyển → Người nhận:** Developer → Reviewer.<br>**Thông tin tối thiểu:** Link spec, phạm vi code/test có AI hỗ trợ, danh sách edge case đã tự kiểm.<br>**SLA phản hồi:** Reviewer phản hồi trong 24 giờ làm việc.<br>**Quá hạn:** Nếu quá 24 giờ chưa review, Tech Lead điều phối Reviewer dự phòng. |
| **Đường lui (Fallback)** | Khi Copilot gợi ý sai nhiều lần, Dev tự sửa mò hoặc vẫn mở PR nhờ Reviewer sửa hộ. | **1. Thiếu context / Copilot lặp sai ≥ 2 lần ở cùng hàm:** Ngắt dùng gợi ý AI cho hàm đó, chuyển sang viết thủ công (`Just Me`) và ghi chú vào lỗi lặp.<br>**2. Module bảo mật/xác thực hoặc mất quyền công cụ:** Thực hiện 100% thủ công theo luồng chuẩn, không phụ thuộc Copilot.<br>**3. AI gợi ý code chứa mẫu không an toàn:** Chặn ở CI/Self-Check, chuyển cấp ngay cho Tech Lead trước khi merge. |

*(Cả 3 workflow `W1`, `W2`, `W3` đều được điều chỉnh đồng bộ trong cùng một luồng PR trên vì đầu ra của `W1` và `W2` hội tụ trực tiếp tại cổng review `W3`.)*

### 5.2. Kiểm soát tin cậy ở 3 thời điểm (`T2`)

| Thời điểm | Cơ chế kiểm soát | Người chịu trách nhiệm | Dấu hiệu theo dõi | Hành động khi vi phạm / lỗi lặp |
|---|---|---|---|---|
| **Trước khi AI xử lý** | Kiểm tra `.gitignore` & cấu hình loại trừ file `.env`/secret/dữ liệu người dùng khỏi Copilot; chuẩn hóa quy ước kiến trúc repo; chặn dùng Copilot ở module bảo mật/xác thực | Spec Owner & Developer | Tỷ lệ repo/IDE tuân thủ cấu hình loại trừ và tài liệu quy ước cập nhật theo phiên bản | Nếu phát hiện phạm vi nhạy cảm hoặc thiếu spec rõ ràng → dừng gọi AI, yêu cầu Spec Owner làm rõ trước khi code |
| **Khi có đầu ra AI** | Bắt buộc Developer đọc hiểu từng dòng code AI sinh, chạy kiểm tra đối chiếu với danh sách edge case đã chốt (không chấp nhận test chỉ mock toàn bộ), hoàn thành **PR Self-Check** | Developer mở PR | 100% PR có PR Self-Check; tách riêng kết quả kiểm tra thô vs sau khi Dev tự sửa | Nếu code/test nghe hợp lý nhưng không truy được căn cứ từ spec → từ chối giữ lại, viết lại thủ công hoặc hỏi lại Spec Owner |
| **Sau khi dùng đầu ra** | Reviewer kiểm tra chéo theo spec, gắn nhãn `ai-rework` cho các lỗi phát sinh từ gợi ý AI; cuối tuần tổng hợp lỗi lặp để cập nhật quy chuẩn repo | Reviewer & Tech Lead | Số lượng nhãn `ai-rework` theo tuần và số lỗi lặp lại cùng một dạng | Nếu một dạng lỗi AI lặp lại ≥ 2 lần/tuần → cập nhật luật cấm/quy ước repo hoặc tắt bước sinh tự động cho phần việc tương ứng |

---

## 6. Lộ trình 30–60–90 ngày (`T3`)

*(Lộ trình triển khai đề xuất trong bối cảnh nhóm phát triển dự án, không phải hạn nộp lab.)*

| Chặng | Trọng tâm | Việc phải xong | Người phụ trách | Dữ liệu cần xem | Điều kiện qua mốc | Việc làm nếu không qua |
|---|---|---|---|---|---|---|
| **0–30 ngày** | Khóa phạm vi, đo baseline & thử nghiệm nhỏ | Chốt quy ước repo + PR Self-Check; thu thập xong baseline trên `n = 10` PR cũ; chạy pilot TO-BE trên nhóm nhỏ | Hiếu (Workflow) & Hùng (Đo lường) | Bảng đo `M1`, `M2`, `M3` bản baseline (`n = 10`) và log PR pilot đầu | Có đủ baseline sạch; 100% PR pilot tuân thủ PR Self-Check; không phát sinh sự cố rò rỉ dữ liệu | Dừng mở rộng; giữ nguyên phạm vi nhỏ để hoàn thiện checklist và quy ước nền trước |
| **31–60 ngày** | Kiểm chất lượng & thói quen làm theo luồng mới | Đánh giá `M1`, `M2`, `M3` sau 4 tuần áp dụng TO-BE; cập nhật quy chuẩn từ các nhãn `ai-rework`; rà phỏng vấn ngắn thành viên | Hiếu & Hùng (phối hợp Reviewer) | Xu hướng `M1` (đạt lần đầu), `M2` (rework), `M3` (thời gian merge) | `M1` và `M2` cải thiện đạt ngưỡng mục tiêu; thời gian làm thêm không làm tăng rework | Kích hoạt nhánh **Sửa**: thu hẹp bước giao Copilot (giữ `Just Me` ở `W2` viết test), chỉnh lại checklist rồi đo tiếp 2 tuần |
| **61–90 ngày** | Đối chiếu giá trị & chốt vận hành dài hạn | Chốt bảng so sánh trước–sau cùng quy tắc vào/ra; bàn giao quy trình kiểm soát và lịch rà soát định kỳ cho Tech Lead | Tech Lead / Nhóm trưởng | Kết quả 60 ngày đối chiếu với mục tiêu ban đầu & danh sách rủi ro tồn đọng | Cả chỉ số chất lượng (`M1`), workflow (`M2`, `M3`) và kiểm soát rủi ro cùng đạt ngưỡng ổn định | Không mở rộng sang workflow khác; giữ ở chế độ hỗ trợ hạn chế hoặc ngừng dùng ở khâu có tỷ lệ lỗi cao |

---

## 7. Khối B · Đo lường & Quyết định (`D1` · `D2`)

| Mã (`M#`) | Nối `A#` | Cấp & Định nghĩa | Công thức & Đơn vị | Baseline | Target & Ngưỡng | Dữ liệu đo (ẩn danh) | Owner | Hành động cụ thể nếu xấu |
|---|---|---|---|---|---|---|---|---|
| `M1` | `A1`, `A2` | **Cấp sản phẩm:** Tỷ lệ PR có Copilot hỗ trợ đạt chất lượng ngay lần review đầu (không có lỗi lệch spec/kiến trúc hoặc test thiếu edge case) | `(Số PR hợp lệ pass review ở vòng 1 / Tổng số PR hợp lệ trong kỳ) × 100` *(Đơn vị: %; chỉ tính khi mẫu số ≥ 5 PR, tránh chia cho 0)* | **Chưa đo** *(Người đo: Nguyễn Xuân Hùng · Mẫu: 10 PR hợp lệ gần nhất · Cách đo: đối chiếu comment review PR · Dự kiến xong: Ngày 7 của chặng 0–30)* | **Target:** ≥ 75%<br>**Ngưỡng xấu:** < 50% hoặc có lỗi bảo mật/dữ liệu lọt qua Self-Check | Lịch sử PR & comment review trên GitHub (ẩn danh tác giả, tổng hợp theo mã PR) · Tần suất: Hàng tuần | Nguyễn Xuân Hùng (Đo lường/QA) | Thu hẹp phạm vi: tạm ngưng giao `W2` (viết unit test) cho Copilot, bắt buộc Tech Lead duyệt thêm trước khi mở PR cho các ca phức tạp |
| `M2` | `A1`, `A2` | **Cấp workflow:** Tỷ lệ PR phải làm lại nhiều vòng (`rework`, cần ≥ 2 vòng review vì lỗi code/test) | `(Số PR hợp lệ có ≥ 2 vòng chỉnh sửa do lỗi code/test / Tổng số PR hợp lệ trong kỳ) × 100` *(Đơn vị: %)* | **Chưa đo** *(Người đo: Nguyễn Xuân Hùng · Mẫu: cùng 10 PR với `M1` · Cách đo: đếm số lần Reviewer request changes · Dự kiến xong: Ngày 7 của chặng 0–30)* | **Target:** ≤ 25%<br>**Ngưỡng xấu:** > 45% hoặc tăng so với baseline | Trạng thái `Changes requested` & nhãn `ai-rework` trên GitHub PR · Tần suất: Hàng tuần | Bùi Quang Hiếu (Workflow) | Rà lại nguyên nhân `ai-rework` lặp nhiều nhất; bổ sung ví dụ mẫu vào quy ước repo hoặc buộc quay về viết tay tại bước gây lỗi |
| `M3` | `A1` | **Cấp workflow:** Thời gian trung vị xử lý 1 PR (từ lúc mở PR đến lúc được approve merge) | `Trung vị (Thời điểm approve merge − Thời điểm mở PR hợp lệ)` *(Đơn vị: giờ làm việc; tách riêng PR hotfix ngoại lệ)* | **Chưa đo** *(Người đo: Bùi Quang Hiếu · Mẫu: cùng 10 PR với `M1` · Cách đo: trích timestamp mở và approve PR · Dự kiến xong: Ngày 7 của chặng 0–30)* | **Target:** Giảm ≥ 20% so với baseline *(chỉ công nhận khi `M1` và `M2` cùng đạt)*<br>**Ngưỡng xấu:** Tăng > 20% so với baseline | Timestamp mở PR và approve trên GitHub · Tần suất: 2 tuần/lần | Bùi Quang Hiếu (Workflow) | Kiểm tra xem PR Self-Check có gây nghẽn hay thời gian tăng do chờ review quá SLA 24h; điều chỉnh SLA hoặc đơn giản hóa checklist |

---

## 8. Luật quyết định (`D3`)

| Quyết định (thứ tự ưu tiên) | Điều kiện kích hoạt (`M#` hoặc sự cố) | Kỳ đo / Thời điểm | Hành động thực hiện | Người quyết định | Mốc kiểm tra lại |
|---|---|---|---|---|---|
| **1. DỪNG** *(ưu tiên rủi ro & chất lượng)* | Xảy ra sự cố đưa secret/dữ liệu nhạy cảm vào prompt AI; **hoặc** `M1 < 40%` trong 2 tuần liên tiếp sau khi đã sửa; **hoặc** lỗi bảo mật lọt vào nhánh chính | Ngay khi phát hiện sự cố / cuối chặng 30 hoặc 60 ngày | Ngừng sử dụng Copilot cho `W1`/`W2` ở các module liên quan; chuyển toàn bộ sang quy trình thủ công chuẩn; xử lý thu hồi/xoay khóa nếu có sự cố bảo mật | Tech Lead / Nhóm trưởng (Bùi Quang Hiếu) | Chỉ xét mở lại khi đã khắc phục nguyên nhân sự cố và thử lại có kiểm soát trên ≤ 3 PR mẫu |
| **2. SỬA** | Hiện tại **chưa đo baseline**; **hoặc** `M1` trong khoảng `50%–74%`; **hoặc** `M2 > 25%`; **hoặc** `M3` tăng nhưng không vi phạm ngưỡng dừng | Cuối tuần (trong pilot) và mốc ngày 30 / 60 | Giữ ở quy mô pilot nhỏ; điều chỉnh quy ước repo, tách chặt bước `Just Me` (viết test edge case bằng tay trước khi gọi Copilot) và đo lại trên `n = 10` PR tiếp theo | Hiếu & Hùng cùng rà, Tech Lead chốt | Sau 14 ngày áp dụng bản sửa |
| **3. TIẾP TỤC** *(tách Pilot vs Mở rộng)* | - **Tiếp tục Pilot:** Không có sự cố bảo mật, 100% PR dùng đủ PR Self-Check, đang thu thập đủ mẫu.<br>- **Mở rộng:** `M1 ≥ 75%` **và** `M2 ≤ 25%` **và** `M3` không xấu đi, duy trì ổn định qua ít nhất 2 kỳ đo liên tiếp có người vận hành | Mốc 30 ngày (duy trì pilot) và mốc 60 / 90 ngày (xét mở rộng) | Mở rộng áp dụng luồng TO-BE sang toàn bộ các PR tính năng thường xuyên của nhóm; duy trì rà nhãn `ai-rework` định kỳ | Tech Lead / Nhóm trưởng | Rà soát định kỳ mỗi 30 ngày |

- **Quy tắc xử lý khi chỉ số trái chiều:** **Chất lượng và tin cậy (`M1`, `M2`) luôn ưu tiên cao hơn tốc độ (`M3`) và tần suất dùng Copilot.** Nếu thời gian mở-đến-merge (`M3`) giảm nhanh nhưng `M1` dưới ngưỡng hoặc `M2` tăng cao (viết nhanh nhưng phải sửa lại nhiều hoặc lọt lỗi), hệ thống kích hoạt nhánh **Sửa** hoặc **Dừng**, tuyệt đối không mở rộng.
