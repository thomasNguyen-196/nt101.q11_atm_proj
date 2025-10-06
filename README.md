# Ứng dụng Mã hóa Playfair & RSA - Môn An Toàn Mạng

Đây là một dự án Next.js được xây dựng cho môn học An Toàn Mạng (NT101.Q11.ATM). Ứng dụng này cung cấp một giao diện web để mã hóa và giải mã văn bản bằng hai thuật toán mật mã cổ điển và hiện đại: Playfair và RSA.

## Các công nghệ chính

- **Framework**: [Next.js](https://nextjs.org/)
- **Kiến trúc**: App Router
- **Build Tool**: Turbopack (thông qua `next dev --turbopack`)
- **Ngôn ngữ**: TypeScript
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **UI**: React

## Chức năng

- **Trang Playfair**: Cho phép người dùng nhập một khóa và một đoạn văn bản để mã hóa hoặc giải mã theo thuật toán Playfair. Giao diện sẽ hiển thị ma trận 5x5 được tạo từ khóa.
- **Trang RSA**: Cung cấp chức năng tạo cặp khóa Public/Private từ hai số nguyên tố P và Q. Người dùng có thể sử dụng cặp khóa này để mã hóa và giải mã văn bản.

## Khởi chạy dự án

Để chạy ứng dụng ở môi trường development, hãy làm theo các bước sau:

1. **Cài đặt dependencies:**
   ```bash
   npm install
   ```

2. **Chạy development server với Turbopack:**
   ```bash
   npm run dev
   ```

3. **Mở ứng dụng:**
   Mở trình duyệt và truy cập [http://localhost:3000](http://localhost:3000) để xem kết quả.