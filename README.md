# Korean Master – bản cá nhân Android (PWA)

## Mục tiêu
Bản web-app cài được lên Android từ Chrome, không cần Floot, không cần tài khoản máy chủ trả phí. Sau khi được mở lần đầu và cache thành công, phần giao diện và nội dung đã có sẽ mở lại được khi offline.

## Tình trạng nội dung – đọc kỹ
- Bài 1: Hangeul cơ bản – đã có nội dung.
- Bài 2: Phát âm – đã có nội dung.
- Bài 3–20: mới là khung lộ trình, CHƯA có bài học hoàn chỉnh.
- Gia sư AI, đồng bộ đám mây, ghi âm/chấm phát âm tự động: chưa tích hợp.
- Giọng đọc dùng TTS tiếng Hàn có sẵn trên Android/Chrome; không phải file thu âm người bản ngữ. Muốn nghe offline, cần cài dữ liệu giọng Hàn trên thiết bị nếu Android hỗ trợ.

## Cách đưa lên mạng miễn phí bằng GitHub Pages
Cần một tài khoản GitHub miễn phí. Không cần nhập thẻ để dùng GitHub Pages cho repository public.

1. Tải file ZIP và giải nén trên máy tính (hoặc điện thoại có ứng dụng giải nén).
2. Đăng nhập GitHub, tạo repository mới, ví dụ `korean-master` và chọn **Public**.
3. Chọn **Add file → Upload files**, tải toàn bộ NỘI DUNG bên trong thư mục `korean_master_pwa` lên repository (đảm bảo `index.html` nằm ngay ở thư mục gốc repository, không nằm trong một thư mục con).
4. Chọn **Settings → Pages**.
5. Ở **Build and deployment**, chọn **Deploy from a branch**; Branch `main`, folder `/(root)`; bấm **Save**.
6. Đợi GitHub tạo trang. Địa chỉ thường có dạng `https://TEN-TAI-KHOAN.github.io/korean-master/`.
7. Mở đường dẫn đó bằng Chrome trên Android, chờ tải trang hoàn tất và mở menu ⋮ → **Install app** hoặc **Add to Home screen**.

## Cài trên Android
- Dùng Chrome, không dùng trình duyệt trong ứng dụng mạng xã hội.
- Phải mở URL HTTPS do GitHub Pages cấp; PWA không cài trực tiếp bằng cách mở file HTML trong thư mục.
- Nếu Chrome chưa hiện nút cài: tải lại trang, mở menu ⋮ và chọn **Install app / Add to Home screen**.

## Dữ liệu cá nhân
Từ đã lưu và tiến độ học được lưu trong bộ nhớ trình duyệt trên thiết bị. Xóa dữ liệu trang web hoặc gỡ dữ liệu Chrome có thể làm mất chúng. Bản này chưa đồng bộ sang máy khác.

## Chạy thử trên máy tính
Trong thư mục dự án chạy:
```bash
python -m http.server 8000
```
Sau đó mở `http://localhost:8000`.

## Chi phí
- Mã nguồn PWA: không mất phí.
- GitHub Pages: có thể dùng miễn phí cho repository public.
- Không cần mua Floot hoặc gói hosting tháng cho phương án này.
- Không bao gồm chi phí mạng di động/Wi-Fi của người dùng.

## Cấu trúc
- `index.html`: màn hình ứng dụng.
- `styles.css`: giao diện dark mode.
- `app.js`: bài học và logic ứng dụng.
- `manifest.webmanifest`: cấu hình cài đặt PWA.
- `sw.js`: cache app shell để hỗ trợ offline.
- `assets/`: icon ứng dụng.


## Nội dung Bài 01–02 (bản biên soạn lại)
- Bài 01: hệ thống Hangul; 14 phụ âm cơ bản; 5 phụ âm căng; 10 nguyên âm cơ bản; 11 nguyên âm ghép; cấu tạo khối âm tiết; nhận biết 받침; hướng dẫn luyện viết; bài tự kiểm tra.
- Bài 02: khẩu hình; đối lập phụ âm; 7 âm cuối đại diện; 11 겹받침; nối âm; 비음화; 유음화; 된소리되기; 거센소리되기; 구개음화; luyện nhịp và câu.
- Audio MP3 đi kèm: 5 mục từ/câu, mỗi mục có bản chậm và bản thường. Các mục còn lại dùng giọng đọc tiếng Hàn sẵn có trên trình duyệt nếu thiết bị hỗ trợ.
- Nguồn đối chiếu quy tắc: 국립국어원 – 한국어 어문 규범/표준 발음법; tài liệu hướng dẫn giáo viên 세종한국어 1–4, phần 예비편.
- Lưu ý: Phiên âm Latin là gợi nhớ gần đúng; phát âm mẫu và điều kiện biến âm cần được học cùng mặt chữ và ngữ cảnh.
