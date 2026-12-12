# Sửa quy trình trước khi mở rộng GitHub Copilot

**Đề xuất có điều kiện · MyBloodyValentine.** Chưa có số đo M0–M3. Nhóm đề nghị kiểm tra đầu vào và chất lượng bản đầu trước khi thử nghiệm, chưa kết luận Copilot làm tăng hay giảm số vòng sửa PR.

### Vì sao cần sửa?

Trong một PR tìm kiếm đã merge, bài test ban đầu kiểm tra từ khóa tiếng Việt và phân trang. Commit kế tiếp bổ sung hai trường hợp cần loại khi chỉ lấy nội dung có thể phát: mục chưa sẵn sàng và video (E3, [dashboard mục 2](dashboard-v2.md)). Vì vậy ở W2, người viết cần xác định cả kết quả phải có lẫn kết quả phải loại trước khi giao AI viết test. Quy trình cũ chưa ghi kỳ vọng này trước khi gọi AI (E1), cũng chưa xác định cách truy nguồn lỗi lặp (E2). 

### Thay đổi đề xuất

- **A1 · Mollick:** Developer chốt hành vi mong đợi và ca biên, Copilot soạn nháp. Developer chấm bản đầu trước khi sửa. Reviewer chỉ nhận khi CI đạt và phiếu tự kiểm đầy đủ; phản hồi trong 24 giờ làm việc.
- **A2 · Chuỗi kiểm soát tin cậy:** Reviewer xác nhận nguồn lỗi với người viết. Nếu cùng lỗi xuất hiện trên hai PR khác nhau trong một tuần, Tech Lead tạm chuyển bước đó sang làm tay, cập nhật quy ước và kiểm lại trên PR kế tiếp.

### Ai làm gì và khi nào đổi quyết định?

**D1–D30:** Đến D7, Hùng xác minh với người viết và Reviewer xem E3 là bổ sung theo yêu cầu cũ hay đổi đặc tả, có dùng Copilot ở bước nào không; rà tối đa 10 PR cũ để phân loại nguyên nhân. Hiếu chuẩn bị phiếu trước D10. Cả hai đo nền trên 10 PR mới với ít nhất 10 lượt gợi ý đầu. D30 chỉ thử hẹp khi có quyền, người kiểm, đường lui, đủ mẫu và có ca trả sửa liên quan A1 hoặc A2.

**D60 và D90:** Mỗi kỳ cần 10 PR hợp lệ, ít nhất 10 lượt gợi ý đầu và 100% phiếu tự kiểm. Đọc theo thứ tự sau, căn cứ [mục 7–8 của dashboard](dashboard-v2.md):

1. **Dừng** ngay khi gửi dữ liệu trái phép hoặc lỗi nghiêm trọng lọt vào nhánh chính; cũng dừng nếu M1 < 40% trong hai tuần liên tiếp sau khi sửa, mỗi tuần có ít nhất 5 PR được review lần đầu. Tech Lead chuyển bước liên quan sang làm tay, rà sự cố trong 24 giờ; chỉ xét thử lại sau khắc phục, xác nhận quyền và kiểm đạt 3 PR có giám sát.
2. **Sửa** nếu chưa đủ căn cứ, còn lỗi chặn hoặc không đạt điều kiện duy trì. Hiếu và Hùng kiểm lại sau 14 ngày. Thời gian giảm không bù được chất lượng giảm dưới ngưỡng.
3. **Tiếp tục thử hẹp** khi M0 ≥ 80% gợi ý đầu đạt, M1 ≥ 75% PR được duyệt lần đầu, M2 ≤ 25% PR cần ít nhất hai vòng sửa do lỗi code/test và không tăng so với nền, M3 (trung vị giờ mở đến duyệt) không chậm hơn nền. **Chỉ mở rộng từ D90** khi cả hai kỳ liên tiếp đều đạt các điều kiện trên, M3 giảm ≥ 20% mỗi kỳ so với nền và có người vận hành cùng người kiểm dự phòng.

### Sử dụng AI

Nhóm dùng trợ lý AI để soạn nháp, rà [rubric](../RUBRIC.md), đối chiếu công thức, kiểm tra liên kết và tóm tắt lịch sử thay đổi của một bài test cho E3. Bản tóm tắt đã được đối chiếu với phiên bản merge, không suy diễn nội dung review từ số commit. Bản chỉnh giữ ba workflow, bổ sung M0 để tách gợi ý thô khỏi PR đã sửa và phân biệt ngưỡng duy trì với mở rộng. Các ngưỡng được kiểm tra bằng tình huống biên trong dashboard; không coi ví dụ là số đo thật. Hai thành viên cần xác nhận quan sát thực tế và phần đóng góp của mình trước khi nộp theo [quy định](../RULES.md).
