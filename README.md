# crazy-project

## Ý tưởng

Web cho phép user custom truyện theo sở thích cá nhân. AI dựa trên yêu cầu của
user (chủ đề, nhân vật, bối cảnh, độ dài...), tìm cốt truyện gần giống nhất
trong kho 1000 cốt truyện nổi tiếng nhất thế giới, rồi dựa vào cốt truyện đó
kết hợp với yêu cầu để sinh ra truyện hoàn chỉnh trả về cho user.

**Ví dụ:** User yêu cầu truyện lãng mạn, nam chính tổng tài bá đạo, nữ chính
con nhà nghèo, bối cảnh công sở, ~4000 từ. AI match với cốt truyện gần nhất
trong kho 1000, rồi generate truyện hoàn chỉnh theo thiết lập nhân vật đó.

## Làm rõ yêu cầu (5W1H)

### What — Phạm vi tính năng
- Core flow: form nhập yêu cầu (thể loại, nhân vật, bối cảnh, độ dài) → match
  với cốt truyện gần nhất trong kho 1000 → generate truyện hoàn chỉnh.
- Quản lý người dùng: đăng ký / đăng nhập, lưu lịch sử truyện đã tạo.
- Chỉnh sửa truyện: chat tự do với AI để yêu cầu sửa bất kỳ phần nào của
  truyện đã gen (không giới hạn theo đoạn/chương cố định).
- Export truyện ra file `.txt` / Markdown.
- Rating hai chiều: (1) user đánh giá độ phù hợp của cốt truyện đã match,
  (2) user đánh giá chất lượng truyện cuối cùng được generate.

### Why — Mục đích
Dự án demo/portfolio: không cần người dùng thật, nhưng cần làm chỉn chu về
mặt kỹ thuật để thể hiện năng lực xây dựng sản phẩm.

### Who — Đối tượng
Không giới hạn persona cụ thể (không chỉ ngôn tình). Mục tiêu là demo kỹ
thuật "nhập yêu cầu → ra truyện", thể loại/văn phong để mở.

### When — Thời gian
Không có deadline cụ thể. Đi theo quy trình: làm rõ yêu cầu → thiết kế →
spec → kế hoạch triển khai → implement.

### Where — Nền tảng
Web app, desktop-first (không cần tối ưu mobile). Nơi deploy chưa quan
trọng ở giai đoạn này (có thể cloud, VPS, hay bare-metal sau), nên thiết kế
không phụ thuộc nền tảng deploy cụ thể.

### How — Cách triển khai kỹ thuật
- Stack: Backend Python + FastAPI, Frontend Vue.js, Database PostgreSQL.
- AI: dùng LLM API bên ngoài để generate truyện và matching cốt truyện;
  provider cụ thể (OpenAI/Anthropic/Gemini/khác) **chưa chốt**, sẽ chọn ở
  bước thiết kế/triển khai.
- Kho 1000 cốt truyện: **hiện chưa có dữ liệu thật**, giai đoạn này dùng
  mock data (vài chục cốt truyện mẫu) để tập trung giải quyết bài toán kỹ
  thuật (matching + generation) trước, mở rộng dữ liệu/kinh doanh sau.
- Cơ chế matching, auth, và các chi tiết kỹ thuật còn lại sẽ được đề xuất
  cụ thể ở bước thiết kế (design doc) tiếp theo.

## Trạng thái
Đang ở bước làm rõ yêu cầu (brainstorming). Thiết kế kiến trúc (design
doc) sẽ được viết ở bước tiếp theo, trước khi lập kế hoạch triển khai.