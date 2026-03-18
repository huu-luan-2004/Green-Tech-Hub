# Quy trình Git Flow cho dự án Green Tech Hub (GTH)

## 1. Khởi tạo repo trong thư mục `green-tech-hub`

```bash
cd green-tech-hub
git init
```

## 2. Cấu hình `.gitignore`

Đã tạo sẵn file `.gitignore` với các mục:
- `.vscode/`
- `node_modules/`
- `dist/`
- `.DS_Store`, `Thumbs.db`

## 3. Chiến lược nhánh (branches)

- Nhánh chính: `main` – chứa code ổn định.
- Nhánh tính năng:
  - `feature/landing-page` – phát triển giao diện Landing Page.
  - `feature/contact-form` – phát triển form liên hệ.

Lệnh tạo nhánh:

```bash
# Đặt tên branch chính là main
git branch -M main

# Tạo nhánh tính năng landing page
git checkout -b feature/landing-page

# Sau khi hoàn thành giao diện landing page
git checkout main
git merge feature/landing-page

# Tạo nhánh tính năng contact form
git checkout -b feature/contact-form
# ... phát triển, commit ...
git checkout main
git merge feature/contact-form
```

## 4. Quy tắc commit (kèm mã Issue từ Jira)

- Mỗi commit nên gắn với 1 issue trên Jira (ví dụ `GTH-1`, `GTH-2`, ...).
- Cú pháp gợi ý:

```bash
git add .
git commit -m "GTH-1: build hero section and navbar"
```

Ví dụ khác theo đề bài:

```bash
git commit -m "GTH-1: add footer and social media icons"
```

## 5. Kết nối repo local với GitHub/GitLab

Ví dụ tạo repo online tên `GTH-Project-2026` rồi kết nối:

```bash
git remote add origin https://github.com/<username>/GTH-Project-2026.git

git push -u origin main
```

Sau đó các nhánh feature push lên:

```bash
git push -u origin feature/landing-page
```

## 6. Pull Request (PR) / Code Review (theo SCM User Stories)

- Tạo PR từ `feature/...` vào `main` trên GitHub/GitLab.
- Mô tả PR gồm:
  - Mã issue Jira liên quan (vd: `GTH-5`).
  - Nội dung thay đổi chính.
- Sau khi review xong → **Merge** vào `main`.

Tài liệu này có thể được dùng làm nội dung cho phần II.1 "Quy trình Git Flow" trong báo cáo.