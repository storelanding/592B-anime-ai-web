# AI Anime Stories

Trang tĩnh tiếng Anh cho ứng dụng Android của PIXAI STUDIO. Mở trực tiếp `index.html`. Website dùng HTML, CSS và ảnh WebP trong `assets/`.

## Triển khai từ thư mục gốc

- Vercel — Add New → Project → import repo. Chọn Other, để trống Build Command, Output Directory là `.`. Gắn tên miền ở Settings → Domains.
- Cloudflare Pages — Workers & Pages → Create → Pages → Connect to Git → chọn repo. Chọn None, để trống Build Command, Output Directory là `/`. Gắn tên miền ở Custom domains.

Dùng đúng tên miền website nhà phát triển khai báo trên Google Play. Kiểm tra các đường dẫn sau khi triển khai.

- `https://<tên miền>/app-ads.txt` hiện chỉ có dòng chú thích. Cần cấu hình mã quảng cáo trước khi xác minh.
- Privacy Policy URL là `https://<tên miền>/policies.html`.
- Data deletion URL là `https://<tên miền>/policies.html#delete-data`.

## Bảo trì

`site.json` lưu metadata và nguồn ảnh. Khi có URL Google Play hoặc package name, cập nhật metadata và thêm nút tải ở header, hero và cuối trang. HTML không tự đọc JSON. Xác nhận thông tin Premium trước khi thêm bảng gói.

Lệnh tùy chọn `./gradlew :app:assembleDebug` chạy kiểm tra liên kết nội bộ, email, biến mẫu, ảnh và app-ads.txt rồi sao chép site vào `app/build/preview/`. Đây là bản xem thử web. Hosting không cần chạy lệnh này.
