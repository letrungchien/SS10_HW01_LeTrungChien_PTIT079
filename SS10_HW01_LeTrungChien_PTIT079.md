# ĐÁNH GIÁ NĂNG LỰC TƯ DUY CHỌN LỌC CÔNG CỤ AI PHÙ HỢP

## Chủ đề: Antigravity vs VSCode + Copilot trong phân tích nghiệp vụ từ mã nguồn lớn

## 1. Đáp án lựa chọn

**Phương án tối ưu: B**

> Khởi tạo workspace trong Antigravity, index toàn bộ thư mục Guai-api và sử dụng prompt yêu cầu AI đóng vai trò System Analyst để tổng hợp Use Case SRS.

---

# 2. Lý do lựa chọn phương án B

## 2.1. Có khả năng hiểu toàn bộ ngữ cảnh hệ thống

* Antigravity cho phép index toàn bộ source code của dự án.
* AI có thể đọc được mối liên hệ giữa:

    * Controller
    * Service
    * Repository
    * Security Filter
    * JWT Authentication
* Điều này giúp AI hiểu được toàn bộ luồng nghiệp vụ thay vì chỉ từng đoạn mã riêng lẻ.

---

## 2.2. Phù hợp với mục tiêu của Session 10

Session 10 tập trung vào:

* Phân tích hệ thống bằng AI.
* Khai thác ngữ cảnh lớn (Large Context).
* Sinh tài liệu SRS từ source code.
* Tư duy System Analyst.

Antigravity phát huy đúng những điểm mạnh này vì:

* Hiểu kiến trúc dự án.
* Theo dõi luồng gọi hàm.
* Phân tích liên kết giữa nhiều file.
* Chuyển đổi code thành tài liệu nghiệp vụ.

---

## 2.3. Giảm thất thoát ngữ cảnh (Context Loss)

Khi AI được truy cập toàn bộ project:

* Không bỏ sót bước xử lý.
* Không bỏ sót validation.
* Không bỏ sót bảo mật JWT.
* Không bỏ sót exception.

Nhờ đó tài liệu SRS sinh ra gần với hệ thống thực tế hơn.

---

## 2.4. Sinh tài liệu ở mức nghiệp vụ

Prompt yêu cầu:

* Pre-conditions
* Main Flow
* Exceptions

AI sẽ tập trung vào:

* Người dùng làm gì.
* Hệ thống phản hồi thế nào.
* Điều kiện xảy ra lỗi.

Thay vì giải thích từng dòng code.

---

# 3. Phân tích phương án A

## Mô tả

Mở từng file trong VSCode và dùng Github Copilot Chat để giải thích.

---

## Ưu điểm

* Dễ sử dụng.
* Phù hợp khi đọc một hàm hoặc một class.
* Hỗ trợ lập trình viên hiểu code.

---

## Hạn chế

### a. Mất ngữ cảnh hệ thống

Copilot chỉ thấy:

* File đang mở.
* Đoạn code được chọn.

Nó không thấy được:

* Luồng API.
* Service khác.
* Repository liên quan.
* Security Filter.

---

### b. Tốn thời gian

Người dùng phải:

* Mở từng file.
* Chọn từng đoạn.
* Hỏi nhiều lần.
* Tự tổng hợp.

---

### c. Rủi ro sai nghiệp vụ

AI có thể:

* Hiểu đúng từng đoạn code.
* Nhưng không hiểu được quy trình thanh toán hoàn chỉnh.

Do đó tài liệu SRS có thể thiếu bước hoặc sai thứ tự.

---

## Context Loss của phương án A

* Mỗi câu hỏi là một ngữ cảnh riêng.
* AI không nhớ đầy đủ các đoạn trước.
* Người dùng phải tự kết nối thông tin.

Đây là dạng thất thoát ngữ cảnh theo từng file.

---

# 4. Phân tích phương án C

## Mô tả

Copy thủ công 5 file Java vào ChatGPT hoặc Gemini.

---

## Ưu điểm

* Dễ thực hiện.
* Không cần cài đặt công cụ.
* AI vẫn có thể phân tích.

---

## Hạn chế

### a. Giới hạn số lượng ngữ cảnh

Nếu dự án lớn:

* Không thể copy toàn bộ.
* Chỉ chọn vài file.

Điều này dễ bỏ sót:

* Filter.
* Service phụ.
* Validation.
* Xử lý lỗi.

---

### b. Phụ thuộc người dùng

Người dùng phải tự xác định:

* File nào liên quan.
* File nào quan trọng.

Nếu chọn thiếu thì AI phân tích sai.

---

### c. Không cập nhật theo project

Khi code thay đổi:

* Phải copy lại toàn bộ.
* Dễ dùng nhầm phiên bản.

---

## Context Loss của phương án C

* Chỉ những file được dán mới được AI nhìn thấy.
* Các dependency khác bị mất.
* AI không truy vết được luồng thực thi thật của hệ thống.

Đây là dạng thất thoát ngữ cảnh do cắt giảm dữ liệu đầu vào.

---

# 5. Kết luận

| Phương án | Đánh giá       | Lý do                                              |
| --------- | -------------- | -------------------------------------------------- |
| A         | Không tối ưu   | Chỉ hiểu từng đoạn code, dễ mất ngữ cảnh           |
| B         | Tối ưu nhất    | Hiểu toàn bộ hệ thống, sinh SRS chính xác          |
| C         | Chấp nhận được | Phụ thuộc người dùng chọn file, dễ thiếu thông tin |

