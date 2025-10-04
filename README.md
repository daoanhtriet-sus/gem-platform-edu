# 💎 Nền tảng Gem AI Giáo dục (Tên Tạm thời: Gem Platform Edu)

![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)
![GitHub](https://img.shields.io/badge/GitHub-Actions-2674FA.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

## 🎯 Mục tiêu Dự án

Xây dựng một nền tảng web nơi các Admin/Giáo viên có thể tạo, quản lý và chia sẻ các **"Gem" (Trợ lý AI tùy chỉnh)**, được tinh chỉnh để hỗ trợ việc học tập theo các môn học và cấp lớp cụ thể. Đối tượng mục tiêu là cộng đồng học sinh/giáo viên.

## ✨ Chức năng Cốt lõi

1.  **Xác thực:** Đăng nhập an toàn qua tài khoản Google/Education.
2.  **Admin Dashboard:** Quản lý User và tạo/chỉnh sửa các Gem với **System Prompts** chi tiết.
3.  **Thư viện Gem:** Cho phép người dùng khám phá và lọc Gem theo **Môn học** và **Lớp**.
4.  **Tương tác AI:** Giao diện trò chuyện trực quan với lịch sử được lưu trữ.

## 🛠️ Công nghệ Sử dụng

* **Backend:** Python (Flask/Django)
* **Database:** PostgreSQL (Khuyến nghị)
* **Frontend:** HTML, CSS, JavaScript (có thể dùng React/Vue/Svelte)
* **AI Service:** [Tên API của AI bạn chọn, ví dụ: Google Gemini API, OpenAI API]

## 🚀 Hướng dẫn Cài đặt & Khởi chạy

### 1. Backend Setup

```bash
# Vào thư mục backend
cd backend

# Tạo và kích hoạt môi trường ảo
python3 -m venv venv
source venv/bin/activate  # Trên Windows dùng: venv\Scripts\activate

# Cài đặt các thư viện
pip install -r requirements.txt