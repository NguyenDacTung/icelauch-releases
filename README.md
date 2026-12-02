# Icelauch Releases — Kênh Tải Xuống Chính Thức (Windows, Android & Android TV)

**Phiên bản mới nhất:** `v1.2.19` (`versionCode 35`)

👉 **[Tải Bản Cài Đặt Mới Nhất Tại Trang Releases](https://github.com/NguyenDacTung/icelauch-releases/releases/latest)**

---

## 📦 Danh Sách Phiên Bản Phát Hành (Hỗ Trợ Tự Động Cập Nhật Riêng Từng Bản)

### 🖥️ Windows PC (64-bit)
- **`Icelauch-Setup-1.2.19.exe`** — Bản cài đặt đầy đủ (NSIS), tự động tạo shortcut và tự động cập nhật (`latest.yml`).
- **`Icelauch-Portable-1.2.19.exe`** — Bản di động chạy ngay không cần cài đặt.
- **`Icelauch_Lite.exe`** — Bản siêu nhẹ (Rust/Tauri v2, ~12MB), khởi động tức thì, tự động cập nhật riêng theo kênh Lite (`latest-lite.json`).

### 📱 Android Smartphone & Tablet
- **`Icelauch-phone.apk`** — Bản Tiêu Chuẩn tối ưu thao tác 1 tay, tràn viền Edge-to-Edge, tự động cập nhật bản Standard.
- **`Icelauch_Lite-phone.apk`** — Bản Siêu Nhẹ có thể cài song song độc lập với bản tiêu chuẩn, tự động cập nhật theo kênh Lite.
- **`Icelauch-universal.apk`** — Bản phổ quát dùng chung cho điện thoại và Android TV.

### 📺 Android TV / Smart TV / TV Box
- **`Icelauch-tv.apk`** — Giao diện 10-Foot Leanback, banner 16:9, điều khiển 100% bằng Remote (D-pad).

---

## ✨ Điểm Nổi Bật Trong Phiên Bản `v1.2.19`

- **Đồng Bộ Cloud-First Tuyệt Đối Cho Banner Ghim & Căn Chỉnh Ảnh Game:** Khắc phục triệt để lỗi PC cũ tự ghi đè ngược lên Cloud làm mất căn chỉnh ảnh Game hoặc mất danh sách banner phim/game đã ghim khi khởi động lại app; ẩn hoàn toàn bản ghi cấu hình hệ thống nội bộ khỏi danh sách playlist người dùng.
- **Tối Ưu Bố Cục Header / Thanh Tác Vụ Trái / Footer (PC & Mobile):** Thanh Header PC chống xuống dòng trên cửa sổ hẹp; gom điều hướng phụ trang Giải Trí (`Ice KKP1`, `Ice NC`, `Ice YTB`...) vào **Thanh Tác Vụ Trái** thu gọn kiểu YouTube trên PC và ngăn kéo trượt ẩn hoàn toàn trên Mobile; bổ sung Header né cụm camera giọt nước/đục lỗ trên điện thoại và Footer cuối trang giúp thanh phát nhạc không che nội dung.
- **Tương Thích Android WebView Cũ & Sửa Vòng Lặp Cập Nhật Bản Lite:** Nâng cấp tầng gọi API phim (`Ice KKP1`, `Ice NC`) qua HTTP native và trình phát HLS dự phòng native giúp phát phim mượt trên các máy Android 11/12; nhận diện chuẩn gói `com.icelauch.lite` để bản Android Lite tự cập nhật đúng tệp `Icelauch_Lite-phone.apk`.

---

## 📌 Điểm Nổi Bật Từ `v1.2.18` & `v1.2.17`

- **Lịch Sử Xem Phim Riêng Từng Nguồn (`Ice KKP1` & `Ice NC` — FIFO 10 Phim/Nguồn)** đồng bộ Cloud, hoàn thiện tương phản giao diện sáng (`Solar` & `Aqua`), kho đa nguồn (`Ice ADM`, `Ice KKP1`, `Ice NC`, `Ice YTM`, `Ice YTB`), đăng nhập `Ice YTB` 1 chạm bằng mã TV, và thu nhỏ thanh phát nhạc thành Mini-Pill đồng bộ 9 giao diện Celestial.
