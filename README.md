# Hướng dẫn triển khai Chatbot Zalo tự động với n8n

## Yêu cầu hệ thống
- Node.js
- ngrok
- n8n

## Các bước cài đặt

### 1. Chuẩn bị môi trường
1. Cài đặt Node.js và ngrok
2. Kiểm tra cài đặt bằng lệnh:
   ```
   node -v
   ngrok -v
   ```

### 2. Cài đặt và khởi động n8n
1. Tạo thư mục mới:
   ```
   mkdir <tên-thư-mục>
   cd <tên-thư-mục>
   ```
2. Cài đặt n8n:
   ```
   npm install -D n8n@latest
   ```
3. Khởi động n8n:
   ```
   npx n8n start
   ```

### 3. Cấu hình ngrok
1. Tạo domain trên ngrok
2. Chạy ngrok để tạo tunnel:
   ```
   ngrok http --url=https://example.ngrok-free.app 5678
   ```

### 4. Cấu hình Chatbot Zalo
1. Đăng nhập vào giao diện n8n
2. Import file workflow từ `My workflow.json`
3. Tạo chatbot trên Zalo Developer Portal
4. Lấy API Token từ Zalo và cập nhật vào workflow:
   - Thay thế `<BOT_TOKEN>` trong URL request
   - Ví dụ: Nếu token là "123", URL sẽ là `https://bot-api.zapps.me/bot123/sendMessage`
5. Kích hoạt workflow
6. Kiểm tra chatbot bằng cách gửi tin nhắn test

![Demo Chatbot Zalo](img/z6967535355918_8c0e327be03c5e50cc739c67d2db397c.jpg)

>[!IMPORTANT]
>Lưu ý: Cần chạy đồng thời 2 terminal
>1. Terminal 1: `npx n8n start`
>2. Terminal 2: `ngrok http --url=https://example.ngrok-free.app 5678`
