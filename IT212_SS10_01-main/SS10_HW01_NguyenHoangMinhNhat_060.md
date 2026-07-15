# Bài làm: Lựa chọn công cụ AI để phân tích nghiệp vụ từ dự án mã nguồn lớn

## Đáp án

**Chọn: Phương án B – Sử dụng Antigravity (version 1.23+) để index toàn bộ dự án Guai-api và phân tích toàn bộ luồng xử lý.**

---

# Lý do lựa chọn phương án B

## 1. Phù hợp nhất với bài toán phân tích hệ thống lớn

- Logic Checkout không nằm trong một file duy nhất mà trải dài qua nhiều tầng:
  - Controller
  - Service
  - Repository
  - Security Filter (JWT)
  - DTO
  - Entity
  - Exception Handler (nếu có)

- Antigravity được thiết kế để làm việc với **toàn bộ codebase**, không chỉ từng đoạn code riêng lẻ.

- AI có thể hiểu được mối liên hệ giữa các thành phần thay vì chỉ giải thích từng file độc lập.

---

## 2. Giữ được ngữ cảnh (Context) của toàn bộ hệ thống

Sau khi index project, AI có thể:

- tìm endpoint `/api/v1/checkout`
- lần theo lời gọi method (Call Graph)
- hiểu dependency giữa các lớp
- hiểu luồng xác thực JWT trước khi vào Controller
- theo dõi Service gọi Repository nào
- biết exception được xử lý ở đâu

=> Đây chính là điều cần thiết để viết tài liệu SRS.

---

## 3. Có khả năng tổng hợp nghiệp vụ thay vì chỉ giải thích code

Prompt yêu cầu:

> "Act as a System Analyst"

AI sẽ chuyển từ góc nhìn:

> Developer

sang

> Business/System Analyst

để sinh ra:

- Preconditions
- Main Flow
- Exceptions
- Business Rules

đúng định dạng SRS.

Đây là điểm mạnh mà Session 10 hướng tới:
> AI hiểu toàn bộ hệ thống để sinh tài liệu nghiệp vụ.

---

## 4. Tận dụng đúng sức mạnh của Antigravity

Antigravity có khả năng:

- Index toàn bộ source code
- Semantic Search
- Cross-file Analysis
- Dependency Analysis
- Code Graph Understanding
- Large Context Window

Do đó AI không cần người dùng phải chỉ ra từng file liên quan.

---

## 5. Giảm công sức thủ công

Chỉ cần:

- Index project
- Đưa một prompt duy nhất

AI sẽ tự:

- tìm endpoint
- đọc Service
- đọc Repository
- đọc Security Filter
- tổng hợp Use Case

Tiết kiệm rất nhiều thời gian so với việc đọc từng file.

---

# Lý do loại trừ phương án A (VSCode + GitHub Copilot)

## Ưu điểm

- Phù hợp để hiểu từng đoạn code nhỏ.
- Hỗ trợ giải thích code ngay trong IDE.
- Hữu ích khi debug hoặc refactor.

---

## Hạn chế

### 1. Mất ngữ cảnh toàn hệ thống

Copilot chủ yếu phân tích:

- file hiện tại
- đoạn code đang bôi đen

Nó không tự động hiểu toàn bộ:

- Controller
- Service
- Repository
- Security Filter

nếu người dùng không cung cấp đầy đủ.

---

### 2. Người dùng phải tự tổng hợp

Sau mỗi file cần hỏi:

- File A làm gì?
- File B làm gì?
- File C làm gì?

Cuối cùng người dùng vẫn phải:

- đọc
- ghi chú
- ghép logic

=> AI chỉ hỗ trợ giải thích, chưa hỗ trợ tổng hợp nghiệp vụ.

---

### 3. Dễ bỏ sót luồng xử lý

Ví dụ:

Checkout có thể gọi:

```
CheckoutController
    ↓
CheckoutService
    ↓
InventoryService
    ↓
CouponService
    ↓
PaymentService
    ↓
OrderRepository
```

Nếu người dùng quên mở:

- CouponService

thì tài liệu SRS sẽ thiếu mất bước áp dụng mã giảm giá.

---

### 4. Không khai thác đúng thế mạnh của bài học Session 10

Session 10 tập trung vào:

- AI Workspace
- Codebase Understanding
- Cross-file Reasoning

Trong khi Copilot chủ yếu hỗ trợ lập trình trong phạm vi IDE.

---

# Lý do loại trừ phương án C (Copy code vào ChatGPT/Gemini)

## Ưu điểm

- Dễ thực hiện.
- Không cần cài đặt công cụ.
- AI vẫn có thể sinh tài liệu SRS nếu dữ liệu đầy đủ.

---

## Hạn chế

### 1. Nguy cơ thất thoát ngữ cảnh (Context Loss) rất lớn

Người dùng chỉ copy:

- 5 file Java

Nhưng Checkout thực tế có thể còn liên quan:

- JWT Filter
- SecurityConfig
- DTO
- Entity
- Mapper
- Validation
- Exception Handler
- Utility
- Configuration

Nếu thiếu một file, AI sẽ không biết phần logic đó tồn tại.

---

### 2. Dễ vượt giới hạn Context Window

Các dự án lớn có thể gồm:

- hàng chục file
- hàng nghìn dòng code

Việc copy toàn bộ vào ChatGPT/Gemini:

- mất thời gian
- dễ vượt giới hạn token
- AI có thể bỏ sót hoặc rút gọn nội dung.

---

### 3. Phụ thuộc hoàn toàn vào người dùng

Người dùng phải tự xác định:

- file nào liên quan
- thứ tự copy
- đoạn nào quan trọng

Nếu chọn sai file thì AI cũng đưa ra tài liệu sai hoặc thiếu.

---

### 4. Không cập nhật khi mã nguồn thay đổi

Mỗi lần code thay đổi:

- phải copy lại toàn bộ

Trong khi Antigravity chỉ cần re-index workspace.

---

# So sánh tổng quan

| Tiêu chí | Phương án A (Copilot) | Phương án B (Antigravity) | Phương án C (ChatGPT/Gemini) |
|-----------|------------------------|----------------------------|-------------------------------|
| Hiểu toàn bộ codebase | ❌ | ✅ | ⚠️ Phụ thuộc dữ liệu copy |
| Theo dõi luồng nhiều file | ⚠️ Hạn chế | ✅ | ⚠️ Hạn chế |
| Giữ ngữ cảnh hệ thống | ❌ | ✅ | ❌ |
| Tự sinh tài liệu SRS | ⚠️ Một phần | ✅ | ⚠️ Có nhưng dễ thiếu |
| Rủi ro Context Loss | Cao | Thấp | Rất cao |
| Phù hợp dự án lớn | ❌ | ✅ | ❌ |
| Khai thác đúng nội dung Session 10 | ❌ | ✅ | ❌ |

---

# Kết luận

**Phương án tối ưu là Phương án B (Antigravity).**

Lý do:

- Có khả năng index toàn bộ dự án và phân tích ở cấp độ codebase.
- Giữ được đầy đủ ngữ cảnh của hệ thống, hạn chế tối đa thất thoát ngữ cảnh (context loss).
- Theo dõi được luồng xử lý xuyên suốt từ Controller → Service → Repository → Security Filter.
- Tự động tổng hợp logic nghiệp vụ thành tài liệu SRS theo đúng vai trò của một System Analyst.
- Phát huy đúng sức mạnh của công cụ được học trong Session 10: phân tích mã nguồn lớn bằng AI Workspace và Cross-file Reasoning.