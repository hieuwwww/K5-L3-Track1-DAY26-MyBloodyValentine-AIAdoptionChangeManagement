# Dashboard Hành Động v2 · GitHub Copilot và số vòng sửa PR

**MyBloodyValentine · K5 · L3 · Track 1 · Day 26** · [Phân công](../TEAM.md) · [Memo quyết định](decision-memo.md)

**Quyết định hiện tại: Sửa trước khi thử nghiệm.** Người viết cần chốt yêu cầu và kết quả mong đợi trước khi nhờ Copilot viết code hoặc test. Nhóm sẽ đo riêng chất lượng gợi ý đầu tiên và kết quả sau khi người viết kiểm tra. Chưa có baseline hay kết quả pilot để kết luận Copilot giúp giảm số vòng sửa.

## 1. Phạm vi và triệu chứng

**Công cụ:** GitHub Copilot trong IDE (gợi ý code và Chat). **Người dùng chính:** lập trình viên viết tính năng và unit test cho cùng một dự án. **Mục tiêu:** giảm số lần phải sửa code hoặc test sau khi yêu cầu review, không đánh đổi chất lượng lấy tốc độ.

Developer chịu trách nhiệm về nội dung Pull Request (PR). Spec Owner xác nhận yêu cầu và quyền sử dụng tài liệu; Reviewer kiểm tra độc lập. Tech Lead quyết định phạm vi thử, xử lý ngoại lệ và cho phép merge. Đây là các vai trò trong quy trình đề xuất; [Hiếu và Hùng](../TEAM.md) phụ trách thiết kế, thu thập và đối chiếu số liệu của bài lab.

| Workflow | Bắt đầu và đầu vào được phép | Đầu ra và điều kiện kết thúc | Ngoài phạm vi |
|---|---|---|---|
| W1 · Viết tính năng | Developer nhận task, đặc tả đã duyệt và quy ước của module được phép dùng. | Developer bàn giao thay đổi chạy được cục bộ, kèm tiêu chí chấp nhận để viết test. | Thay kiến trúc, hạ tầng hoặc chính sách dự án. |
| W2 · Viết unit test | Có thay đổi cần kiểm thử, đặc tả và dữ liệu thử tổng hợp. | Bộ test có kết quả mong đợi, kiểm được nhánh lỗi và chạy qua CI; Reviewer nhận danh sách ca đã kiểm. | Kiểm thử tải hoặc toàn bộ hệ thống. |
| W3 · Sửa theo review | Reviewer yêu cầu thay đổi trên bản diff. Developer nhận phản hồi và phiên bản đặc tả tương ứng. | Developer trả bản sửa và kết quả chạy lại; Reviewer xác nhận hoặc trả tiếp. PR được duyệt ngay không đi qua W3. | Yêu cầu nghiệp vụ mới quay lại Spec Owner, không tính là lỗi code. |

**Triệu chứng cần kiểm chứng:** ở lần review đầu, Reviewer có thể phải trả PR vì logic lệch đặc tả hoặc test chỉ kiểm đường đi thông thường. Dấu hiệu quan sát là yêu cầu sửa gắn với một tiêu chí đã tồn tại trước khi viết code. Chưa xác định tần suất, nguyên nhân hay tỷ lệ lỗi có liên quan đến gợi ý AI.

**Một ca = một PR** tính năng hoặc sửa lỗi logic trong cùng dự án có yêu cầu Copilot hỗ trợ ở W1 hoặc W2, kể cả khi Developer bỏ gợi ý và viết tay. Nhiều commit, lần gọi AI hay lần trả sửa vẫn tính một ca. Loại PR chỉ sửa tài liệu, nâng thư viện đơn lẻ và bản trùng. Ghi riêng PR hủy, hotfix, module nhạy cảm và ca không dùng AI, không tính chúng vào mẫu so sánh. Theo dõi lý do loại để tránh bỏ qua các ca khó. Một ca hoàn tất khi CI đạt và có phê duyệt hợp lệ của Reviewer trên phiên bản cuối; thời điểm merge không phải điểm kết thúc phép đo.

## 2. Bằng chứng và chẩn đoán năm vùng

### Căn cứ hiện có

Trong lần rà trước nộp, nhóm đối chiếu bản thiết kế đầu tiên với các trường cần để kiểm chứng nguyên nhân. Có thể xem lại bằng `git show f508e8e:report/dashboard-v2.md`. **Đơn vị được kiểm ở đây là một bản tài liệu, không phải một mẫu PR.**

| Mã | Phép kiểm và kết quả | Giới hạn |
|---|---|---|
| E1 · W2 → W3 | Đối chiếu mục 1, 5.1 và 7 của bản gốc. Bước bàn giao yêu cầu danh sách ca biên đã kiểm, nhưng không yêu cầu lưu kết quả mong đợi trước khi gọi AI. M1 cũ chỉ chấm PR sau khi Developer có thể đã chỉnh sửa. | Không thể dùng kết quả review để biết bản đầu đúng hay người viết đã sửa đúng. Đây là khoảng trống trong thiết kế đo, chưa chứng minh một lỗi đã xảy ra. |
| E2 · W3 → W1 | Đối chiếu mục 4 và 5.2 của bản gốc. Có nhãn `ai-rework` và quy tắc xử lý lỗi lặp, nhưng chưa quy định cách xác nhận nguồn lỗi hoặc phân biệt hai bình luận trên một PR với cùng lỗi ở hai PR khác nhau. | Một nhãn không đủ để quy lỗi cho Copilot hoặc kết luận lỗi tái diễn. Cần đối chiếu với người viết và phiên bản đặc tả. |

### E3 · Một PR thực tế: bổ sung ca kiểm thử tìm kiếm trước khi merge

**Nguồn và phạm vi:** Lịch sử Git của dự án, tuần 07–13/12/2026. Chọn có chủ đích một PR đã merge vì có hai commit liên tiếp chỉnh cùng một bài kiểm thử. Đối chiếu thay đổi ở mỗi commit với phiên bản đã merge. Đây là một quan sát hồi cứu ở W2, không phải mẫu ngẫu nhiên.

| Mốc | Điều xác minh được từ lịch sử thay đổi |
|---|---|
| Bản đầu | Bài kiểm thử tìm kiếm tiếng Việt đã kiểm tra truy vấn có dấu và không dấu, kết hợp bộ lọc và phân trang. Hai trang liên tiếp có kết quả mong đợi riêng. |
| Bản sửa kế tiếp | Người viết bổ sung hai bản ghi có tiêu đề khớp nhưng không phù hợp khi chỉ lấy nội dung có thể phát: một mục chưa sẵn sàng và một video. Bài test bật bộ lọc này và giữ nguyên kết quả mong đợi ở cả hai trang. |
| Bản đã merge | Cả hai dữ liệu thử và điều kiện lọc vẫn có mặt. Điều này xác nhận thay đổi đã được tích hợp, không xác nhận kết quả chạy CI hay số vòng review. |

**Bài học cho A1:** Kiểm tra được từ khóa và thứ tự trang chưa đủ để chứng minh bộ lọc loại đúng nội dung. Trước khi giao AI viết test ở W2, Developer cần ghi cả trường hợp phải xuất hiện và trường hợp khớp từ khóa nhưng phải bị loại. Reviewer đối chiếu thêm kết quả trang kế tiếp để phát hiện trường hợp bản ghi không hợp lệ chiếm chỗ.

### Quét năm vùng

| Vùng | Trạng thái | Điều có căn cứ | Điều cần kiểm tiếp |
|---|---|---|---|
| Sẵn sàng | Chưa đủ dữ liệu | Bản thiết kế yêu cầu dùng đặc tả và quy ước repo. | Spec Owner xác nhận phiên bản, quyền dùng và phạm vi module trước khi gửi nội dung cho AI. |
| Workflow | Có tín hiệu | E1, E3: ca loại trừ được bổ sung ở commit sau; chưa biết chúng có nằm trong yêu cầu ban đầu không. | Đối chiếu đặc tả lúc bắt đầu W2 và lý do thêm ca kiểm. |
| Con người | Chưa đủ dữ liệu | Chưa có phỏng vấn hoặc quan sát cách Developer nhận, bỏ hay sửa gợi ý. | Hỏi lý do ở từng ca; không mặc định lỗi do thiếu kỹ năng. |
| Tin cậy | Có tín hiệu | E2: nhãn sửa lại chưa có quy tắc xác minh. | Reviewer và Developer phân loại độc lập rồi thống nhất nguồn lỗi. |
| Đo lường | Có tín hiệu | E1: chỉ số PR không cho thấy chất lượng bản AI thô. | Đo M0 trước chỉnh sửa, sau đó mới đối chiếu M1–M3 trên cùng nhóm PR. |

## 3. Giả thuyết nguyên nhân và lựa chọn framework

**A1 — Thiếu tiêu chí kiểm độc lập trước khi nhận gợi ý.** Nếu Developer để AI suy ra cả logic lẫn kết quả mong đợi, code và test có thể cùng sai nhưng test vẫn xanh. E1 cho thấy quy trình cũ khó phát hiện trường hợp này. Dùng **Mollick** để phân việc: người giữ quyền xác định hành vi đúng và duyệt PR (*Just Me*); Copilot soạn code và test theo tiêu chí đó (*Delegated*). Chỉ tự động hóa định dạng và chạy kiểm tra xác định trước (*Automated*), không tự phê duyệt.

**A2 — Phản hồi sau review chưa quay lại đúng bước gây lỗi.** Nếu chỉ đếm nhãn mà không xác minh nguyên nhân, quy ước mới có thể không ngăn được lỗi lặp. Dùng **chuỗi kiểm soát tin cậy** để nối bản ghi trước AI, kết quả kiểm bản đầu và phân loại sau review. E2 dẫn đến yêu cầu có người xác nhận, người sửa quy ước và ngày kiểm lại.

**Cách bác bỏ:** Với A1, so các PR có và không có tiêu chí độc lập trong kỳ nền, cùng loại thay đổi. Nếu phần lớn yêu cầu sửa xuất phát từ đặc tả thay đổi, chuyển trọng tâm sang Spec Owner. Với A2, tìm cùng loại lỗi đã xác minh trên các PR khác nhau sau lần phản hồi đầu. Nếu không có lỗi lặp, không áp thêm quy tắc chỉ vì có nhiều bình luận. Không so sánh được hai nhóm thì giữ trạng thái chưa kết luận.

## 4. Khối A · Từ chẩn đoán đến can thiệp

| Mã · vùng · bước | Căn cứ và giả thuyết | Thay đổi, người phụ trách và dấu hiệu hoàn thành | Đo bằng |
|---|---|---|---|
| A1 · Workflow, đo lường · W1–W2 → W3 | E1, E3: thiếu tiêu chí loại trừ có thể khiến test phải bổ sung muộn. Chưa xác nhận có yêu cầu trả sửa. | Theo Mollick, Developer ghi đầu vào và kết quả mong đợi trước khi giao AI, chấm bản đầu rồi tự kiểm trước khi yêu cầu review. Reviewer chỉ nhận khi CI xanh và phiếu đủ. | M0, M1, M2, M3 |
| A2 · Tin cậy · W3 → W1–W2 | E2: cùng lỗi có thể bị yêu cầu sửa lại trên PR khác do thiếu phản hồi đã xác minh. | Theo chuỗi kiểm soát, Reviewer xác nhận loại lỗi với Developer. Tech Lead cập nhật quy ước khi có lỗi lặp; hoàn tất khi Reviewer kiểm lại trên PR kế tiếp có cùng loại thay đổi và ghi kết quả. | M0, M1, M2; tách riêng lỗi lặp khi đọc M2 |

## 5. Workflow AS-IS / TO-BE và kiểm soát

AS-IS là mô tả xuất phát trong bản thiết kế, cần đối chiếu với người thực hiện ở kỳ nền. Giữ nguyên điểm đầu/cuối của từng W ở mục 1.

| W | AS-IS · Cách làm cần kiểm chứng | TO-BE · Cách làm đề xuất |
|---|---|---|
| W1 | Đọc task → dùng gợi ý trực tiếp → chạy thử cục bộ. | Developer xác nhận phiên bản spec và quy ước → ghi hành vi mong đợi → giao Copilot soạn phần được phép → đánh giá bản đầu trước khi sửa → chạy cục bộ. |
| W2 | Dùng Chat sinh test từ code → chạy test → sửa cho chạy qua. | Developer chọn ca chuẩn, biên và lỗi phù hợp với spec → tự ghi kết quả mong đợi → giao AI viết test → đối chiếu từng ca, kiểm test có thể phát hiện hành vi sai → chạy CI. |
| W3 | Đọc nhận xét → nhờ Copilot gợi ý sửa → đẩy bản mới và xin duyệt lại. | Developer cùng Reviewer phân biệt lỗi cũ với đổi yêu cầu → bổ sung test tái hiện lỗi nếu phù hợp → sửa, chạy lại CI và trả bằng chứng → Reviewer xác nhận, ghi lỗi lặp hoặc đóng phản hồi. |

**Ví dụ minh họa cách tự kiểm, không phải dữ liệu PR:** nếu đặc tả cho phép tối đa 10 mục, Developer ghi trước rằng 10 mục được nhận, 11 mục bị từ chối. Nếu test do Copilot đề xuất chỉ thử 5 mục thì đánh trượt bản đầu dù test chạy xanh. Sau khi bổ sung ca biên, PR vẫn có thể được duyệt vòng đầu. Khi đó M0 và M1 phản ánh hai kết quả khác nhau.

### Bàn giao và đường lui

| Khi nào | Ai chuyển cho ai, qua đâu và trong bao lâu | Điều kiện tiếp tục hoặc phương án dự phòng |
|---|---|---|
| Trước AI: thiếu spec hoặc chưa rõ quyền | Developer gửi câu hỏi theo mã task và phiên bản tài liệu qua kênh nội bộ cho Spec Owner; phản hồi trong 4 giờ làm việc. | Chưa rõ quyền thì không gửi cho AI. Quá hạn báo Tech Lead; chỉ làm tay phần đã rõ. Module nhạy cảm luôn theo luồng thủ công. |
| Có đầu ra hoặc AI không trả lời | Developer kiểm ngay. Sai cùng một hàm hai lần hoặc không có phản hồi sau 5 phút thì báo Reviewer trên phiếu việc trước khi bàn giao. | Từ chối gợi ý, chuyển sang viết tay và ghi lý do. Không xóa kết quả lần đầu khỏi mẫu. Nếu chưa hiểu yêu cầu thì quay lại Spec Owner. |
| W1/W2 hoàn tất | Developer gửi Reviewer qua PR: phiên bản spec, phần AI hỗ trợ, ca kiểm và kết quả mong đợi/thực tế, trạng thái CI, phần còn nghi ngờ. Reviewer phản hồi trong 24 giờ làm việc. | Thiếu mục hoặc CI trượt thì trả người viết. Quá hạn, Tech Lead chỉ định Reviewer dự phòng, không cho tự duyệt. |
| W3 cần sửa | Reviewer ghi yêu cầu trên PR, kèm tiêu chí sai và cách kiểm lại. Developer phản hồi trong 1 ngày làm việc bằng bản sửa, test và kết quả CI. | Quá hạn hoặc bất đồng về spec thì Tech Lead điều phối, giữ chặn merge. Reviewer kiểm bản mới trước khi đóng lỗi. |

### Kiểm soát ở ba thời điểm

- **Trước AI:** Spec Owner xác nhận nguồn được phép và phạm vi truy cập. Developer chỉ dùng ngữ cảnh cần thiết, không gửi khóa, dữ liệu người dùng hay tài liệu chưa duyệt. Không dựa riêng vào `.gitignore` để giới hạn dữ liệu AI đọc.
- **Khi có đầu ra:** Developer chấm M0 trước khi chỉnh sửa; Reviewer kiểm lại kết quả trên môi trường được phép. Phiếu **PR Self-Check** phải ghi đủ phiên bản spec, phạm vi AI, ca kiểm cùng kỳ vọng, kết quả CI và ngoại lệ. Hùng đối soát số PR có phiếu đầy đủ trước yêu cầu review / tổng PR pilot; yêu cầu **100%** để qua mốc.
- **Sau khi dùng:** Reviewer chỉ gắn `ai-rework` khi Developer xác nhận lỗi còn tồn tại từ gợi ý AI và yêu cầu đã có trước đó. Nếu chưa xác minh, ghi “chưa rõ nguồn”; vẫn tính vòng sửa do lỗi code/test vào M2. Khi cùng lỗi xuất hiện trên ít nhất hai PR khác nhau trong một tuần, Tech Lead tạm chuyển bước đó sang làm tay, cập nhật quy ước trong hai ngày làm việc và giao Reviewer kiểm lại. Nếu phát hiện lỗi sau duyệt, chặn phát hành hoặc quay lại bản đã kiểm theo quy trình dự án; Tech Lead xác nhận khắc phục.

## 6. Lộ trình 30–60–90 ngày

D1 là ngày nhóm được phép bắt đầu ghi nhận, không phải hạn nộp lab. Hiếu phụ trách quy trình; Hùng phụ trách QA và bảng đo. Tech Lead phê duyệt thay đổi trong dự án áp dụng.

| Mốc | Việc và người thực hiện | Điều kiện qua | Nếu chưa qua |
|---|---|---|---|
| D1–30 · Đo nền | D7: Hùng rà tối đa 10 PR cũ để phân loại lý do trả sửa; Hiếu đối chiếu thời điểm và phạm vi. D10: Hiếu chuẩn bị phiếu. Cả hai ghi M0–M3 trên 10 PR mới theo cách cũ, chưa áp can thiệp. | D30: quyền, người kiểm và đường lui đã rõ; đủ mẫu nền so sánh được; có ca trả sửa phù hợp A1 hoặc A2 để thử đúng can thiệp. | Thiếu dữ liệu thì đo thêm 14 ngày. Không thấy dấu hiệu thì xem lại nguyên nhân, không triển khai chỉ để tăng lượt dùng. |
| D31–60 · Thử hẹp | Developer thực hiện TO-BE; Hùng kiểm phiếu, M0–M2 và lỗi lặp hằng tuần; Hiếu đo M3 và theo dõi bàn giao. | D60: kỳ thử thứ nhất đủ mẫu, phiếu đủ 100%, đạt điều kiện duy trì ở mục 8. | Sửa bước trượt và đánh giá lại sau 14 ngày; nếu có điều kiện dừng thì áp dụng ngay. |
| D61–90 · Kiểm tra duy trì | Hiếu và Hùng so kỳ thứ hai với nền và kỳ thứ nhất. Tech Lead xác nhận người vận hành, Reviewer dự phòng và lịch rà tiếp. | D90: hai kỳ liên tiếp đạt điều kiện mở rộng ở mục 8, không còn lỗi chặn. | Chỉ giữ thử hẹp nếu đạt điều kiện duy trì; nếu không, sửa hoặc dừng. Không tự mở rộng sang module nhạy cảm. |

## 7. Khối B · Chỉ số và cách đo lại

**Quy tắc lấy mẫu.** Mỗi kỳ chọn trước 10 PR hợp lệ liên tiếp theo thời điểm mở, cùng phạm vi, không chọn theo kết quả. Tách tính năng và sửa lỗi; nếu cơ cấu khác đáng kể, chỉ so nhóm tương đương. Đối chiếu thời gian bằng cùng lịch làm việc. Hiếu ghi ngày giờ theo múi giờ dự án; Hùng chốt thứ tự mẫu trước khi xem kết quả. Báo cả số PR chờ duyệt, hủy, ngoại lệ, lý do loại và số ca chuyển thủ công. Không thay PR chậm bằng PR nhanh. Thiếu ca, còn ca mở hoặc thiếu trường ảnh hưởng phép tính thì chưa chốt kỳ; gia hạn 14 ngày, dời mốc tiếp theo tương ứng. PR lịch sử chỉ giúp tìm nguyên nhân, không dùng để suy ngược chất lượng gợi ý thô.

| Mã · cấp · liên kết | Công thức và đơn vị | Baseline và dữ liệu đo | Mục tiêu đề xuất · chủ trì và hành động khi trượt |
|---|---|---|---|
| **M0 · Sản phẩm** · A1, A2 | 100 × số gợi ý đầu đạt trước chỉnh sửa / số lượt yêu cầu đầu đủ điều kiện. Lấy một lượt đầu cho mỗi W1, W2 có dùng Copilot trên mỗi PR, tối đa hai lượt/PR. | **Chưa đo** · D1–30. Developer ghi W, tiêu chí, kết quả bản đầu và lỗi ngay khi nhận; Hùng đối soát hằng tuần. | **M0 ≥ 80%**. Hùng tách lỗi W1/W2, yêu cầu sửa ngữ cảnh hoặc chuyển phần thường trượt sang làm tay. |
| **M1 · Workflow** · A1, A2 | 100 × số PR được phê duyệt ở lượt review chính thức đầu tiên / số PR hợp lệ trong kỳ. | **Chưa đo** · D1–30. Hùng ghi kết luận đầu tiên của Reviewer, lý do trả, phiên bản spec; kiểm hằng tuần. | **M1 ≥ 75%**. Hùng rà ca bị trả; nếu dưới 50%, tạm giao người viết test ở W2 và yêu cầu kiểm chéo trước review. |
| **M2 · Workflow** · A1, A2 | 100 × số PR có ít nhất hai vòng **yêu cầu sửa do lỗi code/test** / số PR hợp lệ trong kỳ. Mỗi PR chỉ vào tử số một lần. | **Chưa đo** · D1–30. Hùng ghi thứ tự bản sửa và lý do từng vòng; Hiếu rà hằng tuần theo loại lỗi. | **M2 ≤ 25%** và không tăng so với nền. Hiếu bổ sung ca kiểm cho lỗi lặp, kiểm lại quy ước; nếu trên 45% thì thu hẹp ngay bước giao AI. |
| **M3 · Workflow** · A1 | Trung vị số giờ làm việc từ lúc mở PR đến lần duyệt hợp lệ cuối cùng. Mức giảm = 100 × (trung vị nền − trung vị kỳ thử) / trung vị nền. | **Chưa đo** · D1–30. Hiếu ghi giờ mở, giờ duyệt, khoảng chờ Reviewer và lịch làm việc của dự án; đối chiếu hai tuần một lần. | **M3 giảm ≥ 20%** để mở rộng. Hiếu tách thời gian chờ review khỏi sửa code để điều chỉnh phân công; không bỏ bước QA để đạt tốc độ. |

**Quy ước chấm:**

- M0: W1 phải đúng hành vi và quy ước đã duyệt; W2 phải kiểm đúng kết quả kỳ vọng, kể cả ca biên liên quan. Trước mỗi ca ở cả hai kỳ đo nền và thử, Reviewer lập đáp án độc lập từ spec, không lấy code AI làm chuẩn. Khi đo nền, Reviewer không đưa đáp án cho Developer trước khi nhận gợi ý; khi thử, Developer tự ghi kỳ vọng của mình theo A1. Nếu spec chưa đủ để lập đáp án, chuyển Spec Owner thay vì tự chấm đạt. Không có phản hồi sau 5 phút tính trượt; không gọi AI thì không thêm lượt. Chấm cả gợi ý bị bỏ. Không lưu nội dung thô trong repo lab.
- M1–M2: một vòng bắt đầu khi gửi phiên bản cho Reviewer và kết thúc khi nhận quyết định duyệt hoặc yêu cầu sửa. Nhiều bình luận cùng phiên bản chỉ tính một vòng; vòng mới cần bản sửa được gửi lại. Một lần trả rồi duyệt nghĩa là M1 trượt nhưng chưa vào tử số M2. Góp ý tùy chọn không phải yêu cầu sửa. Tách đổi spec ra khỏi lỗi code/test.
- M3: dùng cùng lịch làm việc và múi giờ ở mọi kỳ, tính cả thời gian chờ trong giờ làm. Với số ca chẵn, lấy trung bình hai giá trị giữa sau khi sắp xếp. Không dùng thời điểm merge thay cho duyệt.
- Hùng giữ bảng riêng theo mã ca ẩn danh. Khi báo cáo, ghi kỳ, tử số/mẫu số, %, số ca tính trung vị và ngoại lệ. Mẫu số bằng 0, thiếu bản ghi gốc hoặc trung vị nền M3 bằng 0 khi tính mức giảm: **chưa tính được**, không ghi 0% hay suy ra đạt. Mỗi kỳ chính thức cần đủ 10 PR và ít nhất 10 lượt M0. Kiểm tra cảnh báo M1 theo tuần cần ít nhất 5 PR có kết luận đầu trong tuần, không tính lại PR cũ. Mẫu nhỏ chỉ dùng cho quyết định thử nghiệm nội bộ.

## 8. Luật quyết định

Đọc từ trên xuống, áp dụng **nhánh đầu tiên thỏa điều kiện**. Mốc D30 xét điều kiện bắt đầu ở mục 6, chưa so chỉ số thử nghiệm với chính kỳ nền.

| Ưu tiên | Điều kiện và thời điểm | Hành động, người quyết định và kiểm lại |
|---|---|---|
| **1 · Dừng** | Bất cứ lúc nào có dữ liệu gửi trái phép hoặc lỗi nghiêm trọng lọt vào nhánh chính; hoặc **M1 < 40%** trong hai tuần lịch liên tiếp đủ mẫu sau khi đã sửa. | Tech Lead dừng Copilot ở bước và module liên quan, chuyển sang làm tay, báo đầu mối phụ trách và xử lý sự cố. Trong 24 giờ rà phạm vi ảnh hưởng. Chỉ thử lại sau khi xác nhận quyền, xử lý nguyên nhân và kiểm đạt 3 PR giới hạn có người giám sát; không dùng 3 PR này để mở rộng. |
| **2 · Sửa** | Chưa đủ bằng chứng, thiếu phiếu trong kỳ thử, còn lỗi chặn, không thể so sánh; hoặc kỳ thử có M0 < 80%, M1 < 75%, M2 > 25%, M2 tăng hay M3 chậm hơn nền. Nếu chưa đủ điều kiện dừng, mọi mức M1 dưới 75% đều thuộc nhánh này. | Giữ phạm vi hẹp, thực hiện hành động ở Khối B. Hiếu và Hùng kiểm lại sau 14 ngày; Tech Lead chỉ cho qua khi đủ mẫu. M3 tốt không bù được M0–M2 trượt. |
| **3 · Tiếp tục — mở rộng** | Từ D90: hai kỳ thử liên tiếp đều đủ mẫu, phiếu đủ 100%, **M0 ≥ 80%, M1 ≥ 75%, M2 ≤ 25%** và M2 không tăng so với nền, **M3 giảm ≥ 20%** mỗi kỳ so với nền. Có người vận hành và người kiểm dự phòng. | Tech Lead cho nhân rộng trong các PR thông thường cùng loại; rà lại mỗi 30 ngày. |
| **4 · Tiếp tục — chỉ duy trì thử hẹp** | Qua mốc D30 theo mục 6; hoặc kỳ thử đủ mẫu và phiếu, đạt M0–M2, M2 không tăng, M3 không chậm hơn nền nhưng chưa đủ điều kiện mở rộng. | Tech Lead giữ nhóm thử hiện tại; Hiếu kiểm thời gian chờ, Hùng kiểm chất lượng ở kỳ kế tiếp sau 30 ngày. |

**Ví dụ kiểm tra luật, không phải số liệu pilot:** Với 10 PR, M1 phải đạt ít nhất 8/10 và M2 không quá 2/10. Nếu chỉ 4/10 PR được duyệt ngay (M1 = 40%), chọn **Sửa** khi không có điều kiện buộc dừng. Nếu mọi điều kiện chất lượng đều đạt nhưng M3 chỉ giảm 10%, chỉ **duy trì thử hẹp**. Nếu phát hiện dữ liệu gửi trái phép, **Dừng** ngay cả khi chưa có đủ mẫu.
