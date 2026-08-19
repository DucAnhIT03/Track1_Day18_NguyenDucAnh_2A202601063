# AI Support Log — Nguyễn Đức Anh (`2A202601063`)

## Làm Option B (In-line Self-Check)

**AI đã giúp tôi ở đâu?**
AI hỗ trợ viết logic JavaScript để mở checkpoint, xử lý ba mức tự đánh giá và đưa người học quay lại đoạn giải thích được đánh dấu khi chọn *"Chưa hiểu"*.

**AI sai, hời hợt hoặc làm các options giống nhau ở đâu?**
AI có xu hướng gợi ý nhét thêm chatbot vào checkpoint để giải thích ngay, khiến cơ chế của Option B bị trùng với Option A. Ở phiên bản đầu, AI cũng chưa giúp mô phỏng được thao tác tua ngược video như mong muốn nên prototype chỉ đưa người học trở lại và đánh dấu đoạn giải thích cần xem lại.

**Tôi đã tự sửa hoặc quyết định lại điều gì?**
Tôi giữ Option B là phương án **non-AI (UI check-in)** với ba lựa chọn tường minh để kiểm tra giả thuyết về hành vi tự phản chiếu. Sau khi test, tôi ghi nhận giới hạn của thiết kế này: nếu nhánh *"Chưa hiểu"* chỉ đưa người học xem lại nội dung cũ thì chưa đủ giải quyết lỗ hổng kiến thức.
