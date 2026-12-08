# crazy-project

## Ý tưởng

Web cho phép user custom truyện theo sở thích cá nhân. AI dựa trên yêu cầu của
user (chủ đề, nhân vật, bối cảnh, độ dài...), tìm cốt truyện gần giống nhất
trong kho 1000 cốt truyện nổi tiếng nhất thế giới, rồi dựa vào cốt truyện đó
kết hợp với yêu cầu để sinh ra truyện hoàn chỉnh trả về cho user.

**Ví dụ:** User yêu cầu truyện lãng mạn, nam chính tổng tài bá đạo, nữ chính
con nhà nghèo, bối cảnh công sở, ~4000 từ. AI match với cốt truyện gần nhất
trong kho 1000, rồi generate truyện hoàn chỉnh theo thiết lập nhân vật đó.

## Business Analysis (Why / What / How)

### Why
- **Problem**: Người đọc muốn truyện đúng gu cá nhân (nhân vật, bối cảnh, độ
  dài) nhưng khó tìm được truyện có sẵn khớp. Phần mềm tạo ra truyện "may đo"
  theo yêu cầu, dựa trên nền tảng là những cốt truyện đã được chứng minh hấp
  dẫn (1000 cốt truyện nổi tiếng nhất thế giới), thay vì bịa hoàn toàn từ đầu.
- **Goal**: Chứng minh một pipeline AI hoàn chỉnh (retrieval cốt truyện +
  generation) hoạt động đúng, chất lượng — mục tiêu kỹ thuật là chính (dự án
  demo/portfolio, chưa cần người dùng thật).
- **Success metric**: Truyện sinh ra bám đúng yêu cầu user (nhân vật, bối
  cảnh, thể loại), đúng độ dài (sai số cho phép ±10%), mạch truyện mạch lạc,
  không lặp/lạc đề — đánh giá thủ công khi demo.

### What

**Who**: Không giới hạn persona/thể loại cụ thể — demo kỹ thuật "nhập yêu
cầu → ra truyện", thể loại/văn phong để mở.

**General requirements** (phần mềm phải làm được gì, chưa nói làm bằng cách
nào):
1. **Tạo yêu cầu truyện**: User nhập thể loại, thiết lập nhân vật (vai trò,
   tính cách, hoàn cảnh...), bối cảnh, độ dài mong muốn.
2. **Tìm cốt truyện phù hợp**: Hệ thống tìm trong kho 1000 cốt truyện nổi
   tiếng cốt truyện gần nhất với yêu cầu.
3. **Sinh truyện hoàn chỉnh**: Dựa trên cốt truyện tìm được + yêu cầu của
   user, tạo ra truyện hoàn chỉnh, đúng độ dài (±10%), mạch lạc.
4. **Quản lý tài khoản**: Đăng ký, đăng nhập, mỗi user có lịch sử các truyện
   đã tạo.
5. **Chỉnh sửa truyện**: User có thể yêu cầu (bằng ngôn ngữ tự nhiên) sửa
   bất kỳ phần nào của truyện đã tạo.
6. **Đánh giá**: User đánh giá độ phù hợp của cốt truyện được chọn, và đánh
   giá chất lượng truyện cuối cùng.
7. **Xuất truyện**: Tải truyện về dưới dạng file .txt/.md.
8. **Nhiều user dùng cùng lúc** không bị chặn/đợi nhau khi hệ thống đang
   sinh truyện.

**Scope (Out, giai đoạn này)**: thu thập/biên soạn dữ liệu thật cho 1000
cốt truyện (dùng mock), billing/phân quyền phức tạp, đa ngôn ngữ UI, mobile
app riêng, social features (share/comment/follow).

### How

Chỉ những quyết định đã chốt, phần còn lại để ở bước implementation plan:
- **Stack**: Backend Python + FastAPI, Frontend Vue.js, Database PostgreSQL.
- **Auth**: JWT.
- **Xử lý sinh truyện**: chạy nền (background task) + polling trạng thái
  job từ frontend, không block request — đáp ứng yêu cầu "nhiều user dùng
  cùng lúc" (mục 8).
- **Deploy**: chưa quan trọng ở giai đoạn này (cloud/VPS/bare-metal đều
  được), thiết kế không phụ thuộc nền tảng deploy cụ thể.

**Để quyết ở bước implementation plan**:
- Thuật toán matching cốt truyện (embedding similarity / LLM-based /
  tag-based).
- Provider LLM cụ thể (OpenAI/Anthropic/Gemini/khác).
- Chi tiết hạ tầng background job (FastAPI `BackgroundTasks` được chọn ở
  mức khái niệm; chi tiết triển khai cụ thể hơn khi cần).
- Data model / schema DB chi tiết.

## Trạng thái
Đã thống nhất Why/What (yêu cầu chung) theo khung Business Analysis.
Bước tiếp theo: viết implementation plan cho các quyết định kỹ thuật còn
mở ở phần How.