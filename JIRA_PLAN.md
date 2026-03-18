# Kế hoạch quản lý dự án trên Jira - Green Tech Hub (GTH)

## 1. Thông tin Project
- **Project Name**: Green Tech Hub
- **Project Key**: GTH
- **Project Type**: Scrum Software Project

## 2. Issue types
- Epic
- Story
- Task
- Bug
- Sub-task

## 3. Workflow chuẩn
Trạng thái (Status) cho tất cả issue types (trừ Sub-task có thể đơn giản hơn nếu cần):
- To Do
- In Progress
- Code Review
- Testing
- Done

Board columns tương ứng:
- **To Do** → cột "To Do"
- **In Progress** → cột "In Progress"
- **Code Review** → cột "Code Review"
- **Testing** → cột "Testing"
- **Done** → cột "Done"

## 4. Cấu trúc Epics (theo đề bài)
1. **Foundation & Infrastructure** – Thiết lập môi trường phát triển và cấu trúc Git.
2. **Web Interface (Frontend)** – Xây dựng giao diện Landing Page quảng bá dự án.
3. **Source Control Management** – Quản lý phiên bản và đồng bộ mã nguồn lên Cloud.

## 5. User Stories mẫu theo đề bài

**EPIC: Web Interface (Frontend)**
- Story 1: Là một khách truy cập, tôi muốn xem các giải pháp công nghệ xanh để hiểu về giá trị của dự án.
- Story 2: Là một đối tác tiềm năng, tôi muốn để lại thông tin liên hệ để nhận tư vấn.

**EPIC: Source Control Management**
- Story 3: Là một developer, tôi muốn quản lý mã nguồn theo nhánh để tránh xung đột khi làm việc nhóm.

## 6. Phân rã công việc (Task & Sub-task) cho Story 2

Ví dụ với **Story 2 – Để lại thông tin liên hệ** (thuộc Epic Web Interface):
- **Task 1:** Thiết kế Form liên hệ (Họ tên, Email, Lời nhắn).
- **Task 2:** Viết mã Validation cho Form (Kiểm tra định dạng Email).
- **Sub-task:** Tích hợp CSS cho trạng thái Success/Error của Form.

## 7. (Tuỳ chọn) Nội dung chi tiết khác

Các phần Backlog đầy đủ, Sprint chi tiết, gợi ý sử dụng Jira và Product Backlog mở rộng có thể được trình bày thêm trong báo cáo nếu giảng viên yêu cầu, nhưng để sát với đề bài, tài liệu này chỉ giữ lại:
- Thông tin Project.
- Danh sách 3 Epic chính.
- 3 User Story mẫu.
- Phân rã Task & Sub-task cho Story 2.

