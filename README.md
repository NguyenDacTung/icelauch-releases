# Icelauch Releases — Kênh Tải Xuống Chính Thức (Windows, Android & Android TV)

**Phiên bản mới nhất:** `v1.2.18` (`versionCode 34`)

👉 **[Tải Bản Cài Đặt Mới Nhất Tại Trang Releases](https://github.com/NguyenDacTung/icelauch-releases/releases/latest)**

---

## 📦 Danh Sách Phiên Bản Phát Hành (Hỗ Trợ Tự Động Cập Nhật Riêng Từng Bản)

### 🖥️ Windows PC (64-bit)
- **`Icelauch-Setup-1.2.18.exe`** — Bản cài đặt đầy đủ (NSIS), tự động tạo shortcut và tự động cập nhật (`latest.yml`).
- **`Icelauch-Portable-1.2.18.exe`** — Bản di động chạy ngay không cần cài đặt.
- **`Icelauch_Lite.exe`** — Bản siêu nhẹ (Rust/Tauri v2, ~12MB), khởi động tức thì, tự động cập nhật riêng theo kênh Lite (`latest-lite.json`).

### 📱 Android Smartphone & Tablet
- **`Icelauch-phone.apk`** — Bản Tiêu Chuẩn tối ưu thao tác 1 tay, tràn viền Edge-to-Edge, tự động cập nhật bản Standard.
- **`Icelauch_Lite-phone.apk`** — Bản Siêu Nhẹ có thể cài song song độc lập với bản tiêu chuẩn, tự động cập nhật theo kênh Lite.
- **`Icelauch-universal.apk`** — Bản phổ quát dùng chung cho điện thoại và Android TV.

### 📺 Android TV / Smart TV / TV Box
- **`Icelauch-tv.apk`** — Giao diện 10-Foot Leanback, banner 16:9, điều khiển 100% bằng Remote (D-pad).

---

## ✨ Điểm Nổi Bật Trong Phiên Bản `v1.2.18`

- **Lịch Sử Xem Phim Riêng Từng Nguồn (`Ice KKP1` & `Ice NC` — FIFO 10 Phim/Nguồn):** Bổ sung nút **Lịch sử** ngay cạnh Danh sách phát trên cả PC và Điện thoại, tự động lưu tối đa 10 phim gần nhất cho từng nguồn độc lập (đồng bộ Cloud theo từng tài khoản, bấm vào mở xem tiếp đúng tập đang dở).
- **Khắc Phục Thanh Phát Nhạc `Ice YTM` & Trình Phát HLS Từ Lịch Sử:** Các nút Play/Pause/Tua và thanh thời gian của `Ice YTM` chạy mượt trên cả Electron PC và Web; sửa triệt để lỗi video HLS kẹt ở `0:00` khi mở nhanh từ Lịch sử.
- **Hoàn Thiện Tương Phản Giao Diện Sáng (`Solar` & `Aqua`):** Khắc phục dứt điểm lỗi chữ đen trên huy hiệu nền tối, chữ trắng trên nền trắng ở hộp nhập PIN và chữ xanh nhạt trên thanh điều hướng.

---

## 📌 Điểm Nổi Bật Từ `v1.2.17`

- **Kho Phim, Nhạc & Video Đa Nguồn (`Ice ADM`, `Ice KKP1`, `Ice NC`, `Ice YTM`, `Ice YTB`)** với danh sách phát riêng từng nguồn đồng bộ Cloud, đăng nhập `Ice YTB` 1 chạm bằng mã TV (QR + Sao chép mã + Mở trình duyệt trên Mobile), và nút thu nhỏ thanh phát nhạc thành Mini-Pill đồng bộ 9 giao diện Celestial.
