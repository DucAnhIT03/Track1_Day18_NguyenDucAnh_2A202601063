# Prototype Feedback Note — phiên do tôi (Nguyễn Đức Anh) điều phối

## Feedback Note 2 — Nguyễn Đức Anh

| Tester / Context | Dương Văn Vũ (Sinh viên IT, có thói quen dùng công cụ AI hỗ trợ khi code/học) |
|---|---|

| Observation | Note |
|---|---|
| **First action** | **A:** Bấm nút cứu trợ ngay và khẳng định nếu đang học dở thì sẽ chọn A vì *"cứu ngay tại thời điểm bị tắc"*.<br>**B:** Bấm chọn mức độ hiểu ngay.<br>**C:** Bấm mở liên tục các chip kiến thức, tỏ ra rất thích thú. |
| **Chỗ dừng, do dự hoặc hiểu sai** | **Option A:** Rất khó chịu khi bị bắt làm trắc nghiệm: *"Đang rối mà bắt chọn đáp án nữa thì mất thời gian quá, thay vì bắt làm bài test thì giải thích luôn khái niệm cho nhanh"*.<br>**Option B:** Nhận xét thẳng là self-check này hơi thừa thãi nếu không có phần giải thích đi kèm; đề xuất gộp AI vào khi bấm *"Chưa hiểu"*.<br>**Option C:** Nhận xét giao diện này có thể không hiệu quả với người học ngại đọc chữ và thích được giải thích từng bước. |
| **Evidence được đọc hay bỏ qua** | **A:** Đọc phần giải thích nhưng lướt qua câu hỏi chẩn đoán.<br>**B:** Không chú ý nội dung tua lại.<br>**C:** Đọc chăm chú các thẻ khái niệm. |
| **Cách tester sửa hoặc lấy lại control** | Nút đóng và quay lại bài học ở cả 3 option đều dễ bấm, không bị kẹt. |
| **Option được chọn** | **Option A** *(đồng thời đề xuất kết hợp cả 3 theo luồng: C ở đầu bài → B ở giữa chặng → A khi bị tắc)* |
| **Lý do và trade-off** | Option A đánh trúng nhu cầu cứu nguy tức thì ngay lúc đang học dở, nhưng AI cần giải thích thẳng thay vì bắt làm bài test vòng vo. |
| **Evidence chống lại kỳ vọng** | **Option A:** Tester không thích bước làm trắc nghiệm bắt buộc trước khi được cứu. Điều này cho thấy ý tưởng AI cứu tại chỗ là phù hợp, nhưng luồng tương tác hiện tại đang tạo thêm rào cản (friction). |

**Phân tích 4 lớp:**

* **OBSERVED:** Tester chọn A vì tính tức thời nhưng phản đối bước trắc nghiệm bắt buộc; chủ động gợi ý kết hợp luồng C (chuẩn bị) → B (dừng phản chiếu) → A (cứu nguy).
* **INTERPRETED:** Người học không từ chối AI; họ từ chối việc bị ép làm thêm bài tập khi đang rối. Vấn đề nằm ở cách triển khai tương tác chứ không phải cơ chế cốt lõi.
* **DECIDED — NEXT CHANGE:** Bỏ bước trắc nghiệm ép buộc ở Option A, cho phép AI đưa ngay tóm tắt cốt lõi kèm một câu hỏi mở gợi ý; xem xét kết hợp các trạng thái theo hành trình học.
* **STILL UNPROVEN:** Việc tích hợp cả 3 cơ chế theo chuỗi C–B–A có thực sự mượt mà hay sẽ khiến giao diện học tập quá tải công cụ.

---

*Ghi chú:* Đây là phiên do chính tôi điều phối. Hai Feedback Note còn lại (Feedback Note 1 — Đặng Đức Hòa với tester Cao Nhật Minh; Feedback Note 3 — Nguyễn Đặng Kỳ Anh với tester Phạm Khánh Linh) nằm trong [README.md](README.md#chặng-6-test-3-người-khác-nhau) và [group-feedback-synthesis.md](group-feedback-synthesis.md), dùng chung để tổng hợp pattern nhóm.
