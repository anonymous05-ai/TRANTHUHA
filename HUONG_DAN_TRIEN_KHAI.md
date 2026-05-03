# Hướng dẫn Triển khai EduBot AI (Luminance) lên GitHub & Vercel/Netlify

Dự án này được xây dựng bằng **React + Vite + Tailwind CSS** và sử dụng **Google Gemini API**. Dưới đây là các bước để bạn đưa ứng dụng từ AI Studio lên chạy online.

---

## Bước 1: Tải mã nguồn về máy
1. Trong giao diện AI Studio, chọn biểu tượng **Settings (Cài đặt)** hoặc menu xuất hiện ở góc (tùy phiên bản).
2. Chọn **Export to GitHub** (đưa thẳng lên kho lưu trữ của bạn) hoặc **Download ZIP** (tải về máy tính).

---

## Bước 2: Chạy ứng dụng dưới máy cục bộ (Local)
1. Giải nén tệp ZIP (nếu bạn tải về).
2. Mở thư mục dự án bằng **VS Code** hoặc terminal.
3. Cài đặt các thư viện cần thiết:
   ```bash
   npm install
   ```
4. Tạo tệp `.env` ở thư mục gốc (ngang hàng với `package.json`):
   ```env
   GEMINI_API_KEY="DÁN_KHÓA_API_CỦA_BẠN_VÀO_ĐÂY"
   ```
5. Chạy thử nghiệm:
   ```bash
   npm run dev
   ```
   Mở trình duyệt theo địa chỉ `http://localhost:3000`.

---

### Cách 1: Chạy dưới máy tính (Local) - CẦN LƯU Ý
Nếu bạn tải về máy, hãy làm đúng các bước này để tránh lỗi:
1. **ĐỔI TÊN THƯ MỤC:** Đổi tên thư mục dự án thành tên không dấu, không khoảng trắng (Ví dụ: `edubot-ai`). **KHÔNG ĐỂ** tên có dấu `&` hay tiếng Việt.
2. Mở VS Code -> File -> Open Folder -> Chọn thư mục đã đổi tên.
3. Mở Terminal (Ctrl + `).
4. Chạy lệnh: `npm install` (Để cài đặt thư viện).
5. Tạo file `.env` ở thư mục gốc và dán: `VITE_GEMINI_API_KEY=AIzaSyBwsD1TcdSoNZ6zmO8mcSo6IfPdVdV5COY`
6. Chạy lệnh: `npm run dev`.

### Cách 2: Triển khai lên Netlify (Khuyên dùng nếu không thạo GitHub)
1. Trong Terminal chạy: `npm run build`.
2. Kéo thả thư mục `dist` vào [Netlify Drop](https://app.netlify.com/drop).
3. Vào **Site Configuration > Environment Variables** để thêm `VITE_GEMINI_API_KEY`.

### Lưu ý về Micro và Loa:
- Ứng dụng sử dụng API của trình duyệt (`SpeechRecognition` và `SpeechSynthesis`).
- **HTTPS:** Bạn **phải** chạy trên HTTPS (hoặc localhost) thì micro mới hoạt động. Các trang như GitHub Pages, Netlify đều hỗ trợ HTTPS mặc định.
- **Quyền:** Khi mới mở web, hãy cho phép trình duyệt truy cập Micro khi được hỏi.

## Bước 3: Triển khai lên GitHub Pages (Dùng cho Static Site)
Để ứng dụng chạy đúng trên GitHub Pages, tôi đã cấu hình `base: './'` trong tệp `vite.config.ts`. 

**LƯU Ý QUAN TRỌNG:** Khi tải lên GitHub, bạn phải đảm bảo có thư mục tên là `.github` (thư mục này thường bị ẩn). Nếu không có thư mục này, GitHub Actions sẽ không chạy (Tab Actions sẽ trống trơn).

1. Đẩy toàn bộ code lên GitHub (bao gồm cả thư mục ẩn `.github`).
2. Vào **Settings > Secrets and variables > Actions** -> Nhấn **New repository secret**.
   - Name: `GEMINI_API_KEY`
   - Secret: `AIzaSyBwsD1TcdSoNZ6zmO8mcSo6IfPdVdV5COY`
3. Vào **Settings > Pages**.
4. Tại **Build and deployment > Source**, hãy chọn **GitHub Actions**.
5. Kiểm tra tab **Actions**, đợi quy trình "Deploy to GitHub Pages" chạy xong (hiện dấu tích xanh ✅).
6. Quay lại **Settings > Pages** để lấy link web chính thức. Link sẽ có dạng: `https://<ten-user>.github.io/<ten-repo>/`

### Đối với Vercel:
1. Đẩy mã nguồn lên một repository trên **GitHub**.
2. Truy cập [Vercel.com](https://vercel.com) và đăng nhập bằng GitHub.
3. Chọn **Add New > Project**, tìm đến repository của bạn và nhấn **Import**.
4. **QUAN TRỌNG (Cấu hình API Key):** 
   - Tại phần **Environment Variables**, nhập:
     - **Key**: `GEMINI_API_KEY`
     - **Value**: (Dán khóa API của bạn vào)
5. Nhấn **Deploy**.

---

## Bước 4: Triển khai lên GitHub Pages (Thủ công hơn)
Nếu bạn chọn GitHub Pages, bạn cần sử dụng **GitHub Actions** để tự động build.

1. Vào repository trên GitHub > **Settings** > **Secrets and variables** > **Actions**.
2. Nhấn **New repository secret**.
   - Name: `GEMINI_API_KEY`
   - Secret: (Dán khóa API)
3. Bạn cần một file workflow `.github/workflows/deploy.yml` (nếu chưa có) để GitHub tự động lấy khóa này khi đóng gói (build) ứng dụng.

---

## Lưu ý về bảo mật (CỰC KỲ QUAN TRỌNG)
- **KHÔNG** bao giờ dán trực tiếp API Key vào trong mã nguồn (file .tsx).
- Luôn sử dụng biến môi trường qua `process.env.GEMINI_API_KEY` (như tôi đã cài đặt sẵn trong `vite.config.ts`).
- Tệp `.env` đã được liệt kê trong `.gitignore` để không bị đẩy lên GitHub công khai.

Chúc bạn triển khai thành công trợ lý giáo dục của mình!
