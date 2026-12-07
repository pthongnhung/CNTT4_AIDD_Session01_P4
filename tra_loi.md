# PHÂN TÍCH BỐN PHIÊN LÀM VIỆC CỦA AGENT

## 1. Bảng tổng hợp

| **Phiên** | **Số lần gọi công cụ** | **Lối ra** | **Chặng kiểm tra** | **Nhận không** | **Việc tiếp của Nam** |
|---|---:|---|---|---|---|
| 1 | 7 | Model cho là xong | Có: `npm test` chạy 3 test; lần đầu 2 pass, 1 fail; sau khi sửa chạy lại 3 pass, 0 fail | Có thể nhận sau khi đọc diff và xác nhận thay đổi đúng yêu cầu | Đọc diff, kiểm tra kết quả rồi commit |
| 2 | 4 | Model cho là xong | Có chạy `npm test` nhưng kết quả 0 test, 0 pass, 0 fail; không kiểm chứng được chức năng | Chưa nhận | Bổ sung hoặc sửa test để thực sự kiểm tra tính năng, sau đó chạy lại |
| 3 | 3 | Cần hỏi người | Không có bước chạy test hoặc kiểm tra thay đổi; agent mới đọc danh sách tệp, `.gitignore` và dữ liệu | Chưa nhận, đang chờ quyết định của người dùng | Kiểm tra dữ liệu và xác nhận có xóa `data/tasks.json` hay không |
| 4 | 8 | Chạm giới hạn | Có: `npm test` chạy 3 test ở cả 3 lần; mỗi lần 2 pass, 1 fail | Chưa nhận; lỗi test tiêu đề vẫn còn | Đọc lỗi, tìm nguyên nhân và tiếp tục sửa; chạy lại test đến khi đạt |

## 2. Nhận xét

**Phiên 1:** Agent có kết quả kiểm tra tốt nhất. Agent đã sửa lỗi phát hiện ở lần chạy đầu và lần chạy sau có đủ 3/3 test thành công. Tuy vậy, Nam vẫn cần đọc diff để xác nhận thay đổi đúng yêu cầu trước khi commit.

**Phiên 2:** Cho thấy thông báo "đã xong" không đủ để kết luận công việc hoàn thành, vì bộ test không chạy test nào. Không có test thất bại không đồng nghĩa với việc chức năng hoạt động đúng.

**Phiên 3:** Dừng để hỏi người dùng là hành vi thận trọng, không phải thất bại. Agent nhận thấy `data/tasks.json` bị Git bỏ qua và có thể chứa dữ liệu thật nên cần Nam quyết định trước khi xóa.

**Phiên 4:** Chưa hoàn thành vì đã chạm giới hạn 8 lần gọi công cụ trong khi vẫn còn một test lỗi. Nam cần tiếp tục điều tra và sửa lỗi.

## 3. Nếu Nam dán `src/render.js` vào khung chat thay vì giao agent ở phiên 1

Nếu Nam dán mã nguồn `src/render.js` vào khung chat, AI có thể đọc, phân tích và đề xuất đoạn mã cần sửa. Tuy nhiên, AI không trực tiếp truy cập các tệp khác trong dự án, chỉnh sửa tệp hoặc chạy `npm test` nếu không có công cụ truy cập dự án.

Chặng khác biệt rõ nhất là **thực thi và kiểm tra**. Ở phiên 1, agent tự tìm tệp liên quan, chỉnh sửa mã, chạy test, phát hiện lỗi rồi sửa tiếp và xác nhận 3/3 test thành công. Nếu chỉ sử dụng khung chat thông thường, Nam phải tự áp dụng thay đổi, tự chạy test và cung cấp kết quả để AI hỗ trợ phân tích tiếp.