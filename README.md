# Icelauch - Trình Quản Lý Game & Rạp Giải Trí Đa Nền Tảng (Windows, Mobile & Android TV)

**Phiên bản phát hành:** 
- 🖥️ **Windows PC (Standard & Lite):** `v1.2.42`
- 📱 **Android Điện Thoại (Standard & Lite):** `v1.2.42` (Mã phiên bản build: `versionCode 58`)
- 📺 **Android TV Edition (Độc lập `com.icelauch.tv`):** `v1.2.42` (Mã phiên bản build: `versionCode 58` — Đồng nhất số phiên bản với PC/Điện thoại, giữ nguyên ứng dụng độc lập & kênh Auto-Update riêng `latest-tv.json`)

**Hệ điều hành hỗ trợ:** 
- 🖥️ **Windows 10 / 11 (64-bit)** (Bản Cài Đặt NSIS Setup, Bản Di Động Portable & Bản Siêu Nhẹ Rust/Tauri Lite)
- 📱 **Android Smartphone & Tablet** (Bản Standard APK & Bản Lite APK cài song song tối ưu tràn viền Edge-to-Edge)
- 📺 **Android TV / Smart TV / TV Box / Máy Chiếu Android** (Bản APK độc lập 10-Foot Leanback, Native Media3 ExoPlayer, hỗ trợ 100% Remote D-pad)  
**Công nghệ nền tảng:** Electron + Rust Tauri v2 (Lite) + Capacitor 8 + React 19 + TypeScript + Vite + Tailwind CSS v4 + Supabase Cloud + 7-Zip Engine

---

## 1. Hướng Dẫn Lấy File Cài Đặt & Trải Nghiệm Thực Tế

### Cách 1: Tải file đóng gói sẵn từ GitHub Releases (Khuyên dùng)
Bạn chỉ cần truy cập trang GitHub Releases công khai của dự án để tải file cài đặt:
👉 **[Tải Bản Cài Đặt Icelauch Mới Nhất Trên GitHub Releases](https://github.com/NguyenDacTung/icelauch-releases/releases)**

Tại trang Releases, bạn sẽ có đầy đủ các file cài đặt tương ứng với từng thiết bị (mỗi phiên bản đều hỗ trợ **tự động cập nhật riêng biệt**):
- **`Icelauch-Setup-1.2.42.exe` (Windows PC Tiêu Chuẩn):** Bộ cài đặt 1-chạm (hỗ trợ cập nhật âm thầm 100% trong ứng dụng không bật cửa sổ cài đặt ngoài), tự động tạo shortcut Desktop/Start Menu và tự động cập nhật (`latest.yml`).
- **`Icelauch-Portable-1.2.42.exe` (Windows Portable):** 1 file duy nhất chạy ngay không cần cài đặt.
- **`Icelauch_Lite.exe` (Windows Siêu Nhẹ - Rust/Tauri v2):** Dung lượng nhỏ (~12MB), khởi động tức thì, tự động cập nhật theo kênh Lite (`latest-lite.json`).
- **`Icelauch-phone.apk` (Android Điện Thoại - Bản Tiêu Chuẩn):** File APK tối ưu thao tác chạm 1 tay, cử chỉ vuốt mượt mà và tự động cập nhật bản Standard.
- **`Icelauch_Lite-phone.apk` (Android Điện Thoại - Bản Siêu Nhẹ):** Cài song song độc lập với bản tiêu chuẩn, tự động cập nhật theo kênh Lite.
- **`Icelauch-tv.apk` (Android TV / TV Box / Máy Chiếu — Bản Độc Lập `v1.2.42`):** Ứng dụng Android TV độc lập (`com.icelauch.tv`), điều khiển 100% bằng Remote TV (D-pad), tích hợp Native Media3 ExoPlayer, **Tiện Ích phòng khách (`IceCast`, `IceKaraoke`, `IceAmbient`, `IceDrop`)**, **Mode Giao Diện Sự Kiện Noel & Năm Mới**, đăng nhập nhanh bằng Mã 6 số/QR và tự động cập nhật theo kênh riêng (`latest-tv.json`).
- **`Icelauch-universal.apk` (Android Phổ Quát):** File APK dùng chung cho thiết bị Android.

---

## 2. Các Nâng Cấp Nổi Bật Trong Phiên Bản v1.2.42 (Quản Trị Bật/Tắt 8 Thể Loại Nguồn Cloud cho Admin, 12 Nguồn Giải Trí Mới Ưu Tiên Tiếng Việt + Khiên Bảo Mật Chống Quảng Cáo Vi Phạm, Bida 3D 4 Mức Đồ Họa 30–120 FPS + Hiệu Chỉnh Lực Chuẩn Thực Tế & Sửa Mất Tia Vàng, Đồng Bộ Cloud Rank Minigame & Tối Ưu Trang Chủ 60fps)

- **Bảng Quản Trị Bật/Tắt Nguồn Giải Trí Cloud Cho Admin (PC • Mobile • Android TV) & Sửa Lỗi Nhảy Nguồn:**
  - Admin có thể bật/tắt mọi nguồn giải trí (đủ 8 thể loại: *Phim, Nhạc, Bóng đá, TV, Sách nói, Podcast, Truyện tranh, Truyện chữ*) ngay trong Cài đặt mà không cần sửa mã nguồn, kèm nút ẩn/hiện cả nhóm, kiểm tra nguồn sống và đồng bộ tức thì lên Cloud.
  - Khi nguồn bị tắt, nguồn tự ẩn khỏi Bộ chọn nguồn, `IceWatch`, Bộ chọn Chia sẻ và Android TV; các thẻ đã chia sẻ trước đó vẫn giữ nguyên dữ liệu lịch sử/playlist nhưng hiển thị trạng thái *"Tạm thời không thể truy cập"*. Khi toàn bộ nguồn của 1 thể loại bị tắt, thể loại đó tự ẩn khỏi thanh công cụ trái trên cả 3 thiết bị.
  - Khắc phục triệt để lỗi nhảy ngược nguồn giải trí khi thoát và mở lại ứng dụng.
- **Mở Rộng 12 Nguồn Giải Trí Mới Ưu Tiên Tiếng Việt Kèm Khiên Bảo Mật (0 Lộ Dữ Liệu Người Dùng):**
  - **Phim:** `Ice Lồng Tiếng` & `Ice Thuyết Minh` (đầy đủ lịch sử xem, tiến độ & Playlist Cloud trên PC/Mobile/TV; giữ nguyên Mini-Player khi duyệt nguồn khác và nút Phóng to quay đúng tab/nguồn gốc).
  - **Âm Nhạc:** `Ice Zing` (tự động dự phòng mượt sang `Ice NCT` / `Ice YTM`) & `Ice Audius` (đa máy chủ dự phòng) kèm đầy đủ Playlist Cloud trên PC/Mobile và phát trực tiếp trên Android TV.
  - **Bóng Đá & Truyền Hình:** `Ice Sport VN`, `Ice Sport Global`, `Ice Match VN` (Trực tiếp BLV VN, Phát lại Full Trận 90' & Highlight, sửa triệt để lỗi chuyển nguồn trên PC/Mobile/TV) và `Ice TV All-in-One` kèm **đồng bộ Cloud Kênh TV yêu thích**.
  - **Sách Nói, Podcast & Truyện:** `Ice Audio VN`, `Ice Talk VN`, `Ice Komi` & `Ice LightNovel` kế thừa đầy đủ Tủ truyện/Playlist/Tiến độ Cloud; toàn bộ nguồn đi qua **Khiên bảo mật** chặn quảng cáo cá độ/18+/popup độc hại và gỡ sạch cookie/token người dùng.
- **Nâng Cấp Bida 3D (4 Mức Đồ Họa 30–120 FPS, Công Bằng Cơ Chế, Biên Độ Lực Thực Tế & Sửa Tia Vàng):**
  - Bổ sung 4 mức chất lượng đồ họa lưu riêng từng thiết bị (`Thấp 30 FPS`, `Trung bình 60 FPS`, `Cao 60 FPS`, `Cực cao 120 FPS`) cho cả PC và Điện thoại.
  - Sửa lỗi substep 30 FPS đảm bảo tốc độ & cơ chế **công bằng 100%** ở mọi mức đồ họa, mở rộng biên độ kéo cơ (~250px) & đường cong tốc độ chuẩn thực tế (`p^1.75`, `MU_ROLL 0.0185`) đồng nhất PC = Mobile, và sửa triệt để lỗi mất đường ngắm mô phỏng màu vàng do Frustum Culling.
- **Đồng Bộ Cloud Rank Minigame & Tối Ưu Giao Diện PC:**
  - Đồng bộ 2 chiều điểm Elo & cấp bậc Rank Minigame theo tài khoản trên Cloud giữa mọi thiết bị; sửa thanh phát nhạc `MiniPlayer` PC không còn chồng chéo nút; tối ưu cuộn dọc Trang Chủ PC mượt 60fps; và chỉ đánh giá điểm cấu hình khi Game PC thực sự đã có thông số tối thiểu/đề xuất.

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.41 (Hệ Thống Bạn Bè · Chat Riêng · Kênh Thoại 0đ & Chia Sẻ Minigame Khóa Cấp Bậc, Hệ Thống 21 Cấp Rank Chuẩn Valorant + Animation Thăng/Tụt Hạng + Forfeit & Minigame Performance Mode, Chuẩn Hóa Bida 3D PC/Mobile + Kiểm Toán 7 Lỗi Vật Lý/Luật, 11 Tiện Ích Offline Mới + Game Boost & Cấu Hình Steam)

- **Hệ Thống Bạn Bè, Chat Riêng & Kênh Tích Hợp Thoại `IceVoice` (0đ Realtime Broadcast):**
  - Nhắn tin thời gian thực 0ms không polling DB, hỗ trợ gửi ảnh nén tối ưu & tệp nhỏ trực tiếp, tệp/ảnh dung lượng lớn tự động tạo thẻ nhận qua **`IceDrop P2P`** kèm ảnh xem trước và xác nhận 2 chiều; sao chép/lưu ảnh về máy trên cả PC & Mobile.
  - Quản trị Kênh đầy đủ (đổi tên, mã mời mới, kích/cấm/mở cấm & cấm chat có thời hạn), thông báo trong ứng dụng & ngoài hệ thống (Windows/Android, cho phép hẹn giờ bật lại), bong bóng chat nổi và **Chia sẻ Game / Phim (chọn nguồn động `Ice ADM`, `Ice KKP1`, `Ice Dub`, `Ice YTB`) / Nhạc (`Ice YTM`, `Ice NCT`) / Tiện ích / Minigame** (tự khóa quyền mở đối với tài khoản chưa đủ cấp bậc).
- **Hệ Thống 21 Cấp Rank Chuẩn Valorant (7 Bậc × 3 Cấp I · II · III), Elo FIDE, Forfeit & Tối Ưu FPS/RAM Minigame:**
  - Thiết kế bộ **21 huy hiệu Rank riêng biệt** (từ *Sắt* đến *Cao Thủ*, phân hóa cấu trúc cấp I → II → III trên cùng chất liệu), hiện ngay góc thẻ Minigame sau khi đã thi đấu, xem bảng mốc điểm chi tiết ngay trong sảnh chờ và **animation chuyển đổi icon khi Thăng/Tụt hạng** ngay trong hộp thoại kết thúc trận.
  - Áp dụng công thức **Elo FIDE + Pairwise đa thứ hạng** cho toàn bộ Minigame (phân biệt Online PvP / Bot Lv1–5 chống cày điểm / Bida thưởng `+25%` khi tắt tia ngắm & giảm dần điểm thắng đến `+0` ở bậc Cao Thủ nếu bật tia ngắm), bổ sung hộp thoại xác nhận **Thoát trận / Làm ván mới = Tính Thua (Forfeit)** và **Minigame Performance Mode** (tạm ngủ hiệu ứng nền & dọn RAM cache khi vào trận, vẫn giữ nguyên Nhạc nền & IceVoice).
- **Chuẩn Hóa Bida 3D Đồng Nhất 100% PC ↔ Điện Thoại & Kiểm Toán Vật Lý:**
  - Nâng trần lực lên `8.8 m/s`, tăng độ mịn con lăn tỉ mỉ lên `1/24×` (chế độ siêu mịn `1/12×`), viết lại hàm bắt lực đẩy cơ chuẩn xác không hụt lực khi dừng tay, bổ sung **Giữ `R` + cuộn chuột chỉnh Độ cao cơ (`0°–35°`)** trên PC, thu gọn nút Áp phê Mobile chỉ còn icon, thêm **Adaptive DPR & Shadow-Map 30Hz** chống tụt FPS và sửa triệt để 7 lỗi vật lý/luật (`Spin-Induced Throw`, chống đặt đè bi khi lỗi, luật đề-pa ≥ 2 bi chạm băng, đồng bộ Online 2 chiều).
- **11 Tiện Ích Offline 0đ Mới, Game Boost 2 Cấp, Cấu Hình Steam & Sửa Lỗi Cốt Lõi:**
  - Bổ sung 11 tiện ích mới (`IceConvert`, `IceText OCR+STT`, `IceCompare`, `IceRename`, `IceColorPick`, `IceBoard`, `IceAudioLab`, `IceDiagram`, `IceCrypt`, `IceMetadata`, `IceSnippet`), `IceIsland` Native Win32 siêu nhẹ, tìm kiếm tiện ích thông minh tức thì theo mô tả, **Game Boost 2 cấp** dọn RAM khi chơi Game PC, **Cấu hình Game chuẩn Steam + Kiểm tra máy chơi được không (0–100 điểm)**, ghi chú phiên bản tách riêng PC/Mobile/TV và sửa triệt để tất cả các nút Lưu (Thư viện / Yêu thích) đồng bộ Cloud, đăng nhập đa định dạng & đặt lại mật khẩu qua Admin.

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.40 (Chơi Online Siêu Nhanh WebRTC P2P UDP + Tự Phục Hồi, Bida 3D Âm Thanh Rơi Lỗ & Đối Thủ Thoát Phòng, Tiện Ích Mới `IceScan`, Tái Cấu Trúc `IceDocs` & `IceIsland` Kiểu PixelPerch PC-Only, `IceDrop` Lưu Tất Cả, Tối Giản Mobile & Cập Nhật PC Âm Thầm 100%)

- **Kiến Trúc Online WebRTC P2P UDP Trực Tiếp (`⚡P2P`) + Tự Phục Hồi Cho Toàn Bộ 21 Minigame:**
  - Nâng cấp toàn bộ tầng mạng Minigame sang **WebRTC P2P DataChannel qua UDP làm kênh chính** (kênh `ice_rel` đảm bảo thứ tự cho cú đánh/lượt chơi + kênh `ice_fast` không nghẽn cổ chai TCP cho ngắm cơ 30Hz & bi lăn 15Hz), tự động rơi về WebSocket dự phòng khi gặp tường lửa 4G và **tự động nâng cấp lại `⚡P2P` mỗi 6 giây** kèm bộ đệm ICE Candidate & lọc chống ping ảo >1000ms.
  - **Bida 3D:** Bổ sung **âm thanh bi rơi vào lỗ 3 lớp** (va miệng lỗ, nảy rổ lưới, máng đáy) trên cả PC & Điện thoại, tối ưu hiệu năng WebGL mượt mà, nhãn trạng thái siêu gọn cho điện thoại (`⚡P2P 18ms` / `🌐WS 190ms`) và **hộp thoại khi đối thủ thoát phòng** cho phép chuyển mượt sang **Tiếp tục đánh với Bot** hoặc **Thoát phòng**.
- **Hoàn Thiện Bố Cục, Bản Đồ & Độ Mượt 3 Boardgame (`Cờ Tỷ Phú`, `Cuộc Đua Sao Chổi`, `Siêu Thú Ngân Hà`) & Sửa Điều Hướng Quay Lại:**
  - Triệt tiêu chồng chéo cụm nút Menu/Toàn màn hình & hộp thông báo không cần cuộn, thay 4 ảnh góc to Cờ Tỷ Phú bằng huy hiệu isometric gọn, khóa đúng tỷ lệ bản đồ `1.52:1` chuẩn PC cho Siêu Thú Ngân Hà và tối ưu FPS trên Mobile.
  - Sửa triệt để nút **Quay lại** & **Breadcrumb** trên cả PC (kể cả `Mouse4`) và Android Back: quay đúng từng cấp `Đang chơi → Phòng chờ → Danh sách Minigame` và `Công cụ → Nhóm tiện ích → Tiện ích`.
- **Tiện Ích Mới `IceScan` & Nâng Cấp Hệ Sinh Thái Tiện Ích Offline (`IceDocs`, `IceIsland`, `IceDrop` & Mobile Tối Giản):**
  - **`IceScan` (Scan Nhiều Ảnh → PDF / Word / Ảnh — PC & Mobile):** Chụp camera liên tiếp hoặc chọn nhiều ảnh cùng lúc, 4 bộ lọc scan rõ nét, cắt gọn viền, xoay & sắp xếp trang, xuất **Gộp chung 1 tệp** hoặc **Xuất riêng từng tệp** và **Gửi thẳng sang `IceDocs`** trong 1 chạm.
  - **`IceDocs`:** Bỏ toàn bộ sửa chữ trực tiếp trên PC & Mobile, tập trung vào **Xem nguyên bản** và **Quản lý trang PDF** (sắp xếp trang Lên/Xuống, chế độ Lưới sắp xếp, xoay 90°, xóa, ghép PDF, chuyển Word ↔ PDF).
  - **`IceIsland` (Chỉ dành cho PC — Làm lại theo cảm hứng PixelPerch):** Cụm Dynamic Island 6 tab nổi cạnh trên màn hình Windows: **Media + sóng âm**, **File Shelf kéo thả tệp thật**, **Lịch sử Clipboard Windows**, **Hẹn giờ đếm ngược**, **Điều khiển Âm lượng / Độ sáng / CPU-RAM** và **Ghi chú nhanh** (ẩn hoàn toàn trên Mobile & TV).
  - **`IceDrop` & Tối Giản Mobile:** Thêm thanh **Lưu tất cả**, huy hiệu **`✓ Đã lưu`** và giữ nút **Lưu lại** cho phép tải lại bất kỳ lúc nào; tối giản hoàn toàn giao diện nhóm Tiện ích trên điện thoại (gỡ toàn bộ 5 hàng nút thừa khi đã vào nhóm).
- **Cập Nhật PC Âm Thầm 100% Trong Ứng Dụng:** Chuyển bộ cài Windows sang `oneClick` + `quitAndInstall(true, true)` giúp toàn bộ quá trình tải, cài đặt bản mới và khởi động lại diễn ra trọn vẹn bên trong giao diện Icelauch mà không bật cửa sổ cài đặt ngoài.

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.39 (Siêu Phẩm `Bida 3D` Cross-Play PC & Điện Thoại, Mời Nhanh Bạn Bè Vào Phòng Online + Vé Mời Vượt Cấp Bậc, Kiến Trúc Online Lai WebSocket + REST Tự Phục Hồi, Đại Tu `Cuộc Đua Sao Chổi` & `Siêu Thú Ngân Hà` + Hệ Sinh Thái Tiện Ích Offline & Khóa Tải Bảo Trì)

- **Siêu Phẩm Minigame 3D `Bida 3D (Real Pool)` — Cross-Play Online PC ↔ Điện Thoại:**
  - **Đồ họa 3D WebGL sắc nét (`Three.js`):** Bàn bida chuẩn WPA 2:1 khoét 6 lỗ thật 3D, thành băng & cổ lỗ mượt, 16 viên bi phủ bóng Clearcoat, 4 màu mặt bàn & 5 mẫu cây cơ kèm chỉ số thực tế (`Lực` / `Xoáy` / `Ngắm`), tối ưu `60fps` trên cả PC lẫn Điện thoại.
  - **Vật lý chính xác cao (`480Hz` + Continuous Swept TOI):** Hỗ trợ đầy đủ luật **8-Ball**, **9-Ball** và **Luyện Tập**, xoáy **Cule / Trô / Áp phê / Masse**, đẩy cơ trực tiếp bằng chuột (`Giữ Ctrl + Đẩy chuột`, `Giữ R` chỉnh Áp phê, `Alt` ẩn/hiện chuột, con lăn tinh chỉnh thép `E`) trên PC và **Rãnh đẩy ngón tay thật lực** + **Tự xoay ngang toàn màn hình** (tự khôi phục hướng dọc/ngang ban đầu khi thoát) trên Điện thoại.
  - **Hệ thống 4 tầm nhìn tùy chọn theo phòng** (mặc định tắt đường ngắm mô phỏng & 2 góc trần nhà để giữ tính chuyên nghiệp), âm thanh va chạm biến thiên theo lực, đồng hồ 45 giây đồng bộ 2 máy tự phạt lỗi hết giờ (Ball-in-Hand) và Bảng Xếp Hạng Elo.
- **Mời Nhanh Bạn Bè Vào Phòng Online & Kiến Trúc Online Lai (WebSocket + REST Tự Phục Hồi) Cho Toàn Bộ 21 Minigame:**
  - **Mời nhanh Bạn bè chỉ với 1 chạm:** Ngay trong Phòng chờ Online của mọi Minigame, bấm **Mời bạn** để gửi lời mời trực tiếp cho bạn bè đang Online/Offline kèm trạng thái trực tiếp (`Đã mời` / `Đã vào` / `Từ chối`).
  - **Thông báo lời mời nổi toàn ứng dụng & Vé mời 1 phiên vượt cấp bậc:** Người được mời nhận thông báo nổi ngay lập tức (kèm thanh đếm ngược 60s, nút **Chấp nhận** vào thẳng phòng & **Từ chối**) ở bất kỳ màn hình nào; **kể cả khi tài khoản chưa đủ cấp bậc vẫn vào phòng chơi bình thường** trong phiên được mời.
  - **Kiến trúc Online Lai bền bỉ:** Dùng chung 1 WebSocket duy nhất mỗi phòng có giám sát Heartbeat chống treo socket di động, tách hàng đợi ưu tiên (`shot`/`sync_state`) khỏi luồng ngắm cơ 30Hz và lớp dự phòng REST tự phục hồi giúp trận đấu không bao giờ bị đứng bàn hay mất đồng bộ giữa PC và Điện thoại.
- **Đại Tu Toàn Diện `Cuộc Đua Sao Chổi`, `Siêu Thú Ngân Hà` & `Cờ Tỷ Phú` (PC & Mobile):**
  - **Tái hiện sát nguyên tác 100%** với bộ thẻ minh họa đầy đủ, luồng can thiệp/phản ứng chuẩn xác, lịch sử diễn biến theo vòng/ngày, Bot AI nâng cấp riêng cho từng game, biểu đồ biến động tài chính Cờ Tỷ Phú và **bố cục Mobile hoàn toàn mới** (gom nút vào Combobox `⚙ Menu ▾`, ngăn trượt tay bài lớn dễ đọc, bàn chơi tràn ≥80% màn hình không cắt xén).
- **Tái Tổ Hợp Hệ Sinh Thái Tiện Ích Offline & Sửa Lỗi Cốt Lõi:**
  - Gom nhóm tiện ích gọn gàng (*Video, Ảnh, Office/PDF, Âm thanh, Tiện ích & Ví Bí Mật AES-256-GCM*), bổ sung xuất `.mp4` và sửa thanh tua cho `IceSnap`, thêm nút **Khóa nút tải bảo trì (Admin, đồng bộ Cloud)**, sửa lịch sử xem phim `Ice KKP1`/`Ice Dub`, sửa nút Chơi bị kẹt trạng thái trên PC và sửa triệt để tương phản giao diện Sáng/Tối.

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.38 (Mode Giao Diện Năm Mới Đếm Ngược + Lịch Dương/Âm Hằng Năm, Tối Ưu Noel 60fps & Chuyển Trang Chủ Tức Thì, Đại Tu 16 Minigame Tràn Viền + Phòng Chờ 2 Cột + `Cờ Tỷ Phú` 3D Isometric & `Tiến Lên` 3D Felt, Sửa Triệt Để Tải Game Ổ D: & `IceDM` Google Drive)

- **Mode Giao Diện Sự Kiện Năm Mới (`New Year` — PC, Mobile & Android TV) & Tối Ưu Noel `60fps`:**
  - **Phối màu Hoàng Gia Sapphire + Vàng Kim 24K (60/40):** Ảnh nền đêm pháo hoa vàng kim, pháo hoa Canvas tối ưu GPU, viền rực rỡ trên Header/Footer/Thẻ và **Đồng hồ đếm ngược đến Giao Thừa ở chính giữa Header** (tự chuyển lời chúc **Happy New Year** trong 7 ngày đầu năm và tự động quay về đếm ngược cho năm kế tiếp từ `08/01`).
  - **Tối ưu hiệu năng Mode Noel `60fps`:** Loại bỏ các hiệu ứng làm chậm khung hình trên PC, Mobile và TV; tắt hoàn toàn hiệu ứng lơ lửng toàn màn hình độc lập (chỉ gắn theo Mode Sự Kiện).
  - **Lịch Sự Kiện Hằng Năm (Dương Lịch & Âm Lịch) & Quản Trị Gọn Gàng:** Admin chọn ngày/tháng tự mở-đóng lặp lại hằng năm (hỗ trợ cả **Lịch Âm** cho Tết Nguyên Đán / Trung Thu) ngay trong Cài đặt; tách biệt hoàn toàn Mode Sự Kiện khỏi 9 chế độ Celestial; nút Header tự ẩn khi sự kiện tắt.
- **Đại Tu Hệ Sinh Thái Minigame (`IceBoard` — Phòng Chờ 2 Cột & 16 Game Tràn Viền Full-Bleed PC & Mobile):**
  - **Phòng Chờ 2 Cột Mới Cho Toàn Bộ 20 Minigame:** Sân khấu nhân vật Chibi sống động + Bảng thiết lập phòng chơi gọn gàng, hỗ trợ chọn nền bàn 6 màu (lưu bền vững qua mọi game) và chế độ **Xoay ngang toàn màn hình** trên điện thoại.
  - **Thiết kế lại toàn diện `Cờ Tỷ Phú` & `Tiến Lên Miền Nam`:**
    - **`Cờ Tỷ Phú`:** Bàn cờ kim cương giả lập 3D Isometric tràn 85% màn hình với 2 bản đồ Việt Nam (*Miền Tây* & *Đông Nam Bộ*), ô **Xuất Phát** ở đáy, công trình góc 3D & nhà mới mua nổi 3D, bảng mua/nâng cấp 4 cấp (*Nhà Cấp 4 → Dinh Thự*), mua lại đất đối thủ, xúc xắc 3D 6 mặt tung thực tế, quân cờ nhảy từng ô, đồng hồ đếm ngược 30 phút và bố cục **tối ưu riêng cho điện thoại**.
    - **`Tiến Lên Miền Nam` & 14 Minigame Bài / Cổ Điển / Dân Gian (`Uno`, `Tá Lả`, `Xì Dách`, `Mèo Nổ`, `Ma Sói`, `Codenames`, `Cờ Vua`, `Cờ Tướng`, `Caro`, `Cờ Vây 9×9`, `Othello`, `Cờ Cá Ngựa`, `Ô Ăn Quan`, `Cờ Gánh`):** Toàn bộ nâng cấp giao diện tràn viền Full-Bleed, bàn nỉ 6 màu, thanh công cụ nổi không chồng chéo nút và tối ưu vùng chạm trên Mobile.
- **Tối Ưu Tốc Độ, Điều Hướng & Sửa Lỗi Cốt Lõi PC / Mobile:**
  - **Chuyển Trang Chủ (Trang Game) tức thì & Cố định Kho Game ở cuối trang:** Loại bỏ hoàn toàn độ trễ 1–2s khi quay lại Trang Game và giữ vững thứ tự các kệ Tag + Kho Game.
  - **Sửa triệt để lỗi Tải Game ổ đĩa ngoài (`D:`) & `IceDM` Google Drive:** Tính dung lượng trống chính xác theo đúng phân vùng thư mục tải/giải nén; khắc phục lỗi tải nhầm trang HTML `<1s` trên link Google Drive lớn và chống crash app khi tải hàng loạt.
  - **Cải tiến Header, `IceIsland` & Cài đặt:** Thu gọn Header PC (đưa Bạn bè vào thẳng trang Cài đặt không mở popup hộp thoại, nút Admin & Tải xuống dạng icon gọn gàng), sửa lỗi bấm đúp vào nút trên Header bị thu phóng cửa sổ, sửa thanh đường dẫn trùng lặp & hỗ trợ nút hông chuột (`Mouse4`/`Mouse5`), giữ đúng nguồn phim đã chọn cục bộ khi khởi động lại, nâng cấp **`IceIsland`** (vạch siêu mảnh, đèn trạng thái Cam/Mic, chế độ chỉ hiện Island tiết kiệm tài nguyên) và cập nhật Bảng quyền lợi mới nhất.

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.37 (Hệ Thống Mode Giao Diện Sự Kiện & Mode Noel Rực Rỡ PC/Mobile/TV, Tối Ưu Tải Trang & Cuộn Mượt, Kết Nối Nhanh 1 Chạm Cùng Tài Khoản, `IceDocs` / `IceIsland` / `IcePet`, Nâng Cấp `IceAmbient` / `IceFocus` / `IceDeck` / `IceDM` & Quản Trị Cloud Toàn Diện)

- **Hệ Thống Mode Giao Diện Sự Kiện & Mode Giáng Sinh (`Noel` — PC, Mobile & Android TV):**
  - **Không gian Giáng Sinh rực rỡ (Crimson Velvet, Pine & Gold):** Ảnh nền rừng thông tuyết đêm & ngôi nhà gỗ ánh đèn ấm tích hợp offline, thanh Header Đỏ Nhung kèm dây đèn nháy đuổi 4 màu bao quanh 4 cạnh, dải ruy băng quà tặng góc trên phải các thẻ Game/Phim/Nhạc, thanh phát nhạc gậy kẹo chạy động + mũ Ông Già Noel, đồi tuyết Footer và tuyết rơi nhẹ `30fps` (tự tối ưu riêng cho PC, Mobile & Android TV chuẩn Chrome 74).
  - **Cơ chế quản trị sự kiện thông minh đồng bộ Cloud:** Miễn phí mọi bậc tài khoản khi sự kiện đang mở (hiện nút `🎄` bật/tắt nhanh trên Header); áp dụng tự động **đúng 1 lần duy nhất** khi Admin bật hoặc đến lịch hẹn (không ép lại khi người dùng đổi giao diện khác); tài khoản **Ultra** luôn bật được trong Hub Giao Diện kể cả khi sự kiện tắt.
  - **Lịch Tháng Trực Quan cho Admin trong Cài đặt:** Hiển thị đồng thời tất cả các mode sự kiện trên lịch tháng/năm, bấm chọn trực tiếp khoảng ngày tự mở/tự đóng lưu Cloud.
- **Tối Ưu Hiệu Năng Toàn App & Nâng Cấp 3 Tiện Ích Mới (`IceDocs`, `IceIsland`, `IcePet`):**
  - Tách tải lười (`React.lazy`) cho toàn bộ 21 tiện ích & 20 minigame, ảo hóa thẻ (`content-visibility: auto`) + `React.memo` giúp chuyển trang & cuộn mượt hơn rõ rệt.
  - **`IceDocs` (Xem, Chỉnh Sửa & Chuyển Đổi Word / Excel / PPT / PDF):** Xem & chỉnh sửa trực tiếp tài liệu văn phòng, chuyển đổi Word ↔ PDF ngay trên máy và hỗ trợ **"Mở bằng Icelauch"** trên Android.
  - **`IceIsland` (Cụm Dynamic Island Cho PC):** Hiển thị nổi gọn gàng trên màn hình Windows với điều khiển Media, Thả File nhanh, Hoạt động, Ghi chú & Gương soi nhanh.
  - **Kết Nối Nhanh 1 Chạm Cùng Tài Khoản (`InstantConnect`):** Bấm 1 chạm từ PC để tự động mở đúng tiện ích & kết nối thẳng tới điện thoại đang chạy Icelauch cùng tài khoản (hỗ trợ chọn đúng máy khi có nhiều điện thoại).
- **Nâng Cấp Sâu Tiện Ích & Quản Trị Cloud:**
  - **`IceAmbient` & `IceFocus`:** Nâng lên **24 âm thanh thiên nhiên thu thực** (tiếng tàu hỏa, đường phố, chim hót, suối chảy, dế đêm...) + fallback offline, **8 cảnh video nền thực lặp mượt**, thanh âm lượng tổng/tắt âm, ẩn đồng hồ/thời tiết, 5 kiểu đồng hồ tập trung, bảng Kanban & ma trận Eisenhower.
  - **`IceDeck` & `IceDM` & `IceWatch`:** Tối ưu độ trễ phím Win32 (`MapVirtualKey`) + 8 theme giao diện nút; `IceDM` bổ sung Tải hàng loạt & Hẹn giờ tải; `IceWatch` cập nhật nguồn `Ice Dub` mới.
  - **Quản trị hiển thị đồng bộ Cloud:** Admin chọn & sắp xếp kệ Tag thể loại trên Trang Game, quản lý **List Game Nổi Bật FIFO (tối đa 10 game)** kèm chỉnh tay, và thêm nút **Ẩn/Hiện 1 chạm + phân quyền cấp bậc tài khoản** cho từng Minigame & từng Tiện Ích.

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.36 (Hệ Sinh Thái `IceBoard` 20 Boardgame & Minigame 2D/2.5D + `IceBot AI` 5 Cấp Độ, Nguồn Phim `Ice Dub` Mới, Bộ 3 Tiện Ích Sáng Tạo `IceCut` / `IcePhoto` / `IceDM` & Sửa Sâu Đồng Bộ Cloud / HLS)

- **Hệ Sinh Thái `IceBoard` — 20 Boardgame & Minigame Độc Quyền (PC & Mobile 360px):**
  - Tích hợp ngay trong mục **Game** (chia nhóm rõ ràng kèm ảnh bìa đúng tỉ lệ thẻ game, nút gạt góc nhìn **2D / 2.5D** có quân cờ đứng thẳng + đổ bóng chân thực, chế độ chơi **1 mình với Bot AI**, **Pass & Play** trên 1 máy và **Chơi chung nhiều thiết bị** có kênh thoại tùy chọn).
  - **Tái hiện sát nguyên tác bộ Boardgame *Lớp Học Mật Ngữ: Cuộc Đua Sao Chổi*:** Đủ bản đồ Hành Tinh Cầu Vồng (20 Shop Nông/Công nghiệp 32 thùng hàng, Trường Học/Tốt Nghiệp, Siêu Thị, 5 Trạm Xe Buýt, 4 Vô Trường, 4 Hồi Phục Kỹ Năng, Balo ±1, Nổ Shop, Stop, Đi 3 Ô), 24 thẻ Nhân Vật 12 Cung Hoàng Đạo, 48 thẻ Trang Bị Đỏ/Xanh tỉ lệ 5:7 minh họa chi tiết theo đúng ý nghĩa lá bài, hỗ trợ **chọn đích danh người nhận hiệu ứng**, **khay bài đã đánh trong vòng**, **đánh lá Xanh bất cứ lúc nào** (kể cả hỗ trợ đồng đội / hủy bài vừa ra) và **Bot AI chuyên biệt** tính đường đa bước + xe buýt.
  - **Hệ thống `IceBot AI` 5 Cấp Độ & Giả Lập Chat Thông Minh:** Khung chấm điểm hành động (`GameContext` + `Utility Scorer`) kết hợp kho câu chat đa ngữ cảnh chống lặp, nâng cấp chuyên biệt cho **Ma Sói** (phản biện trực tiếp câu nói của người chơi theo thời gian thực).
  - **Quản Trị Quyền Xem 2 Tầng & Chuẩn Mobile `360px`:** Admin tùy chỉnh quyền xem (ẩn/hiện) theo cấp bậc tài khoản cho cả mục `IceBoard` và từng trò chơi (đồng bộ Cloud); tối ưu toàn bộ 20 trò chơi + `IceBoardMatchShell` (Header 2 hàng + 3 Tab dưới bàn chơi) không tràn ngang trên điện thoại `360px`, hỗ trợ mở rộng toàn màn hình PC và lưu **Bảng Xếp Hạng** qua từng ván.
- **Bộ 3 Tiện Ích Sáng Tạo & Tăng Tốc Mới (`IceCut` • `IcePhoto` • `IceDM`) & Nhớ Trang Giải Trí Cục Bộ:**
  - **`IceCut` (Edit Video & Video Collage 1–10 Video):** Hỗ trợ thanh Timeline chỉnh sửa trực tiếp, cắt ghép, chèn nhiều lớp chữ kéo thả có nền màu & nhân bản, chia lưới 1–10 video kèm kéo viền tùy chỉnh bố cục, chọn tỉ lệ khung hình & chất lượng xuất MP4/WebM chuẩn đồng nhất preview.
  - **`IcePhoto` (Chỉnh Sửa Ảnh Chuyên Nghiệp):** Chỉnh màu/bộ lọc, chèn chữ, kéo chọn vùng hiển thị theo tỉ lệ khung, khung cắt sát viền tự do & chọn chất lượng xuất, tối ưu cả PC toàn màn hình lẫn Mobile.
  - **`IceDM` (Trình Tăng Tốc Tải Tệp Đa Luồng):** Hỗ trợ tải nhiều luồng song song, tạm dừng/tiếp tục, tự phát hiện liên kết tải nhanh.
  - Tự động ghi nhớ trang Giải trí cuối cùng cục bộ trên từng máy (bao gồm cả nhóm ít nổi bật) và loại bỏ hiện tượng nháy màn hình khi lần đầu chuyển sang Tiện Ích / Cài Đặt.
- **Nguồn Phim Mới `Ice Dub`, Nâng Cấp Trình Phát HLS & Sửa Sâu Đồng Bộ Cloud / Xác Thực Thiết Bị:**
  - Bổ sung nguồn phim tích hợp **`Ice Dub`** (Phim Lồng Tiếng, Thuyết Minh, Anime & TV Shows) đầy đủ phân trang, tìm kiếm theo từ khóa/thể loại, trình phát HLS `.m3u8` + Embed dự phòng, lưu lịch sử & tiến độ đồng bộ Cloud theo tài khoản; tạm tắt mặc định **`Ice NC`** do máy chủ nhúng lỗi (Admin vẫn bật lại được).
  - **Nâng cấp bộ máy phát HLS (`Ice Dub` & `Ice KKP1`):** Thay watchdog cố định 8s bằng **Watchdog gia hạn theo tiến độ tải thực tế** (`MANIFEST_PARSED` / `LEVEL_LOADED` / `FRAG_LOADED`), hủy ngay khi có khung hình/buffer (`canplay` / `FRAG_BUFFERED`) chống rơi sớm sang Embed khi mạng chậm hoặc chạy trên trình duyệt, kèm retry mạng có backoff.
  - **Sửa triệt để lỗi Đồng bộ Cloud & Xác thực Thiết bị:** Chặn ghi đè danh mục Cloud khi khóa quyền Admin (khắc phục lỗi Banner & Game quay về bản cũ), nâng cấp lưu danh sách duyệt thiết bị sang cơ chế **trộn không phá hủy (non-destructive merge)** bảo toàn 100% thiết bị đã duyệt, và sửa lưu lịch sử xem phim `Ice KKP1` chuẩn xác theo từng tài khoản.

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.35 (Hệ Sinh Thái 15 Tiện Ích Toàn Diện, `IceDeck v2` Chuẩn PhoneBox `1–2ms`, Phân Tầng 5 Tiện Ích Chạy Ngầm + Khay Header, Đăng Nhập/Liên Kết Google & Khôi Phục Mật Khẩu Mọi Email, Nâng Cấp Giao Diện Xúc Giác Chuẩn 9 Celestial Themes)

- **Hoàn Thiện Hệ Sinh Thái 15 Tiện Ích Đa Nền Tảng (3 Đợt Nâng Cấp Lớn):**
  - **`IceWatch` (Xem Phim Chung + Call Tiếng):** Đồng bộ thời gian thực, kho phim 90% qua Portal `z-[9999]`, phản hồi Play/Seek `0ms`, nút lưu lịch sử cá nhân thủ công, kiểm soát mic chủ phòng.
  - **`IceFocus` (Pomodoro & Mục Tiêu Hôm Nay):** Checklist mục tiêu kèm hiệu ứng chúc mừng 100%, 12 kênh âm thanh tập trung Web Audio, chế độ **Zen Fullscreen** (`ESC` thoát).
  - **`IceAmbient` (Đồng Hồ & Không Gian Bàn Làm Việc — PC/Mobile/TV):** 8 mẫu đồng hồ, 8 bảng màu, phóng to `60%–300%`, nền động Canvas, tự ẩn nút & con trỏ chuột sau 10 giây.
  - **`IceDrop` Khám Phá LAN 1 Chạm (UDP `18997`):** Tự phát hiện thiết bị cùng Wi-Fi (PC, Điện thoại & Android TV Receiver), cô lập radar theo tài khoản & bạn bè.
  - **`IceTouch` (Chuột & Bàn Phím Tiếng Việt Không Dây):** Persistent Win32 Worker `1–2ms`, đa điểm 2 ngón cuộn/chuột phải, khóa điều khiển an toàn trên cả LAN WS & WebRTC.
  - **`IceClip` (Clipboard Đám Mây Đa Thiết Bị):** Đồng bộ 2 chiều, tự dọn theo hạn `24h / 7 ngày / 30 ngày`, xóa sạch Cloud 1 chạm.
  - **`IceStats` (Giám Sát Phần Cứng PC & Màn Hình Phụ ĐT):** Biểu đồ CPU/RAM, ổ đĩa, tốc độ mạng, top tiến trình chiếu trực tiếp sang điện thoại.
  - **`IceTools` (6 Bộ Công Cụ 100% Offline):** Nén/Đổi ảnh hàng loạt, Ghép/Tách PDF & Ảnh→PDF thực (`pdf-lib`), QR Studio (Wi-Fi/vCard/Link/Quét Camera), Tạo mật khẩu mật mã học, Bảng màu + Hút màu màn hình (`EyeDropper`), Đổi đơn vị & Định dạng JSON.
  - **`IceFiles` (Truy Cập Tệp PC Từ Xa An Toàn):** Bảo mật Whitelist thư mục, mặc định Chỉ xem & Tải (`Read-Only`), chốt chặn `403` khi dừng chia sẻ, phát xem trước video/nhạc `HTTP Range 206` siêu nhanh qua LAN + dự phòng WebRTC.
  - **`IceSnap` (Chụp Chú Thích Mosaic Blur & Quay Màn Hình Bền Vững):** Chụp màn hình PC/Android với công cụ Mũi tên, Khung, Làm mờ Mosaic che mật khẩu, Crop; quay màn hình PC/Android MP4 bền vững với **Hình tròn giọt lỏng bung 4 nút** (Tạm dừng, Dừng & Lưu, Ẩn hẳn Stealth, Mở lại IceSnap — bật `setContentProtection(true)` chống lọt clip trên Windows).
  - **`IceCast` & `IceKaraoke` Nâng Cấp:** `IceCast` hỗ trợ âm thanh hệ thống PC + bật/tắt chạm điều khiển chuột PC trực tiếp lúc đang chiếu; `IceKaraoke` thêm đổi tông thời gian thực `-6..+6` bán cung và mở Beat MP3/MP4 cục bộ.
- **Làm Lại Hoàn Toàn `IceDeck v2` Theo Kiến Trúc PhoneBox:**
  - Chuyển toàn bộ phím media, tổ hợp đa phím, gõ tiếng Việt, **Thanh trượt Âm lượng / Độ sáng Windows** và **Tắt tiến trình treo** (có danh sách bảo vệ tiến trình hệ thống) sang **Persistent Win32 Worker (`1–2ms`)** kèm gói xác nhận **`deck_ack`** rung & báo xanh/đỏ tức thì về điện thoại.
  - Hỗ trợ lưới linh hoạt `1×1 / 2×1 / 2×2`, vuốt ngang đa trang, khám phá PC LAN 1 chạm UDP `18997`, chế độ xoay ngang toàn màn hình và **Quy tắc tự chuyển trang theo ứng dụng đang mở trên PC (Rules)**.
- **Kiến Trúc 2 Tầng Tiện Ích Chạy Ngầm & Đồng Bộ Cloud 2 Chiều Chuẩn:**
  - Phân rõ **5 tiện ích hỗ trợ chạy ngầm** (`IceSnap`, `IceClip`, `IceFocus`, `IceFiles`, `IceStats`) hiển thị gọn trên **Khay Tiện Ích Chạy Ngầm ở Header** (mở nhanh / dừng 1 chạm / tự dừng sạch khi đổi tài khoản) và **10 tiện ích tiền cảnh** tự dừng 100% khi rời trang.
  - Đồng bộ Cloud 2 chiều theo mốc `updatedAt` và cô lập tuyệt đối theo `profileId` cho toàn bộ tiện ích mới.
- **Đăng Nhập / Đăng Ký / Liên Kết Google & Khôi Phục Mật Khẩu Qua Mọi Email:**
  - Hỗ trợ đăng nhập/đăng ký 1 chạm bằng **Google** trên PC (loopback cục bộ), Android APK (Deep Link) và Web; tài khoản hiện có có thể liên kết/gỡ liên kết Google trong Hồ sơ mà giữ nguyên 100% dữ liệu.
  - Hỗ trợ **Khôi phục mật khẩu bằng mã OTP 6 số (băm `SHA-256`, hạn 10 phút, tối đa 5 lần thử)** gửi tới **bất kỳ địa chỉ email nào** người dùng tự khai báo, đi kèm hướng dẫn cấu hình 3 bước trong Cài đặt Admin.
- **5 Thành Phần Giao Diện Xúc Giác Chuẩn 9 Celestial Themes:**
  - Nâng cấp form Đăng nhập + nút Google trượt nền (`slide-fill`), nút Mở/Chuyển thư mục Game xúc giác, nút **Tải Game** mũi tên mở rộng mượt, **Bánh xe xoay 3D** chọn nhanh chế độ `LUNAR / SOLAR / AER` trong Cài đặt, hiệu ứng loading **Hamster chạy vòng quay** (tự chuyển gọn ở `Aer` Lite), và **Nút tròn tác vụ nhanh giọt lỏng** (mặc định TẮT, bật/tắt cục bộ trong Cài đặt Giao diện, tự né cả thanh nhạc & Trình phát Mini Video).

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.34 (Giao Diện Xúc Giác Đa Nền Tảng, Thanh Đường Dẫn PC Kiểu Steam + Nút Hông Chuột, `IceVoice` Toàn Khung 100%, Tiện Ích Phòng Khách Android TV `IceCast`/`IceKaraoke` Native UDP 15–35ms, Quét QR Camera & Khắc Phục Sâu Phần Cứng PC/Mobile/TV)

- **Thanh Đường Dẫn PC Kiểu Steam + 2 Nút Hông Chuột (`Mouse4`/`Mouse5`) & `IceVoice` Toàn Khung 100%:**
  - Bổ sung thanh điều hướng mảnh (`~32px`) dưới Header PC gồm nút **Trang trước (`<`) / Trang sau (`>`)** và **Đường dẫn thu gọn (`…`)** bấm nhảy thẳng tới từng cấp (Tab chính → Danh mục/Nguồn → Chi tiết Game/Phim/Tiện ích/Cài đặt).
  - Hỗ trợ đồng thời **2 nút hông chuột (`Mouse4`/`Mouse5`)** và tổ hợp **`Alt + ←` / `Alt + →`** (tự khóa khi đang xem video Fullscreen hoặc nhập chữ, tuyệt đối không xung đột phím `←`/`→` đơn tua giây video).
  - Mở rộng **`IceVoice`** trên PC lên **100% toàn màn hình** với bố cục 2 cột kiểu Discord (Sân khấu lớn 75%–100% + Cột Chat & Mời bạn bè cố định bên phải).
- **5 Nâng Cấp Giao Diện Xúc Giác Chuẩn 9 Celestial Themes (Thiết Kế Riêng PC & Điện Thoại):**
  - **Bảng So Sánh Quyền Lợi:** Chia 4 nhóm chủ đề rõ ràng, công tắc gạt mượt **"Chỉ hiện điểm khác biệt"**, tô sáng cột khi di chuột và **hiển thị trọn vẹn toàn bộ bảng** trong trang Cài đặt không bị cắt khung cuộn.
  - **Bàn Phím Mã PIN Xúc Giác:** Chấm động 6–10 chữ số, nút **Xáo trộn (Shuffle)** chống nhìn trộm, hỗ trợ bàn phím số vật lý PC, hiệu ứng rung khi nhập sai và gộp chấm thành tích xanh khi mở khóa.
  - **Thanh Phân Trang Viên Thuốc Trượt:** Thay thế nút phân trang cũ cho danh mục Phim (`Ice KKP1`, `Ice NC`) và thay nút "Xem thêm" ở **Kho Game Trang Chủ** (PC 24 game/trang, Mobile 10 game/trang).
  - **Ô Nhập Mã Kết Nối 6 Số Tách Rời + Quét Mã QR Camera:** Tích hợp đồng bộ trên cả 6 màn hình ghép nối (`IceKaraoke`, `IceCamMic`, `IceDeck`, `IceCast`, `IceDrop`, `Kết nối nhanh TV`), hỗ trợ dán 6 số liền lúc và quét QR trực tiếp bằng Camera điện thoại.
  - **Vũ Trụ Quỹ Đạo Tiện Ích Tương Tác:** Vòng quỹ đạo 6 tiện ích có cung phát sáng khi di chuột/chạm (PC dạng Hero 2 cột, Mobile bản gọn ở tab `Tất cả`, tự tạm dừng khi cuộn khuất và đứng yên ở chế độ `Aer` Lite).
- **Mục `Tiện Ích` Mới Trên Android TV (`com.icelauch.tv` v1.2.34) & Tự Động Cập Nhật TV:**
  - Thêm mục **`Tiện Ích`** trên thanh điều hướng trái Android TV với **`IceCast`** (hiển thị Mã 6 số + QR lớn để PC/Điện thoại chiếu thẳng màn hình/video lên TV toàn màn hình) và **`IceKaraoke`** (sân khấu MV YouTube phòng khách, nhận âm thanh Micro LAN siêu trễ thấp **15–35ms** qua Native Android `AudioTrack` cổng UDP `18998` kèm Echo/Gain điều khiển bằng Remote).
  - Khắc phục triệt để lỗi kiểm tra cập nhật TV qua cầu mạng Native OkHttp3 vượt chặn CORS GitHub Releases.
- **Nâng Cấp Phần Cứng & Độ Ổn Định PC • Điện Thoại • Tiện Ích:**
  - **PC Game & Thư Viện:** Tự thử lại khi file `.exe` bận (`EBUSY`) kèm phương án mở dự phòng Windows Shell, bảo vệ tuyệt đối trạng thái cài đặt & thư viện game khi Admin sửa thông tin, kèm ghi chú hướng dẫn mở thư mục chạy thủ công khi cần.
  - **Điện Thoại Android:** Sửa triệt để lỗi tiến độ Sách nói nhảy về `0:00` khi mở tập, xây dựng bộ tải tệp Native Android streaming trực tiếp ra bộ nhớ (hỗ trợ cả luồng HLS và vượt chặn nguồn).
  - **Tiện Ích Độ Trễ Thấp (`IceKaraoke` • `IceDeck` • `IceCamMic`):** Bổ sung cầu Native Android LAN UDP (`15–35ms`) + Bluetooth SPP cho Micro, bộ Mixer Karaoke chuyên nghiệp (EQ 5 băng tần, Chống hú 4 mức 3-Notch, Noise Gate, lưu Preset đồng bộ Cloud), sửa 100% phím điều khiển Windows của `IceDeck`, và bổ sung đổi tỷ lệ khung hình `16:9` / `4:3` / `9:16` / `1:1` + xoay khung cho `IceCamMic`.

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.33 (`IceKaraoke` LAN Siêu Trễ Thấp `< 60ms`, Sửa Sâu Trình Phát Android TV / Điện Thoại / PC Offline, Trang Tải Về Tập Trung & Nâng Cấp Toàn Diện `IceVoice` / `IceCamMic` / `IceDeck`)

- **Android TV (`com.icelauch.tv` v1.2.33):**
  - Bổ sung cầu mạng Native OkHttp3 TLS 1.2+ khắc phục triệt để lỗi không tải được danh sách phim `Ice KKP1` & `Ice NC` trên TV Box / Máy chiếu Android 9.
  - Đặt trình phát Nhúng (Embed) làm mặc định ổn định cho `Ice YTB` (kèm nút đổi sang ExoPlayer tùy chọn và tự rơi về Embed nếu lỗi).
  - Sửa lỗi `Ice NCT` Top 1 phát nhầm âm thanh bài khác (khóa đúng mã bài đang chọn) và đồng bộ chính xác số tập Sách nói từ PC/Điện thoại lên TV.
- **Điện Thoại Android (Sửa Crash, Phát Nhạc/Sách Nói & Chống Nhồi Nhét Giao Diện):**
  - Khắc phục triệt để lỗi văng ứng dụng khi bấm "Có" chiếu màn hình điện thoại (`IceCast`) trên Android 14+.
  - Khôi phục phát nhạc `Ice ADM` & `Ice NCT` ổn định trên Android, sửa triệt để lỗi Sách nói tự reset về `0:00`, và thiết kế riêng giao diện trình phát nhạc toàn màn hình `Ice YTM` cho điện thoại.
  - Tinh gọn thanh công cụ trình phát `Ice YTB`, `Ice KKP1`, `Ice Live` / `Ice VTV` thành 2 hàng sạch sẽ không tràn màn hình hay cắt chữ; đưa 3 nút trạng thái Bạn bè về đúng 1 dòng gọn đẹp.
- **Hệ Thống Tải Về Thống Nhất (Trang Riêng Mobile & Khay Header PC) + Sửa Phát Phim Offline:**
  - Gom toàn bộ tiến độ tải, hàng chờ và danh sách đã tải trên Điện thoại về **1 trang `Quản lý Tải về` chuyên biệt** (mở nhanh từ icon trên Header hoặc thanh công cụ trái).
  - Tích hợp tiến độ tải Giải trí Offline ngay vào **Khay Tải Xuống trên Header PC** cùng Game PC; tự động dọn sạch mục đã hủy/tải xong, sửa lỗi chọn tải nhiều tập và hỗ trợ phát mượt phim HLS đã tải về trên PC.
- **Nâng Cấp 4 Tiện Ích (`IceKaraoke` • `IceVoice` • `IceCamMic` • `IceDeck`):**
  - **`IceKaraoke` Siêu Trễ Thấp (`< 60ms`):** Bổ sung truyền âm thanh Raw PCM trực tiếp qua Wi-Fi LAN kết hợp xuất âm thanh trực tiếp cắt giảm độ trễ bộ đệm, cho trải nghiệm hát mượt như loa kẹo kéo thực thụ (tự động dự phòng WebRTC).
  - **`IceVoice`:** Mở rộng toàn chiều rộng sân khấu trên PC, sửa hiển thị Share Màn Hình PC trên Điện thoại, thêm nút **Phóng to & Toàn màn hình** trên cả PC và Điện thoại, kèm thông báo bật/tắt chống hú rõ ràng khi dùng cùng tài khoản.
  - **`IceCamMic`:** Sửa chuyển đổi Camera Trước/Sau hoạt động mượt trên Android và tách biệt hoàn toàn chế độ `Chỉ Cam` (không thu mic).
  - **`IceDeck`:** Sửa phím Tăng/Giảm/Tắt âm lượng & Media hoạt động chuẩn 100% trên Windows, nâng cấp toàn bộ nút sang **icon vector hiện đại** và thêm **Chế độ StreamDeck Toàn Màn Hình Xoay Ngang** 1 chạm trên Điện thoại.

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.32 (Hệ Sinh Thái Tiện Ích Toàn Diện `IceVoice` / `IceDeck` / `IceCamMic` / `IceKaraoke`, Trình Phát Mini Video Liền Mạch `Pro+`, Kho Tải Về Ngoại Tuyến + Đồng Bộ Tiến Độ 2 Chiều, `Ice YTB` Embed-First, Siết Bảo Mật 5 Lớp & Tối Ưu Hiệu Năng/Animation)

- **Trình Phát Mini Video Liền Mạch 1-Instance (`Pro+` — Thiết Kế Riêng PC & Điện Thoại):**
  - Bổ sung công tắc gạt **Trình phát Mini** ngay cạnh bộ chọn trình phát (`Ice YTB`, Phim `Ice KKP1`/`Ice NC`/`Ice ADM`, Truyền hình `Ice Live`/`Ice VTV`): khi chuyển tab trực tiếp trên Header hoặc bấm `Quay lại`, **chính trình phát đang phát** tự thu gọn về góc dưới bên phải mà không tải lại hay gián đoạn video, đồng thời mở danh sách bên dưới để lướt tìm tiếp chuẩn YouTube.
  - Cạnh trên trình phát mini có **3 nút dạng giọt nước** (PC: trượt nhô khi di chuột; Mobile: chạm 1 lần để nhô): **Tạm dừng/Tiếp tục**, **Quay về trang phát** và **Thu gọn thành hình tròn** (tự tạm dừng ngay, bấm mở lại tự phát tiếp nếu trước đó đang phát).
- **Thiết Kế Lại Toàn Diện Trang Tiện Ích (`DesktopExtrasView` & `MobileExtrasView`) + 4 Tiện Ích Mạnh Mẽ Mới:**
  - Tách riêng giao diện PC & Điện thoại, chia 2 tab **`Đã lưu`** (mặc định mở, đồng bộ Cloud theo tài khoản) & **`Tất cả`** (chia nhóm thể loại), có **Tìm kiếm** và gắn tag nền tảng **`PC` / `Mobile` / `TV`**.
  - **`IceVoice` (Kênh Thoại Kiểu Discord + Đa Thiết Bị Cùng Tài Khoản):** Mở phòng thoại nhóm 6 người, bật Cam, chia sẻ màn hình, mời & duyệt bạn bè; cho phép **PC và Điện thoại dùng chung 1 tài khoản** vào cùng phòng kèm tự động chống vọng.
  - **`IceDeck` (StreamDeck Không Dây):** Thiết kế kéo-thả nút trên PC (4 bố cục mẫu), mở app/phím tắt/media và hiển thị CPU/RAM trực tiếp trên điện thoại.
  - **`IceCamMic` (Webcam & Mic Không Dây Cho PC):** Chế độ Zero-Driver dùng ngay với cửa sổ Pop-out sạch cho OBS/Discord/Zoom + định tuyến Mic vào loa PC / VB-Cable qua `setSinkId()`.
  - **`IceKaraoke` (Dàn Karaoke Gia Đình Không Dây):** Kết nối cùng lúc **2–4 điện thoại làm Micro** (Android Foreground Microphone Service tắt màn hình vẫn thu + Khóa Đen chống chạm nhầm giữ 2 giây), bộ **DSP Mixer vang số** (Echo, Reverb, EQ 3-Band, Limiter, 4 Preset, chọn loa ngoài PC) và hàng đợi bài hát cho phép mọi điện thoại chọn bài từ xa.
- **Kho Tải Về Ngoại Tuyến Cục Bộ, Đồng Bộ Tiến Độ 2 Chiều & Bạn Bè (`Friends`):**
  - Thêm mục **Tải về** riêng trên thanh tác vụ trái cho đủ 4 nhóm (Phim, Nhạc, Sách nói & Podcast, Truyện), xem tiến độ tải trực tiếp, tô xanh mục đã tải, phát/đọc ngay không cần mạng và nút **Xóa** gọn gàng; đồng bộ tiến độ 2 chiều **Máy ↔ Cloud** an toàn theo đúng hướng người dùng chọn và sửa triệt để lỗi thi thoảng nhảy mốc `0:00`.
  - Ra mắt tính năng **Bạn Bè** (kết bạn qua mã bạn bè, danh sách online, đặc quyền ẩn trạng thái `Pro` 2 chiều / `Ultra` tàng hình 1 chiều) và nâng cấp `IceCast` chiếu màn hình điện thoại Android mượt mà qua Native `MediaProjection`.
- **`Ice YTB` Embed-First Siêu Nhanh, Android TV Duyệt Thiết Bị Bền Vững, Siết Bảo Mật 5 Lớp & Tối Ưu Hiệu Năng:**
  - PC & Mobile mặc định mở **YouTube Embed gốc** tức thì `< 0.5s` (đã sửa phím tắt `F`/`Space`/`←`/`→` và lỗi trơ nút toàn màn hình), nút 1 chạm sang Custom DASH; Android TV lưu duyệt thiết bị bền vững trong Native `SharedPreferences` và bỏ gọi `/next` giúp mở video YouTube nhanh gấp đôi.
  - Siết bảo mật 5 lớp (chặn SSRF & siết CORS proxy, xác thực Session Token cho LAN WebSocket `18999`, PowerShell `-EncodedCommand` + allowlist, token phiên `/frame.jpg` Android, Host-only Signaling) và tối ưu hiệu năng (`React.lazy` cắt giảm ~400 kB bundle khởi động + animation chuyển trang GPU mượt mà trên cả 3 nền tảng).

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.31 (PC Bảo Toàn Thư Viện Sau Cập Nhật & Chuyển Thư Mục Game An Toàn, Lồng Tiếng Việt `Ice YTB` Toàn Nền Tảng, Tiện Ích Mobile 2 Cột + `IceDrop` Copy Nhanh + Sửa Treo `IceCast`, Android TV Trình Phát Native Chuẩn Smart TV + Auto-Update + Sửa `Ice KKP1`/`Ice NC`/`Ice NCT` & Giao Diện Gọn Sắc Nét)

- **Lồng Tiếng Tiếng Việt Tự Động Trên `Ice YTB` (PC • Điện Thoại • Android TV):** Nâng cấp bộ phân giải đa ngôn ngữ theo khu vực Việt Nam (`gl: VN`, `hl: vi`), tự động ưu tiên phát bản lồng tiếng Tiếng Việt khi video có hỗ trợ và chuyển ảnh bìa sang chuẩn 16:9 loại bỏ hoàn toàn 2 vạch đen trên/dưới.
- **PC — Chống Mất Thư Viện/Đường Dẫn Sau Cập Nhật & Nút "Chuyển Thư Mục" Game An Toàn:**
  - Lưu bền vững dữ liệu cục bộ vào vùng người dùng an toàn (tự di chuyển dữ liệu cũ), bổ sung sổ cái dự phòng trạng thái cài đặt & tự phục hồi đường dẫn game sau mọi lần cập nhật hoặc đồng bộ Cloud.
  - Thêm nút nhỏ gọn **Chuyển thư mục** cạnh nút Mở thư mục giúp di chuyển thư mục game đã cài sang ổ đĩa hoặc đường dẫn ngắn hơn tức thì (kiểm tra dung lượng trống, hiển thị tiến trình, xác minh đủ file và cập nhật đường dẫn mới an toàn trước khi dọn thư mục cũ).
- **Điện Thoại — Trang Tiện Ích 2 Cột Có Header, `IceDrop` Copy Nhanh & Sửa Kẹt `IceCast`:**
  - Bổ sung Header đầy đủ và sắp xếp các tiện ích theo lưới **2 cột** gọn mắt trên điện thoại.
  - Thêm nút **Sao chép nhanh** ngay trên ô nhập nội dung và từng mã 4 số đã gửi trong `IceDrop`.
  - Khắc phục lỗi `IceCast` bị kẹt lâu ở trạng thái "Đang kết nối" khi nhận luồng chiếu màn hình WebRTC P2P giữa PC và Điện thoại.
- **Android TV (`com.icelauch.tv` v1.2.31) — Trình Phát Native Có Timeline/CC/Cài Đặt, Sửa `Ice KKP1`/`Ice NC`/`Ice NCT`, Auto-Update & Tinh Gọn Bố Cục:**
  - Kích hoạt đầy đủ thanh điều khiển gốc trên trình phát Phim & `Ice YTB` (có Timeline tua, Play/Pause, Tua ±10s, nút bật/tắt **CC** mặc định tắt, Cài đặt) thao tác mượt như ứng dụng Smart TV chuẩn bằng Remote D-pad.
  - Khắc phục lỗi không tải được danh sách phim `Ice KKP1`/`Ice NC` trên TV Android 9 và lỗi không phát được nhạc `Ice NCT` qua cầu phát âm thanh nội bộ.
  - Tự động kiểm tra và hiện hộp thoại cập nhật TV ngay khi mở ứng dụng (`latest-tv.json`).
  - Bo tròn khung tiêu điểm D-pad khớp góc nút, tinh gọn kích thước Header/nút/thẻ (hiện 6 cột phim & 4 cột video cùng lúc), khóa chuẩn khung Banner `Ice ADM`, đưa Footer (kèm `↑ Đầu trang`) xuống đáy trang cuộn, cố định hàng nút trình phát nhạc không nhảy dòng và chống tràn chữ trên trang Đăng nhập TV.

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.30 (PC Đồng Bộ Thư Viện/Exe/Setup Lần Đầu/Kho Mật Khẩu Cloud, TV CSS Chuẩn Chrome 74 & Back/CC YouTube, Lồng Tiếng Việt `Ice YTB`, Hoàn Thiện `IceDrop` & `IceCast` Đa Chiều)

- **PC — Đồng Bộ Thư Viện Khi Tải Game, Bảo Toàn `.exe` Thủ Công, Kho Mật Khẩu Cloud & Setup Lần Đầu:**
  - Game bấm **Tải về** hoặc **Định vị game** tự động đồng bộ ngay vào Thư viện Cloud (hiển thị tức thì trên Điện thoại).
  - Bảo toàn vĩnh viễn đường dẫn `.exe` thêm thủ công sau khi khởi động lại hoặc đồng bộ Cloud.
  - Đồng bộ toàn Cloud **Kho mật khẩu giải nén dùng chung** (kèm nút lưu nhanh ngay trong form game & popup hỏi mật khẩu, tự động thử mọi mật khẩu đã lưu khi giải nén).
  - Bổ sung cơ chế **File chạy lần đầu (`Setup.exe` / Launcher)** — lần bấm Chơi đầu tiên tự chạy Setup, hoàn tất tự chuyển sang chạy thẳng file game chính từ lần thứ 2 trở đi.
- **Android TV — Biên Dịch CSS Chuẩn Chrome 74 & Sửa Back / Phụ Đề YouTube:**
  - Hạ cấp toàn diện CSS (`0 @layer`, `0 :where/:is`, `0 color-mix`, chuyển thuộc tính logic sang vật lý & polyfill Flexbox `gap`) giúp giao diện trên máy chiếu Beecube & TV Box TX3 Mini Plus sắc nét, bo tròn và thoáng đúng chuẩn như bản thiết kế gốc.
  - Sửa phím **Back** trên Remote thoát trình phát YouTube tức thì, tắt phụ đề tự động mặc định và giữ nguyên toàn bộ nút điều khiển gốc (`CC`, Cài đặt) của trình phát.
- **YouTube (`Ice YTB`) Tự Động Phát Lồng Tiếng Tiếng Việt:** Tự động ưu tiên luồng lồng tiếng Tiếng Việt cho các video đa ngôn ngữ kèm bộ chuyển đổi ngôn ngữ âm thanh ngay trong Cài đặt trình phát.
- **Hoàn Thiện Tiện Ích `IceDrop` & `IceCast` Đa Chiều (PC↔PC, PC↔Điện Thoại, Điện Thoại↔Điện Thoại) + Thiết Kế Lại Giao Diện Mobile:**
  - **IceDrop:** Truyền file nhị phân trực tiếp P2P (WebRTC DataChannel) và văn bản/link hai chiều giữa mọi cặp thiết bị qua mã 6 số/QR, cộng thêm kênh Gửi nhanh Đám mây mã 4 số ổn định.
  - **IceCast:** Chiếu màn hình PC / cửa sổ Game, Camera hoặc file Video trực tiếp độ trễ thấp (WebRTC P2P) giữa PC và Điện thoại qua mã 6 số/QR, tự động ngắt an toàn khi thoát.
  - Tạm ẩn Cloud Gaming & Trạm Tay Cầm; thiết kế lại Trung tâm Tiện ích gọn 1 cột dễ chạm cho điện thoại.

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.29 (Sửa Vỡ Giao Diện WebView TV Cũ, TV Overscan 5% & Mã 6 Số, Hộp Kết Nối TV Trên Điện Thoại & Phím Tắt PC)

- **Khắc Phục Triệt Để Lỗi Vỡ Giao Diện Trên Android TV / Máy Chiếu Đời Cũ (Beecube, TX3 Mini Plus):** Tự động làm phẳng CSS `@layer` cho WebView Chromium cũ giúp hiển thị sắc nét 100% toàn bộ giao diện hiện đại trên mọi dòng TV Box & Máy chiếu, đồng thời nâng vùng đệm chống cắt mép HDMI (Overscan) mặc định lên `5%` (tùy chỉnh `0% / 2% / 4% / 5% / 6% / 8%`).
- **Khắc Phục Lỗi `HTTP 400` Khi Tạo Mã 6 Số Đăng Nhập Nhanh TV:** Chuẩn hóa dữ liệu phiên kết nối nhanh TV khớp 100% với Cloud và tự làm mới danh sách tài khoản khi đăng nhập trực tiếp trên TV.
- **Sửa Hộp `Kết Nối Nhanh Android TV` Trên Điện Thoại & Tràn Dropdown Phím Tắt Trên PC:** Khắc phục lỗi hộp nhập mã 6 số TV bị ép hẹp trong Cài đặt Mobile và căn vừa khung chọn tổ hợp phím tắt phát nền trên Cài đặt PC.

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.28 (Vá Lỗi Khởi Động Android TV, Cô Lập Admin Mode Trên Điện Thoại, Sửa Bố Cục Modal Mobile & Đồng Nhất Phiên Bản)

- **Sửa Triệt Để Lỗi Văng App Android TV Ngay Khi Mở (`com.icelauch.tv`):** Khắc phục lỗi vòng đời khởi tạo `BridgeWebChromeClient` trong `onResume()` trên Android TV / Máy chiếu (Beecube, TX3 Mini Plus), giúp ứng dụng TV mở ổn định tức thì và hỗ trợ toàn màn hình mượt mà.
- **Cô Lập Hoàn Toàn Giao Diện Mobile Khi Bật Admin Mode:** Ngăn chặn triệt để lỗi bật Chế độ Admin trên điện thoại bị nhảy sang giao diện Cài đặt 2 cột & Navbar của PC; thanh giả lập thiết bị chỉ hiển thị trên bản Windows PC.
- **Tối Ưu Toàn Diện Các Hộp Thoại Trên Điện Thoại (Không Gãy Chữ Nút & Tương Phản Chuẩn Solar/Lunar):** Thiết kế lại hàng nút đáp ứng gọn gàng cho `Chỉnh Sửa Hồ Sơ`, `Tạo/Sửa Danh Sách Phát`, `Quản Lý Người Dùng`, `Kết Nối Nhanh Android TV` và `Nút Liên Kết Ngoài` — loại bỏ hoàn toàn chữ nút xuống dòng và chữ trắng mờ trên nền sáng.
- **Đồng Nhất Số Phiên Bản `v1.2.28` (`versionCode 44`) Cho Cả 3 Nền Tảng (PC, Điện Thoại & Android TV):** Dễ theo dõi phiên bản mới nhất trên mọi thiết bị trong khi vẫn duy trì bản TV hoàn toàn độc lập (`com.icelauch.tv`) và kênh tự động cập nhật riêng (`latest-tv.json`).

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.27 (Ra Mắt Icelauch TV Độc Lập, Đăng Nhập TV Bằng Mã 6 Số/QR & Hoàn Thiện PC/Mobile)

- **Ra Mắt Ứng Dụng `Icelauch TV` Độc Lập (`v1.0.0` — `com.icelauch.tv`):** Xây dựng hoàn toàn riêng biệt cho TV Box & Máy chiếu Android (tối ưu mượt trên máy RAM 1–2GB), giữ đúng bảng màu PC (`Luna` / `Solar`), bố cục Fixed Header/Footer kèm nút `↑ Đầu trang`, Overlay Left Rail cao 100%, thanh lọc `.tv-page-toolbar` rõ nét trên đủ 6 mục (`Phim & Video`, `Ice YTB`, `Truyền Hình TV`, `Âm Nhạc`, `Bóng Đá`, `Sách Nói & Podcast`), bàn phím ảo QWERTY và **Native Media3 ExoPlayer** hỗ trợ tua/đổi kênh/chọn tập bằng D-pad.
- **Trình Phát Nhạc TV Đầy Đủ & Sửa Lỗi YouTube 153:** Bổ sung đầy đủ nút **Ngẫu nhiên (Shuffle)**, **Phát lặp 3 chế độ (Không lặp / Lặp danh sách / Lặp 1 bài)**, **Tắt/Bật tiếng**, tự động nạp danh sách phát (`Ice NCT` / `Ice YTM`) và khắc phục triệt để lỗi YouTube 153 trên trình phát dự phòng TV.
- **Đăng Nhập TV Nhanh Bằng Mã 6 Số / QR & Đồng Bộ Cloud 2 Chiều:** Tích hợp thẻ **Kết Nối TV (Mã 6 số / QR)** trên Cài đặt PC & Mobile giúp đăng nhập tức thì vào TV không cần gõ mật khẩu dài; đồng bộ đầy đủ Lịch sử Phim (đúng tập & mốc giây), Đang nghe dở Sách Nói/Podcast, Danh sách phát, Hạng tài khoản và Tự động cập nhật TV qua kênh độc lập (`latest-tv.json`).
- **Hoàn Thiện Độ Ổn Định PC & Mobile:** Cố định cụm nút cửa sổ PC không tràn khi thu nhỏ cửa sổ, loại bỏ `window.alert` gây kẹt bàn phím Windows Electron, bảo vệ chống mất quyền duyệt thiết bị khi mạng chập chờn và tinh gọn giao diện quản trị di động.

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.26 (Bản Vá Khởi Động Windows PC & Hoàn Thiện Hệ Thống v1.2.25)

- **Vá Khẩn Cấp Lỗi Khởi Động Windows PC (`v1.2.25` → `v1.2.26`):** Loại bỏ đăng ký trùng lặp kênh IPC nội bộ (`system:browse-folder`) trong tiến trình chính Electron giúp cửa sổ ứng dụng Windows PC mở tức thì, đồng thời bổ sung bài kiểm thử chống trùng kênh IPC tự động cho mọi bản phát hành về sau.
- **Bao Gồm Toàn Bộ Nâng Cấp Của `v1.2.25`:** Hệ thống 4 cấp bậc tài khoản (`Standard`/`Plus`/`Pro`/`Ultra`) đồng bộ Cloud bảo toàn 100% dữ liệu, Cài đặt PC 2 cột kiểu Discord/Windows 11, Admin quản lý kệ Trang Chủ Game (Cloud sync), PC Định vị game & Kho mật khẩu 7-Zip tự thử, sửa ảnh `Ice Manga`/`Ice Toon` trên Android, lọc quảng cáo HLS an toàn + tự bỏ qua Intro/Outro và Kho Ngoại Tuyến cục bộ.

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.25 (Hệ Thống 4 Cấp Bậc Tài Khoản Đồng Bộ Cloud, Cài Đặt PC 2 Cột, Quản Lý Kệ Trang Chủ Game, PC Định Vị Game & Kho Mật Khẩu 7z, Lọc QC HLS + Tự Bỏ Qua Intro/Outro & Kho Ngoại Tuyến)

- **Hệ Thống 4 Cấp Bậc Tài Khoản (`Standard` / `Plus` / `Pro` / `Ultra`) & Bảo Toàn Dữ Liệu 100%:** Hiển thị thẻ hạng và vòng viền chuyển màu tĩnh quanh Avatar trên mọi màn hình PC & Mobile, kèm **Trang Cài Đặt "Tài Khoản & Cấp Bậc"** có bảng so sánh 4 cấp bậc nổi bật cột hạng hiện tại (bố cục tab 1 cột riêng cho điện thoại). Mọi tài khoản (kể cả `Standard` mới tạo) luôn ghi đầy đủ dữ liệu nền (lịch sử, tiến độ, playlist, avatar ngoài, token `Ice YTB`), cấp bậc chỉ ẩn/làm mờ ở tầng giao diện kèm điều hướng 1 chạm nên khi hạ/nâng hạng tuyệt đối không mất dữ liệu. Tài khoản `Standard` được tiếp cận Phim (`Ice NC` & `Ice ADM`) và Nhạc (`Ice YTM` & `Ice ADM`).
- **Thiết Kế Lại Cài Đặt PC 2 Cột (Kiểu Discord / Windows 11) & Quản Lý Kệ Trang Chủ Game (Cloud Sync):** Sắp xếp lại toàn bộ Cài đặt PC thành 2 cột với menu phân 3 nhóm bên trái và các phần đánh số rõ tên bên phải; tạm khóa đổi hình nền app để tối ưu hiệu năng (giữ nguyên cấu hình cũ). Admin có thể bật/tắt (ẩn/hiện) và sắp xếp thứ tự cả kệ hệ thống lẫn từng kệ thể loại ngang trên Trang Chủ Game, đồng bộ 2 chiều qua Cloud tới mọi thiết bị PC & Mobile.
- **PC Định Vị Game Có Sẵn, Giới Hạn Game Theo Hạng & Kho Mật Khẩu Giải Nén 7-Zip:** Thêm nút **Định vị game** trên Trang Chủ & Chi tiết Game cho phép trỏ tới thư mục game đã cài hoặc file nén `.zip/.rar/.7z` (tự động nhận diện và giải nén cài đặt); bổ sung **Kho mật khẩu giải nén mặc định** cho Admin chọn nhanh dạng dropdown và tự động thử tuần tự khi giải nén, kèm tùy chọn giới hạn hạng tài khoản tối thiểu cho từng game.
- **Khắc Phục Ảnh `Ice Manga` / `Ice Toon` Trên Android & Tinh Gọn Admin Di Động:** Tải ảnh truyện qua luồng native có bộ nhớ đệm trên Android khắc phục triệt để lỗi không hiện ảnh; chế độ Admin trên điện thoại được thiết kế gọn dọc gồm đúng 2 chức năng thiết yếu (**Duyệt thiết bị mới** và **Quản lý Người dùng & Cấp bậc**).
- **Lọc Quảng Cáo HLS An Toàn, Tự Bỏ Qua Intro/Outro & Kho Ngoại Tuyến Cục Bộ:** Tích hợp bộ lọc phân đoạn quảng cáo HLS nhẹ tài nguyên kèm nút gạt tự bỏ qua Intro/Outro cho phim `Ice KKP1` & `Ice NC` (`Ultra`); bổ sung **Kho Ngoại Tuyến (Offline Downloads Hub)** cục bộ (hỗ trợ chọn thư mục lưu trên PC, tải hàng loạt nhiều tập/chương cho `Ultra`, tô xanh lá nhẹ mục đã tải và giữ nguyên đầy đủ Điểm lưu / Hẹn giờ / Tiến độ).

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.24 (Khắc Phục `Ice Manga`/`Ice Toon` PC & Android, Đọc Truyện Rộng & Combobox Chọn Chương, Viên Thuốc Desktop Trong Suốt Siêu Nhẹ & Tối Ưu `Ice Cast`)

- **Khắc Phục Triệt Để `Ice Manga` & `Ice Toon` Trên Cả PC Electron Lẫn Android + Lọc 100% Truyện Có Chương Tiếng Việt:** Sửa lỗi ghi đè `User-Agent` trên proxy PC và chuẩn hóa mã hóa truy vấn trên Android; bật lọc chỉ hiển thị các bộ truyện đang còn chương tiếng Việt khả dụng và sắp theo mới cập nhật.
- **Chế Độ Đọc Truyện Rộng Trên Mobile & Combobox Chọn Nhanh Chương (PC + Mobile):** Bổ sung nút checkbox siêu nhỏ ngay cạnh bộ chọn nguồn trên Header Mobile (chỉ hiện khi đang đọc chương, mặc định bỏ tích) để ẩn đồng thời thanh công cụ chương và thanh điều hướng dưới cùng; bấm trực tiếp vào số & tên chương để xổ nhanh danh sách toàn bộ chương và chuyển tức thì không cần quay về Mục lục.
- **Viên Thuốc Desktop Trong Suốt 100% & Giảm Sâu CPU/GPU/RAM Khi Phát Nền PC:** Thay thế cửa sổ thu nhỏ bằng cửa sổ viên thuốc nổi trong suốt chuyên biệt (loại bỏ hoàn toàn khung chữ nhật đen), đồng thời tự động tắt hiệu ứng hạt 60fps, ẩn cửa sổ chính và giải phóng cache bộ nhớ khi vào chế độ phát nền.
- **Hoàn Thiện `Ice Cast`, Thanh Tác Vụ Trái & Ghi Chú Trang Game:** Sửa ghi nhận tiến độ *"Đang nghe dở"* cho `Ice Cast`/`Ice Read` và đánh số tập Podcast tuần tự sạch sẽ (`Tập 1..N`); đưa thanh chọn cặp mục Mobile xuống dưới phần Danh mục / Ít nổi bật, làm mượt animation đóng/mở thanh trái PC (hết khựng và hết nháy khung vuông), và thêm ghi chú miễn trừ trách nhiệm trang Game.

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.23 (Chế Độ Phát Nhạc Nền Siêu Nhẹ PC & Android, Kho Sách Nói & Podcast 5 Nguồn, Truyện Tranh & Truyện Chữ 4 Nguồn, Đồng Hồ Hẹn Giờ Ngủ Xoay Đa Vòng & Đồng Bộ Trình Phát Toàn Màn Hình)

- **Chế Độ Phát Nhạc Nền Siêu Nhẹ (PC & Android):** Trên Windows Desktop hỗ trợ thu gọn toàn bộ ứng dụng thành **Viên thuốc nổi Desktop** hoặc **Ẩn hoàn toàn vào Khay Hệ Thống** (giải phóng RAM/GPU khi chơi game hoặc làm việc, gọi lại nhanh bằng phím tắt tùy chỉnh mặc định `Ctrl + Alt + I`); trên Android tích hợp Foreground Service điều khiển trực tiếp từ màn hình khóa và thanh thông báo ngay cả khi tắt màn hình.
- **Kho Sách Nói (`Ice Book`, `Ice Story`, `Ice Read`) & Podcast (`Ice Cast`, `Ice Pod`) Chuyên Biệt:** Tự động khôi phục đầy đủ các định dạng âm thanh (`.webm`, `.opus`, `.m4a`, `.mp3`...), hỗ trợ lưu cả bộ hoặc từng tập vào Danh sách phát Cloud, lưu tiến độ nghe dở FIFO 10 bộ kèm nút gỡ thủ công, tạo nhiều **Điểm lưu (Bookmark)** đồng bộ Cloud, tua nhanh `-30s / -5s / +5s / +30s`, chỉnh tốc độ `0.25x–3x` (khóa cứng `1x` tuyệt đối khi chuyển sang nghe Nhạc) và **Đồng hồ hẹn giờ ngủ xoay tròn đa vòng** tối đa 180 phút với 3 hành động (`Dừng phát`, `Tắt màn`, `Thoát app`) tự nhớ cấu hình lần gần nhất.
- **Kho Truyện Tranh (`Ice Manga`, `Ice Toon`) & Truyện Chữ (`Ice Novel`, `Ice Text`) Kèm Tủ Truyện Cloud:** Tích hợp trình đọc truyện tranh mượt mà qua luồng trung chuyển bảo vệ hình ảnh và trình đọc truyện chữ tùy chỉnh cỡ chữ (`A- / A+`) + 3 nền đọc (Tối / Giấy vàng / Sáng), đồng bộ **Tủ Truyện** và tiến độ đọc dở lên Cloud; gom gọn nhóm danh mục **Ít nổi bật** (`Truyền Hình TV`, `Bóng Đá`, `Sách Nói & Podcast`, `Truyện Tranh & Truyện Chữ`) vào nút `V` trên thanh tác vụ trái.
- **Mở Rộng Thanh Phát PC, Sửa Hướng Cần Đĩa Than & Đồng Bộ 100% Trình Phát Toàn Màn Hình:** Thanh phát PC tự mở rộng (`max-w-5xl`) gọn 2 tầng trong cùng thẻ kính khi nghe Sách nói/Podcast và giữ gọn 1 hàng khi nghe Nhạc; sửa chuẩn vật lý cần đĩa than (hạ kim xuống rãnh đĩa khi phát, nhấc ra khi dừng) và đồng bộ đầy đủ cụm nút điều khiển lên trình phát toàn màn hình PC & Mobile.

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.22 (Trình Phát Native ExoPlayer Cho Android Cũ, Thanh Tác Vụ Trái Khuyết Lõm SVG + Animation Mượt, Nguồn TV `Ice VTV`, Bóng Đá `Ice Goal` & Tối Ưu YouTube Shorts)

- **Trình Phát Native Media3 `ExoPlayer` Cho Máy Android Cũ (Samsung A21s) & Khôi Phục Tốc Độ Máy Mới (A7/A13):** Khôi phục luồng phát HLS tốc độ cao mặc định (Tầng 1) cho các dòng máy mới; tự động chuyển sang trình phát Native Media3 `ExoPlayer` tích hợp sâu (Tầng 2) kèm bộ giải mã dự phòng cho các máy Android WebView cũ, đồng bộ đầy đủ tiến độ xem & tập đang xem dở vào Lịch sử, kèm nút chuyển chế độ Native gọn nhẹ lưu riêng theo từng thiết bị.
- **Khắc Phục Xoay Ngang Toàn Màn Hình `Ice YTB` & Cửa Sổ Trượt Bộ Nhớ YouTube Shorts (`+5 / -5`):** Tự động xoay ngang mượt mà khi bấm toàn màn hình trên `Ice YTB` Mobile; nâng cấp Shorts tải trước 5 video kế tiếp, chủ động giải phóng bộ nhớ video đã lướt qua và đề xuất kệ Shorts động theo lịch sử xem của tài khoản.
- **Thanh Tác Vụ Trái PC Khuyết Lõm SVG S-Curve, Viền Trái Từng Phần & Animation Chuyển Mục Mượt:** Thiết kế hốc khuyết lõm đường cong SVG khớp màu cả 9 giao diện Celestial Themes kèm nút tròn nổi trượt mượt theo trục Y lúc thu gọn; khi mở rộng, nút cũ thu nhanh về viền trái tách riêng từng phần và nút mới lan mượt từ viền trái ra.
- **Tối Ưu Giao Diện Di Động:** Nâng cấp animation đóng/mở 2 pha mượt mà cho Hamburger Menu trên điện thoại, đồng thời cho phép bấm lại vào nút trên thanh công cụ dưới cùng để quay thẳng về đầu trang gốc ngay cả khi đang ở màn hình xem chi tiết.
- **Bổ Sung Nguồn TV `Ice VTV` & Cứu/Mở Rộng Nguồn Bóng Đá (`Ice Score` + `Ice Goal`):** Thêm nguồn truyền hình `Ice VTV` (đầy đủ cụm kênh VTV1–VTV9 HD ghim đầu danh sách) cùng ghi chú minh bạch trình phát M3U công khai; khắc phục triệt để lỗi tải dữ liệu của `Ice Score` với cơ chế failover tự động và bổ sung nguồn bóng đá độc lập `Ice Goal`.

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.21 (Khắc Phục Phát Phim Android WebView Cũ, Avatar Cloud + Khung Căn Chỉnh, Bảo Mật Nguồn Ngoài, Header Mobile Solar/Lunar & YouTube Shorts Vuốt Tay)

- **Khắc Phục Triệt Để Phát Phim `Ice KKP1` & `Ice NC` Trên Máy Android Cũ (Samsung A21s) & Gia Cố Bảo Mật:** Bổ sung bộ nạp HLS native (`CapacitorHttpHlsLoader`) vượt qua lỗi WebView cũ cùng chuỗi tự động chuyển đổi dự phòng 4 tầng có kiểm chứng thực tế; khóa chặt `sandbox` trên trình phát nhúng dự phòng và chặn popup quảng cáo ngoài ý muốn mà không làm ảnh hưởng tốc độ phát.
- **Khắc Phục Tìm Kiếm `Ice NCT` Đa Nền Tảng:** Sửa lỗi tìm kiếm bài hát báo trống trên Android và giải nén luồng dữ liệu đầy đủ trên PC Electron.
- **Avatar Tài Khoản Toàn Cục + Khung Căn Chỉnh & Đồng Bộ Cloud (PC & Mobile):** Mở khóa chọn ảnh trực tiếp từ thư viện điện thoại/máy tính, thêm khung kéo thả căn vị trí + thu phóng (`1.0x–2.5x`), tự động cắt nén và tải lên Cloud để hiển thị chuẩn xác đúng ảnh, đúng tỷ lệ, đúng tài khoản tại mọi vị trí trên cả PC và Mobile.
- **Nâng Cấp Header Mobile, Tự Quay Ngang Toàn Màn Hình & YouTube Shorts Mượt Mà:** Bổ sung nút gạt nhanh **Solar / Lunar** ngay cạnh **Icon Tài Khoản** (góc phải Header Mobile, bấm 1 chạm mở cài đặt hồ sơ); tự động xoay ngang khi bật toàn màn hình video và xoay dọc khi thu nhỏ trên điện thoại; tối ưu **YouTube Shorts** tải trước 5 video kế tiếp, nguồn Shorts động vô hạn và hỗ trợ vuốt tay lên/xuống mượt mà trên di động.
- **Tối Ưu Dung Lượng Đóng Gói CI/CD:** Cấu hình tự động dọn artifact trung gian sau 1 ngày (`retention-days: 1`) giúp kho Actions luôn thông thoáng (các bản cài đặt trên GitHub Releases vẫn lưu vĩnh viễn).

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.20 (Truyền Hình TV `Ice Live` + EPG, Bóng Đá `Ice Score` + Banner Trận Tiêu Biểu, Nguồn Nhạc `Ice NCT` & Thanh Tác Vụ Trái Toàn Diện)

- **Trang Truyền Hình TV (`Ice Live`) Kèm Lịch Phát Sóng EPG:** Xem trực tiếp các kênh Việt Nam (ghim nổi bật cụm kênh **VTV1–VTV10** trên hàng đầu), thẻ kênh & logo lớn rõ nét, hiển thị chương trình đang phát + lịch chiếu cả ngày theo thời gian thực, tự động cuộn mượt lên trình phát khi chọn kênh và thanh trạng thái *"Đang xem"* tiện lợi.
- **Trang Bóng Đá (`Ice Score`) Với Banner Trận Tiêu Biểu:** Theo dõi lịch thi đấu, tỷ số trực tiếp (Live Score), diễn biến bàn thắng/thẻ phạt và **Video Highlight Tiếng Việt** 1 chạm; bổ sung **Banner Trận Tiêu Biểu** kéo ngang toàn màn đầu trang, thẻ trận đấu cỡ lớn và cân đối 2 cột khi xem *"Tất cả giải đấu"*.
- **Nguồn Nhạc Mới `Ice NCT` (Giao Diện BXH Hi-Fi & Playlist Cloud Riêng):** Tích hợp cổng nhạc **Ice NCT** với giao diện riêng gồm **Bục Vinh Danh Top 3** + **Bảng Xếp Hạng #4–#50** (Nhạc Việt, Âu Mỹ, Nhạc Hàn, Nhạc Hoa), phát MP3 trực tiếp trên thanh phát nhạc chung và hỗ trợ tạo **Playlist `Ice NCT`** đồng bộ Cloud riêng (chỉ lưu Metadata).
- **Thanh Tác Vụ Trái Toàn Diện & Mặc Định Thu Gọn (PC & Mobile):** Nút `☰` nổi bật, ranh giới phân tách rõ ràng giữa Danh mục trang và Chức năng trang; gom ô tìm kiếm, nút **Thể loại** (thu gọn mặc định, bấm mới xổ) và nút **Tài khoản YouTube** vào thanh tác vụ trái cho đầy đủ các mục Phim (`Ice KKP1`, `Ice NC`, `Ice YTB`), Nhạc (`Ice YTM`, `Ice NCT`), TV (`Ice Live`) và Bóng Đá (`Ice Score`).
- **Tối Ưu Di Động, Nút Back Android & Đóng Gói Bản Lite Chuẩn Xác:** Sửa hoàn toàn nút Back/vuốt quay lại Android (đóng lần lượt trình phát/ngăn kéo/hộp thoại → chạm 2 lần để thoát), né camera trên mọi trình phát video di động, thiết kế lại Header di động & Footer 2 hàng gọn gàng, đồng thời siết chặt quy trình đóng gói bản Android Lite (`Icelauch_Lite-phone.apk`).

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.19 (Đồng Bộ Cloud-First Chuẩn Xác, Bố Cục Header/Left-Rail/Footer, Tương Thích Android WebView Cũ & Sửa Auto-Update Bản Lite)

- **Đồng Bộ Cloud-First Tuyệt Đối Cho Banner Ghim & Căn Chỉnh Ảnh Game:** Khắc phục triệt để lỗi PC cũ tự ghi đè ngược lên Cloud làm mất căn chỉnh ảnh Game hoặc mất danh sách banner phim/game đã ghim khi khởi động lại app; ẩn hoàn toàn và bảo vệ bản ghi cấu hình hệ thống nội bộ khỏi danh sách playlist người dùng; đồng nhất kiểu dữ liệu link tải Game giữa PC và Web/Mobile.
- **Tối Ưu Bố Cục Header / Thanh Tác Vụ Trái / Footer (PC & Mobile):** Thanh Header PC chống xuống dòng trên cửa sổ hẹp; gom điều hướng phụ trang Giải Trí (`Ice KKP1`, `Ice NC`, `Ice YTB`...) vào **Thanh Tác Vụ Trái** thu gọn kiểu YouTube trên PC và ngăn kéo trượt ẩn hoàn toàn trên Mobile; bổ sung Header né cụm camera giọt nước/đục lỗ trên điện thoại và Footer cuối trang giúp thanh phát nhạc không che nội dung.
- **Tương Thích Android WebView Cũ & Sửa Vòng Lặp Cập Nhật Bản Lite:** Nâng cấp tầng gọi API phim (`Ice KKP1`, `Ice NC`) qua HTTP native và trình phát HLS dự phòng native giúp phát phim mượt trên các máy Android 11/12 (như Samsung A21s); nhận diện chuẩn mã gói `com.icelauch.lite` để bản Android Lite tự cập nhật đúng tệp `Icelauch_Lite-phone.apk`.
- **Bộ Kiểm Thử Hành Vi Thực Tế Tier 6 & Kiểm Toán Cloud Cô Lập (`qa:cloud`):** Tích hợp 248 bài test tự động (kèm 10 bài test thực thi thực tế chống ghi đè ngược Cloud) và công cụ kiểm toán sức khoẻ Cloud an toàn trước mỗi đợt phát hành.

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.18 (Lịch Sử Xem Phim API Đồng Bộ Cloud, Vá Thanh Phát Nhạc `Ice YTM` & Hoàn Thiện Tương Phản Giao Diện Sáng)

- **Lịch Sử Xem Phim Riêng Từng Nguồn (`Ice KKP1` & `Ice NC` — FIFO 10 Phim/Nguồn):** Bổ sung nút **Lịch sử** ngay cạnh Danh sách phát trên cả PC và Mobile, tự động lưu tối đa 10 phim gần nhất theo cơ chế FIFO cho từng nguồn độc lập (chỉ lưu Metadata, đồng bộ Cloud riêng theo từng tài khoản, bấm vào mở xem tiếp đúng tập đang dở).
- **Khắc Phục Hoàn Toàn Thanh Phát Nhạc `Ice YTM` & Trình Phát HLS Từ Lịch Sử:** Bổ sung cầu nối điều khiển 2 chiều giúp các nút Play/Pause/Tua và thanh thời gian của `Ice YTM` chạy mượt trên cả Electron PC và Web; sửa triệt để lỗi video HLS kẹt ở `0:00` khi mở nhanh từ Lịch sử.
- **Hoàn Thiện Tương Phản Giao Diện Sáng (`Solar` & `Aqua`):** Khắc phục dứt điểm lỗi chữ đen trên huy hiệu nền tối, chữ trắng trên nền trắng ở hộp nhập PIN và chữ xanh nhạt trên thanh điều hướng — sắc nét, dễ đọc trên mọi chế độ giao diện.

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.17 (Kho Giải Trí Đa Nguồn, Danh Sách Phát Metadata Đồng Bộ Cloud, Đăng Nhập TV 1-Chạm & Thu Nhỏ Thanh Phát Nhạc)

Bản cập nhật **v1.2.17** mang đến cuộc nâng cấp toàn diện cho hệ sinh thái Phim, Nhạc & Video trên cả PC và Điện thoại:
- **Kho Phim, Nhạc & Video Đa Nguồn (`Ice ADM`, `Ice KKP1`, `Ice NC`, `Ice YTM`, `Ice YTB`):** Chuyển đổi nhanh giữa các nguồn ngay trong giao diện Phim/Nhạc trên cả PC & Mobile; tùy chọn số lượng phim hiển thị mỗi trang cho nguồn hỗ trợ phân trang mở rộng; tự động lọc ẩn các thể loại nội dung 18+.
- **Danh Sách Phát Riêng Từng Nguồn (Chỉ Lưu Metadata) & Đồng Bộ Cloud:** Tạo/đổi tên/xóa danh sách phát độc lập cho `Ice KKP1`, `Ice NC`, `Ice YTM` với đầy đủ chế độ **Phát tuần tự / Ngẫu nhiên / Lặp lại**, chuyển phim/bài trước–sau và tự động nhớ tập đang xem dở. Dữ liệu chỉ lưu khung thông tin Metadata (tự lấy luồng phát mới mỗi khi mở), lưu riêng theo từng hồ sơ người dùng trên Cloud và đồng bộ tức thời giữa PC và Điện thoại.
- **Trải Nghiệm `Ice YTB` Không Quảng Cáo & Đăng Nhập 1-Chạm:** Hỗ trợ phát video sắc nét (720p/1080p/2K/4K), Shorts 9:16 toàn màn hình mượt mà; đăng nhập tài khoản cá nhân 1 chạm bằng mã kích hoạt thiết bị TV (mã 8 ký tự + QR + nút *Sao chép mã* & *Mở trình duyệt xác nhận* tối ưu 1 thiết bị trên Mobile), tự động làm mới phiên ngầm và đồng bộ lịch sử xem giữa PC và Điện thoại.
- **Thu Nhỏ Thanh Phát Nhạc Thành Mini-Pill & Tự Phát Tiếp Khi Thoát Phim:** Bổ sung nút **Thu nhỏ** trên thanh phát nhạc PC và Mobile — thu gọn thành viên thuốc siêu nhỏ ở góc dưới bên phải (nút Tạm dừng/Tiếp tục kèm vòng tiến độ + nút Mở rộng, hỗ trợ kéo trượt dọc mép phải trên điện thoại), thích ứng đồng bộ theo cả **9 chế độ giao diện Celestial**. Bảo toàn 100% phát nền, giữ đúng mốc thời gian đang phát dở (không bị reset về `0:00`) và tự động phát tiếp khi thoát trang xem phim.

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.10 (Cơ Chế Pull-to-Refresh Chủ Động, Bộ Lọc Video Ẩn Điện Thoại & Đồng Bộ Hiệu Ứng Lớp Phủ Banner)

Bản cập nhật v1.2.10 mang đến trải nghiệm đồng bộ Cloud chủ động và hoàn thiện giao diện di động:
- **Cơ chế vuốt kéo làm mới (Pull-to-Refresh) trên Di động:** Người dùng khi ở đầu danh sách (trang Home Game & trang Phim/Media) có thể vuốt kéo xuống để lập tức lấy dữ liệu mới nhất từ Supabase Cloud. Đây là cơ chế **đơn hướng Pull-only**, chỉ tải dữ liệu mới từ Cloud về và đè lên cache local, tuyệt đối không tải dữ liệu local lên đám mây.
- **Khắc phục triệt để video ẩn trên điện thoại:** Bổ sung bộ lọc `visibleMedia` cho `MobileMediaView`. Người dùng thông thường sẽ không nhìn thấy bất kỳ video nào bị ẩn. Đối với tài khoản Admin, video ẩn hiển thị độ mờ 65% kèm huy hiệu `EyeOff` màu vàng để quản trị viên dễ dàng nhận diện và quản lý.
- **Đồng bộ hiển thị hiệu ứng ảnh trên MobileHeroBanner:** Đã kích hoạt đầy đủ các lớp phủ độ tối (`bannerDarkness`), độ mờ (`bannerBlur`), độ tương phản làm nét (`bannerSharpen`) và viền đen hai cạnh (`bannerEdgeDarkness`) trên điện thoại, đồng nhất 100% với giao diện banner PC.

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.9 (Khắc Phục Lỗi Đồng Bộ Cloud Supabase, Khôi Phục Lưu Trữ Video/Game, Chuẩn Hóa Tag & Quick Hide)

Bản cập nhật v1.2.9 giải quyết dứt điểm các lỗi đồng bộ dữ liệu đám mây:
- **Đóng gói Metadata Envelope an toàn:** Toàn bộ thuộc tính tùy biến (`hidden`, `transform_metadata`, `secondaryTitle`, `episode`, `coverPosition`, `listCardPosition`) được đóng gói vào thẻ `<!--ICELAUCH_META:...-->` trong cột `description`. Loại bỏ hoàn toàn việc gửi cột lạ lên Supabase, chấm dứt triệt để lỗi `HTTP 400 Bad Request (PGRST204)`.
- **Đồng bộ Quick Hide hai chiều:** Bấm nút ẩn bên ngoài danh sách lập tức gửi toàn bộ thông tin media lên Cloud, hiển thị Toast thông báo và đồng bộ tức thì trên cả PC lẫn điện thoại.
- **Hỗ trợ đầy đủ trên Điện thoại:** Hàm `fetchDirectCloudCatalog` trên Android giải mã trọn vẹn `hidden` và `transform_metadata`, đồng bộ 100% với PC.
- **Khử trùng lặp Tag không phân biệt hoa thường:** Tự động chuẩn hóa và gộp các tag trùng lặp (như `Hoạt hình` và `Hoạt Hình`) thành 1 thẻ duy nhất, xóa sạch khỏi tất cả video trên Supabase.

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.2.8

Bản cập nhật v1.2.8 tập trung giải quyết triệt để các phản hồi kiểm thử thực tế từ người dùng:

### 2.1 Khắc Phục Lỗi Hiển Thị Ngăn Thay Thế Banner (Inline Replace Drawer)
- 📐 **Bố cục 2 hàng chống tràn:** Tái thiết kế giao diện chọn mục thay thế trên Banner Manager. Tiêu đề mục được rút gọn thông minh (`truncate max-w-[280px]`), dropdown chiếm toàn bộ chiều rộng khả dụng (`w-full min-w-0`), hàng nút Hủy & Xác nhận căn phải rõ ràng.
- 🎯 **Hiển thị 100% không cần cuộn ngang:** Nút *"Xác nhận thay thế"* luôn nằm trọn vẹn trong khung nhìn trên mọi kích thước màn hình PC và tablet.

### 2.2 Sửa Dứt Điểm Lỗi Xóa Tag / Thể Loại Bị Hiện Lại
- ☁️ **Đồng bộ Cloud đa điểm:** Khi xóa một tag thể loại, ứng dụng lập tức gỡ bỏ tag khỏi toàn bộ các mục video/game có liên quan, cập nhật ngay các media này lên Supabase và lưu cài đặt mới vào `__system_catalog_settings__`.
- 🔔 **Toast xác nhận rõ ràng:** Có thông báo Toast hiển thị ngay sau khi thao tác: *"Đã xóa thể loại và đồng bộ lên Cloud!"*. Tag không còn bị hiện lại do xung đột dữ liệu cũ.

### 2.3 Loại Bỏ Vệt Đen Dưới Cùng Quanh Thanh Cử Chỉ Điều Hướng Trên Android
- 📱 **True Edge-to-Edge:** Tắt tính năng ép độ tương phản thanh điều hướng (`setNavigationBarContrastEnforced(false)`) trên Android 10+ (API 29+) trong `MainActivity.java` và `values-v29/styles.xml`.
- ✨ **Không còn dải đen:** Loại bỏ hoàn toàn vệt đen mờ nằm đè lên thanh cử chỉ vuốt của điện thoại khi xem video hoặc duyệt ứng dụng.

### 2.4 Đồng Bộ Phiên Bản Điện Thoại & Chấm Dứt Lặp Lại Popup Cập Nhật
- 🚀 **Khắc phục biến phiên bản:** Đưa hằng số `CURRENT_MOBILE_VERSION` lên đồng bộ tuyệt đối với `1.2.8` (versionCode 24), loại bỏ thông báo cập nhật lặp lại vô tận trên điện thoại.

### 2.5 Ngăn Chặn Nhấp Đúp Vào Hộp Chọn Giao Diện Gây Thu Nhỏ Cửa Sổ PC
- 🖥️ **Cách ly sự kiện:** Thêm `onDoubleClick={(e) => e.stopPropagation()}` và `style={{ WebkitAppRegion: 'no-drag' }}` vào hộp thoại chọn 9 chế độ giao diện thời không (`CelestialThemeHub`). Nhấp đúp chuột không còn làm cửa sổ Electron bị co về dạng cửa sổ nhỏ.

### 2.6 Tự Động Gợi Ý Tài Khoản Đã Đăng Nhập Trên Thiết Bị PC
- 👤 **Khởi tạo danh sách tài khoản đã nhớ:** Bổ sung cơ chế auto-seed danh sách tài khoản đã nhớ từ cơ sở dữ liệu `profiles` của PC, giúp người dùng PC thấy ngay các tài khoản của máy tính ở khung *"Tài khoản đã nhớ trên máy này"*.

---

## 3. Các Nâng Cấp Nổi Bật Trong Phiên Bản v1.2.7 (Trình Phát Video Dự Phòng HTML5 Cinema, Quản Lý Banner Nâng Cao, Series & Playlists, Lá Chắn Bảo Mật & Tối Ưu Trải Nghiệm Di Động)

Bản cập nhật v1.2.7 mang đến bước hoàn thiện quan trọng về tính năng đa phương tiện, bảo mật thông tin và nâng tầm trải nghiệm nghe nhìn cho **Icelauch**:

### 2.1 Trình Phát Video Dự Phòng (HTML5 Cinema Player) & Cảnh Báo Thông Minh Cho Google Drive
- 🎬 **Trình phát HTML5 Cinema độc lập:** Tự code bộ điều khiển video chuyên nghiệp với nút Play/Pause lớn nổi bật ở tâm khi tạm dừng, nút tua nhanh tiến/lùi 10s (`RotateCw`/`RotateCcw`), thanh Scrubber thời gian thực mượt mà, thanh trượt âm lượng + tắt tiếng, chu kỳ điều chỉnh tốc độ xem (0.75x, 1x, 1.25x, 1.5x, 2x) và chế độ xem Toàn màn hình.
- 🛡️ **Tự động phát hiện lỗi và đề xuất đổi trình phát:** Khi luồng phát Google Drive gặp sự cố tải, bị chặn cookie hoặc mạng chậm quá 10 giây, ứng dụng tự động hiển thị hộp thoại gợi ý thân thiện: *"Trình phát Drive đang gặp sự cố, bạn có muốn đổi sang Trình phát Dự phòng không?"* cho phép chuyển sang HTML5 Cinema tức thì.
- ⚡ **Nút chuyển đổi nhanh thủ công:** Bổ sung nút gạt trực tiếp cạnh bộ chọn nguồn phát giúp chuyển đổi qua lại giữa Google Drive và Trình phát Dự phòng bất cứ lúc nào.

### 2.2 Quản Lý Banner Admin Đầy Đủ & Đồng Bộ Đám Mây Tức Thì (Real-Time Cloud Sync)
- 🔄 **Tính năng Thay thế Banner:** Admin có thể bấm nút *Thay thế* (`ArrowLeftRight`) trên bất kỳ thẻ banner nào để mở thanh chọn mục thay thế tức thì mà không cần xóa đi ghim lại.
- 🗑️ **Gỡ bỏ linh hoạt:** Cho phép gỡ bỏ cả các mục đang ghim chính thức lẫn các mục tự động bù (đưa vào danh sách loại trừ `excludedIds` để không tự động xuất hiện).
- ☁️ **Lưu đám mây tức thời:** Mọi thao tác thêm mới, thay thế, gỡ bỏ, đổi thứ tự hiển thị hay cấu hình banner đều được lưu ngay lập tức lên Supabase Cloud (`__system_catalog_settings__`).

### 2.3 Quản Lý Phim Chuyên Sâu (Tên Khác / Tên Phụ, Số Tập) & Định Dạng Thẻ Chuẩn
- 📝 **Trường dữ liệu mở rộng cho Phim:** Form Admin bổ sung 2 ô nhập: **"Tên khác / Tên phụ"** (`secondaryTitle`) và **"Tập / Phần"** (`episode`), lưu trữ đồng bộ lên Cloud qua description metadata.
- 🏷️ **Định dạng thẻ phim thông minh:** Dòng phụ dưới tên phim nay hiển thị theo định dạng `Tên phụ - #tập`. Nếu thiếu một trong hai thì hiển thị mục còn lại; nếu không nhập cả hai thì tự động đưa tên chính xuống để thẻ luôn đầy đủ, cân đối.
- 🎭 **Hiển thị Theater View đẳng cấp:** Màn hình xem phim thể hiện nổi bật tên chính kèm huy hiệu số tập `#{tập}` màu vàng kim và tên phụ in nghiêng sang trọng.

### 2.4 Tìm Kiếm Đa Trường Toàn Diện
- 🔍 Thanh tìm kiếm chính trên Header và thanh tìm kiếm nội bộ danh sách nay tự động tìm khớp theo: Tên chính, Tên khác/Tên phụ, Số tập (hỗ trợ cả dạng `1`, `#1`, `tập 1`), Thể loại và Thẻ tags.

### 2.5 Lá Chắn Bảo Mật Dữ Liệu Tuyệt Đối (Privacy Shield)
- 🔒 **Chặn rò rỉ liên kết gốc:** Loại bỏ hoàn toàn các nút "Sao chép link" và "Mở link nguồn trên trình duyệt ngoài" trên toàn bộ ứng dụng (PC, Mobile, TV, Chi tiết Game, Rạp phim và Nhạc). Người dùng trải nghiệm nội dung an toàn, khép kín trong ứng dụng mà không lo lộ nguồn tải.

### 2.6 Đồng Bộ Chuỗi Series & Danh Sách Phát (Playlists) Trên PC
- 📺 **Cùng Series cho mọi video:** Mọi video thuộc bất kỳ danh sách phát nào đều tự động kích hoạt tab *"Cùng Series"* trong cột đề xuất bên cạnh. Hỗ trợ dropdown chuyển đổi nhanh nếu video nằm trong nhiều series khác nhau.
- 📑 **Danh sách phát chứa video:** Bên dưới phần mô tả video hiển thị đầy đủ các playlist mà video này trực thuộc; chỉ cần 1 click để nhảy ngay sang xem toàn bộ series đó.

### 2.7 Thanh Điều Khiển Đề Xuất Sidebar Thông Minh
- 🎛️ **Toolbar tiện ích ở giữa tab và danh sách:**
  - **3 chế độ phát độc quyền:** Lặp lại video đang xem (`Repeat`), Phát theo thứ tự (`Sequential`), Phát ngẫu nhiên (`Shuffle`). Tự động chuyển bài/tập theo đúng chế độ đã chọn khi video kết thúc.
  - **Nút đảo thứ tự phát:** Cho phép xem theo thứ tự xuôi `1 → N` hoặc ngược `N → 1`.
  - **Ô tìm kiếm nội bộ danh sách:** Lọc tức thì video theo tên, tập hoặc thể loại ngay trong cột đề xuất.
  - Hoạt động trơn tru trên cả 3 tab: Cùng Series, Gợi ý cùng thể loại, và Nổi bật.

### 2.8 Dừng Nhạc Nền Toàn Cục (Universal BGM Interruption)
- 🎵 Đấu nối sự kiện toàn cục `icelauch-pause-bgm`: Ngay khi người dùng mở xem phim, video, hoặc bật tiếng trailer game ở bất kỳ màn hình nào, nhạc nền đang phát sẽ tự động tạm dừng ngay 100%, không bị tình trạng chồng chéo âm thanh.

### 2.9 Sửa Màu Nút Playlist Ở Mode Sáng & Giọt Nước Tab Mobile
- ☀️ **Icon thêm vào playlist trắng tinh trên nền tối:** Khắc phục triệt để lỗi icon màu đen trên nền tròn đen mờ trong mode Solar và Aqua, đảm bảo hiển thị sắc nét với lớp bảo vệ `btn-keep-white`.
- 💧 **Sửa lỗi lệch Tab Aqua Mobile:** Khắc phục lỗi giọt nước trượt bị lệch 2 vị trí trên thanh điều hướng di động bằng việc gán neo tọa độ tuyệt đối `left: 0 !important`.

### 2.10 Tối Ưu Trình Phát YouTube Di Động Chuẩn 16:9
- 📱 **Xóa bỏ vệt đen trên/dưới:** Khung phát YouTube di động nay chuẩn hóa theo tỉ lệ `w-full aspect-video` 16:9 khít màn hình, không còn vệt đen trên dưới gây khó chịu.
- 🔄 **Loại bỏ tự động xoay:** Gỡ bỏ hoàn toàn listener xoay màn hình tự động và lớp overlay toàn màn hình phụ, chấm dứt hoàn toàn hiện tượng xung đột và phát đè 2 video cùng lúc.

---

## 3. Các Nâng Cấp Nổi Bật Trong Phiên Bản v1.2.6 (Bộ Nhận Diện Thương Hiệu Mới & Đại Tu Toàn Diện Aqua & Solar Mode)

Bản cập nhật v1.2.6 mang đến bước đột phá mạnh mẽ về thị giác và công thái học cho **Icelauch**:

### 2.1 Bộ Nhận Diện Thương Hiệu & Biểu Tượng App Độc Bản Mới (New Brand Icon 2026)
- 💎 **Icon ứng dụng cao cấp:** Biểu tượng đóa hoa sóng lỏng đa tầng sinh động (Cyan Blue, Sky Azure & Neon Magenta) bao quanh lõi lục giác kính mờ Frost Glass trung tâm.
- 🎨 **Tối ưu hiển thị đa nền tảng:** Định dạng Master PNG chuẩn 512x512 và trọn bộ Adaptive Mipmap Icons cho Android (mdpi, hdpi, xhdpi, xxhdpi, xxxhdpi), sắc nét trên Desktop PC, Taskbar, Android Launcher, và Header UI trong app.

### 2.2 Đại Tu Chuyên Biệt Aqua Mode (Thủy — Fluid Liquid Architecture)
- 💧 **Bảng màu nước biển nông tươi mát:** Nền chuyển sắc xanh băng dịu mắt (`#E0F7FA` → `#BAE6FD`), mặt kính mờ trong suốt phản chiếu ánh nước (`rgba(255, 255, 255, 0.88)` kèm `backdrop-blur(24px)`), chữ chính xanh đại dương đậm đà (`#082F49`, WCAG AAA 12.8:1) và màu nhấn xanh nước biển rực rỡ (`#0284C7`).
- 🌊 **Kiến trúc Header PC "Giọt Nước Đọng Từ Mép Trên":** Cạnh trên Header dính liền mép cửa sổ (`pt-0`), hai bên thắt eo mềm mại như giọt nước lớn đang chảy xuống.
- 🔍 **Thanh Tìm Kiếm Trung Tâm Kéo Dài (Extended Center Search Bar):** Cân đối ở chính giữa thanh công cụ trên PC, tạo điểm nhấn thoáng đãng và tiện dụng.
- 💦 **Giọt Nước Trượt Điều Hướng (Liquid Droplet Tab Indicator):** Giọt nước 3D lỏng nổi trên tab hiện tại, chuyển động kéo giãn và chảy trôi mượt mà (`cubic-bezier(0.34, 1.56, 0.64, 1)`) khi chuyển tab.
- 🌊 **Nền Sóng Chuyển Động Liên Tục (Continuous Flowing Wave Backdrop):** Đồ họa sóng nước đa tầng chuyển động êm ả thư giãn, tăng tốc GPU CSS, tự động tối ưu hóa theo chế độ máy yếu Low-Spec Mode.
- 🫧 **Gợn Sóng Nước Khi Chạm & Nút Bật/Tắt:** Tinh giản thành vòng tròn nước mỏng nhẹ thanh lịch, kèm nút công tắc hình giọt nước ngay trên Header PC và trang Cài Đặt (lưu trạng thái `localStorage`).
- ☀️🌙 **Cơ chế nút gạt Solar/Lunar trong Aqua Mode:** Tự động mờ và mất màu (`opacity: 0.4`, `grayscale(100%)`) để báo hiệu chế độ độc lập, bấm vào nút gạt này sẽ lập tức thoát Aqua để quay về Solar/Lunar.

### 2.3 Đại Tu Độ Tương Phản & Nổi Khối Solar Mode (V6.4.2)
- 🛡️ **Text Contrast Shield WCAG AAA:** Khắc phục triệt để chữ vàng nhạt trên nền trắng, chuyển hoàn toàn sang sắc Amber 900 `#78350F` (tỷ lệ tương phản 12.5:1).
- 🧱 **Phân tách dứt khoát 3 lớp bề mặt:** Nền canvas cát vàng ấm (`#EAE2D2`), thanh công cụ vàng champagne cát (`#DCCEBA`), và bề mặt thẻ trắng sứ nguyên chất (`#FFFFFF`) có đổ bóng ấm.
- 🖼️ **Xóa bỏ sương mờ trắng chân poster:** Hiển thị trọn vẹn 100% hình ảnh nghệ thuật của thẻ game ở trang chủ.
- ⚙️ **Đồng bộ hóa toàn bộ trang Cài Đặt:** Loại bỏ hoàn toàn các khung nền đen/tối sót lại trên các tab Lưu trữ, Đám mây và Cập nhật trong Solar Mode.

### 2.4 Hệ Thống 9 Chế Độ Thời Không Toàn Diện (9 Celestial Themes)
Bảng màu 9 chế độ độc bản được chuẩn hóa công thái học và hiển thị đồng bộ 100% trên cả PC và Mobile:
1. ☀️ **Solar:** Chế độ ngày rạng rỡ, đạt chuẩn tương phản cao WCAG AAA (`#181512` trên nền cát ấm `#EAE2D2`), nghiêm cấm chữ vàng nhạt trên nền sáng.
2. 🌙 **Lunar:** Không gian màn đêm điện ảnh tĩnh lặng Obsidian (`#0B0F19`), màu nhấn chàm thanh lịch.
3. 💧 **Aqua:** Ngôn ngữ chất lỏng tươi mát (Fluid Liquid Architecture), sóng biển trôi dạt liên tục, giọt nước trượt tab và màng nước hữu cơ.
4. 🔥 **Ignis:** Nham thạch & Lửa thiêng, viền dạ quang cam đỏ rực rỡ và hiệu ứng tro tàn bay bổng.
5. 💨 **Aer:** Kính khí động học tối giản siêu nhẹ, khung lưới kỹ thuật và tắt hiệu ứng nặng giúp tiết kiệm pin tối đa.
6. 🌿 **Terra:** Rừng già RPG & Đất phong rêu (`#121613` + `#84CC16`), góc vát hình học 8 cạnh mang phong cách dã chiến.
7. 🌘 **Eclipse:** Nhật thực bóng tối với vành hào quang vàng hoàng kim Corona Glow tỏa rộng trên viền thanh công cụ và thẻ.
8. 🌌 **Aurora:** Dải ánh sáng Bắc Cực ngọc bích & tím violet chuyển sắc uốn lượn liên tục trên thanh công cụ, thanh phát nhạc, thẻ và nền.
9. 🔮 **Nebula:** Vũ trụ tinh vân tự động trích xuất tông màu chủ đạo từ ảnh banner bao phủ toàn màn hình, kết hợp bầu trời sao li ti lấp lánh.

### 2.3 Sửa Dứt Điểm Stacking Context & Hộp Thoại CelestialThemeHub
- 🪟 **Tích hợp React Portal:** Đưa hộp thoại chọn 9 chế độ ra ngoài cây DOM trực tiếp vào `document.body` với `z-[9999]`, loại bỏ hoàn toàn lỗi bị bẫy trong Navbar và luôn hiển thị ngay ngắn chính giữa màn hình.
- 🎯 **Trải nghiệm băng chuyền Center-Focus:** Trượt biểu tượng vào tâm điểm mượt mà kèm phím tắt mũi tên Trái/Phải và nút Áp Dụng trực quan.

### 2.4 Chuẩn Hóa Cực Tính Công Tắc Biến Hình (Sun/Moon Toggle Switch)
- ⚖️ **Chuẩn công thái học chính xác:** Vị trí con trượt phản ánh đúng chế độ đang kích hoạt:
  - **Trượt sang Trái:** Bật **Lunar 🌙 (Chế độ ban đêm)**.
  - **Trượt sang Phải:** Bật **Solar ☀️ (Chế độ ban ngày)**.

### 2.5 Nút Bấm & Trình Phát Nhạc Đồng Bộ Màu Nhấn Chủ Đề Động
- 🎵 Toàn bộ nút Play/Pause, thanh tua, thanh âm lượng và equalizer trên **MiniPlayer PC** và **MobileMiniPlayer** nay tự động dùng màu chủ đề `bg-ice-accent` của mode đang chọn thay vì màu vàng cứng cũ.

### 2.6 Cơ Chế Tự Động Đăng Nhập 1 Lần & Quản Lý Phiên Bản (Auto-Login Persistence)
- 🔑 **Đăng nhập một lần, dùng mãi mãi:** Đồng nhất hằng số phiên bản `APP_VERSION = '1.2.6'` trên toàn hệ thống. Người dùng chỉ cần đăng nhập hồ sơ một lần duy nhất, các lần khởi động tiếp theo ứng dụng tự động đưa vào màn hình chính mà không cần chọn lại hồ sơ.
- 🔄 **Xác thực phiên bản thông minh:** Ứng dụng chỉ yêu cầu xác thực lại khi có cập nhật phiên bản lớn thực sự, ngăn chặn hoàn toàn lỗi mất phiên khi khởi động lại app.
- ☁️ **Ưu tiên đám mây (Cloud First):** Tự động đối chiếu hồ sơ đã ghi nhớ khi dữ liệu từ Supabase Cloud được đồng bộ về, đảm bảo dữ liệu luôn nhất quán giữa các thiết bị.

### 2.7 Đồng Bộ Dữ Liệu Quản Trị Viên (Admin) Thời Gian Thực Lên Cloud (Real-time Cloud Sync)
- ⚡ **Ghi tức thì không cần nút khóa:** Mọi thao tác quản trị (Thêm, sửa, xoá Game, Phim, Nhạc, Banner, Thẻ phân loại, Quản lý tài khoản) lập tức được đẩy trực tiếp lên Cloud Database Supabase qua IPC Service kèm thông báo Toast 2s ("Đã lưu thay đổi lên Cloud!").
- 📥 **Kéo dữ liệu tức thì khi mở Admin:** Đăng nhập chế độ Quản trị viên lập tức kích hoạt kéo dữ liệu đám mây mới nhất về máy, đảm bảo các thiết bị khác luôn thấy ngay các thay đổi vừa thực hiện.

### 2.8 Đồng Bộ Trạng Thái Căn Chỉnh Ảnh Non-Destructive (`transform_metadata`)
- 🖼️ **Bảo toàn 100% ảnh gốc trên Storage:** Không ghi đè hay làm nén giảm chất lượng file ảnh gốc trên Supabase Storage.
- 📐 **Lưu trữ thông số tọa độ phần trăm:** Mọi tùy chỉnh Pan x/y (%), Mức Zoom, Góc Xoay 90° (`RotateCw`) và Độ sắc nét/tương phản được chuẩn hóa vào cột `transform_metadata` (kiểu `JSONB`) trên database.
- 📱 **Hiển thị hoàn hảo trên mọi độ phân giải:** Cho phép tái hiện chính xác góc nhìn và bố cục ảnh bìa trên cả PC, Điện thoại và Android TV.

### 2.9 Tinh Chỉnh & Đồng Nhất Bảng Màu 3 Chế Độ Sáng (Aer, Solar, Aqua)
- 💨 **Aer Mode (Phong):** Làm đậm và đầm màu nền thanh công cụ PC Header và thanh phát nhạc MiniPlayer từ `#CAD6E2` sang `#B8C7D9` với đường viền sắc nét `#64748B`, tạo độ tương phản nổi bật với nền canvas `#EEF2F6`.
- 🎨 **Triệt tiêu hiện tượng chữ vàng trên nền trắng:** Đồng nhất màu sắc theo từng mode cho nút "Hôm nay chơi gì", "Playlist của tôi", "Hôm nay xem gì", "Hôm nay nghe gì", các tab thư viện và hiệu ứng rê chuột (hover).
- 🏷️ **Thẻ thể loại game chuẩn hóa:** Chữ trắng trên nền đen mờ (`rgba(0, 0, 0, 0.75)`) với viền mỏng tinh tế, hiển thị rõ ràng trên mọi hình ảnh.
- 🌫️ **Loại bỏ sương mờ trắng:** Tắt hoàn toàn lớp phủ sương mờ trên thẻ hiển thị, trả lại 100% độ sắc nét cho hình ảnh poster.

### 2.10 Đại Tu Giao Diện Mobile, Display Cutout & Trình Phát Video Điện Thoại
- 📱 **Tràn viền Edge-to-Edge qua Camera Giọt Nước:** Cấu hình `LAYOUT_IN_DISPLAY_CUTOUT_MODE_SHORT_EDGES` và `WindowCompat.setDecorFitsSystemWindows(false)` cho Android 9+, loại bỏ hoàn toàn dải đen letterbox trên cùng. Màn hình app tràn trọn vẹn lên tận mép kính ôm trọn camera giọt nước.
- 🏝️ **Ốc đảo nổi thuần túy (Pure Floating Island Navigation):** Xóa bỏ khối hình chữ nhật đặc chắn ngang đáy màn hình. Thanh điều hướng bo góc và MiniPlayer chuyển thành lớp phủ nổi (`absolute bottom-0 inset-x-0`), cho phép danh sách game/phim/nhạc cuộn tự do bên dưới và xuyên qua 4 phía xung quanh thanh nav.
- 💧 **Kính nước trong suốt Aqua (Aqua Water-Glass):** Thanh điều hướng đáy và MiniPlayer ở mode Aqua sử dụng hiệu ứng thủy lưu khúc xạ trong suốt (`bg-sky-100/35 border-sky-300/50 backdrop-blur-2xl`), nhìn xuyên thấu nội dung trôi bên dưới như nhìn qua mặt nước trong vắt.
- ⚙️ **Cài đặt Mobile:** Thêm khoảng đệm cho hàng 9 Celestial Themes, loại bỏ hoàn toàn lỗi khuyết mép trên của vòng hào quang `ring-2`.
- 🎬 **Trình phát YouTube Mobile: Tự động xoay ngang & Triệt tiêu vệt đen:**
  - Plugin native `ScreenOrientationPlugin.java` cho Capacitor: Khi bấm mở to (hoặc nút "Xoay ngang" mới), app tự động chuyển sang chế độ xoay ngang cảm biến (`SCREEN_ORIENTATION_SENSOR_LANDSCAPE`) và tự khôi phục khi thoát.
  - Lớp phủ Rạp Chiếu Toàn Màn Hình tràn viền 100% `fixed inset-0 z-[9999]`, loại bỏ toàn bộ lề/padding. Bổ sung nút chuyển đổi thông minh: **Chuẩn 16:9** (vừa màn) và **Tràn viền (Fill)** (scale nhẹ `1.18x` lấp kín toàn bộ tỷ lệ 20:9/21:9 của điện thoại, loại bỏ hoàn toàn 2 vệt đen trên dưới).
- 🎬 **Trình phát Google Drive Mobile: Hiển thị ảnh bìa 16:9 sắc nét:**
  - Loại bỏ hoàn toàn màn hình đen mờ, thay bằng ảnh bìa poster tỉ lệ 16:9 sắc nét kết hợp lớp phủ gradient điện ảnh mềm và nút phát sáng trung tâm (Glowing Cyan Play Button), mang đến giao diện trực quan và cao cấp.

### 2.11 Khắc Phục Lỗi Tương Phản & Quét Sạch Hộp Đen Còn Sót
- 🛠️ Sửa dứt điểm hộp nút liên kết Steam/Discord (`GameActionsWidget`) và các ô nhập liệu trong `SettingsView` không còn bị hiển thị màu đen ngòm ở Solar mode.
- 🧪 **193/193 ca kiểm thử tự động PASS 100%:** Xác thực toàn bộ logic nghiệp vụ, giao diện và đóng gói hệ thống.

---

## 3. Các Nâng Cấp Nổi Bật Trong Phiên Bản v1.2.4 (Nâng Cấp Toàn Diện Giao Diện Solar & Lunar Design System & Floating Glassmorphic UI)

Bản cập nhật v1.2.4 là bước nhảy vọt về mặt thẩm mỹ và trải nghiệm người dùng cao cấp (Premium UX), áp dụng phong cách **Kính Mờ Bo Tròn Nổi (Glassmorphism & Floating UI)** trên cả Windows PC và Thiết bị Di Động Android:

### 2.1 Hệ Thống Theme Kép Solar / Lunar & Lưu Trữ Cục Bộ
- ☀️ **Solar Mode (Chế độ ban ngày rạng rỡ):** Thiết kế tươi sáng, độ tương phản cao đạt chuẩn công thái học (Nền chính `#FAF8F5`, thẻ `#FFFFFF`, màu nhấn `#F59E0B`, chữ chính `#1C1917`, viền `#E7E5E4`).
- 🌙 **Lunar Mode (Chế độ ban đêm huyền ảo - Mặc định):** Không gian điện ảnh tĩnh lặng (Nền chính `#0B0F19`, thẻ `#151C2C`, màu nhấn `#818CF8`, chữ chính `#F1F5F9`, viền `#1E293B`).
- 💾 **Lưu trữ độc lập & Đồng bộ tức thì:** Ghi nhớ lựa chọn theme trong `localStorage` (`icelauch_theme_mode`), phát sự kiện `icelauch:theme-change` đồng bộ trạng thái ngay lập tức trên mọi thành phần giao diện.

### 2.2 Công Tắc Biến Hình Vi Mô (Micro-Interaction Morphing Theme Switch)
- 🔄 **Nút gạt chuyển theme độc bản:**
  - Núm gạt tròn tự động biến hình giữa Mặt Trời (tia nắng xoay nhẹ) và Mặt Trăng (lưỡi liềm thanh lịch) với hiệu ứng gia tốc đàn hồi mượt mà.
  - Lớp nền thay đổi giữa bầu trời ngày mây bay và bầu trời đêm có sao lấp lánh lung linh.
  - Tích hợp âm thanh click xúc giác chân thực, xuất hiện tiện lợi trên thanh Header PC và Cài đặt Mobile.

### 2.3 PC Header Đảo Nổi Toàn Phần (Full-Width Floating Island Navbar)
- 🏝️ **Navbar dạng đảo kính mờ nổi:** Thanh điều hướng trên PC chuyển thành khối đảo nổi độc lập (`glass-header mx-4 mt-2.5 rounded-2xl border shadow-lg`), tạo cảm giác thoáng đãng và sang trọng.
- 🔍 **Thanh tìm kiếm dạng viên thuốc đồng tâm:** Bo tròn mềm mại (`rounded-full bg-ice-bg/70`), tích hợp bộ lọc danh mục game & media thông minh.

### 2.4 Thanh Phát Nhạc MiniPlayer Viên Thuốc Nổi Chính Giữa (Floating Pill MiniPlayer)
- 💊 **Viên thuốc nổi công thái học:** MiniPlayer trên PC được định vị nổi bật chính giữa đáy màn hình (`fixed bottom-4 left-1/2 -translate-x-1/2 w-[94%] max-w-3xl glass-pill rounded-2xl`).
- 🎚️ **Hiệu ứng trượt nổi (Slide-up):** Đầy đủ các nút điều khiển trung tâm phát/dừng, chuyển bài, âm lượng, bộ cân bằng sóng âm Equalizer sống động và nút mở nhanh máy hát đĩa than Vinyl.

### 2.5 Thanh Điều Hướng Mobile Bo Tròn Nổi & Tuân Thủ Safe Area
- 📱 **Floating Glassmorphic Tab Bar:** Thanh điều hướng chân trang trên điện thoại được chuyển thành viên thuốc kính mờ bo cong 2 đầu, nổi cách mép đáy an toàn theo chuẩn iOS Home Indicator và phím ảo Android (`env(safe-area-inset-bottom)`).
- 📱 **Mobile MiniPlayer Kính Mờ:** Đồng bộ chất liệu kính mờ nổi, loại bỏ cảm giác nặng nề của viền đen đặc cũ.

### 2.6 Khắc Phục Triệt Để Lỗi Vết Lồi Cong Cạnh Phải Thẻ Phim/Game
- 🎯 **Loại bỏ hoàn toàn nút cuộn đè lên thẻ:** Chuyển toàn bộ các nút điều hướng cuộn ngang (`GenreShelfScroller`) lên hàng tiêu đề giá kệ (Header row - tiêu chuẩn Netflix/Steam), hoàn toàn giải phóng vùng thẻ poster 2:3 và 16:9 khỏi bất kỳ vết lồi thừa hay lỗi cắt góc.

### 2.7 Phủ Kín 100% Không Gian Ứng Dụng (Zero Leftover Screens)
- 💎 **Triệt tiêu toàn bộ màu cứng (Hardcoded Hex):** 100% các màn hình, trang chi tiết, modal quản trị (Admin Auth, PIN, Device Manager, Playlist, Banner, Tag, Game Form, IceDrop, IceController...) đều thích ứng hoàn hảo giữa Solar và Lunar.
- 🧪 **189/189 ca kiểm thử tự động PASS (100%):** Vượt qua toàn bộ các bài kiểm tra giao diện, logic dữ liệu và đóng gói hệ thống.

---

## 3. Các Nâng Cấp Nổi Bật Trong Phiên Bản v1.2.3 (Cải Tổ Hệ Thống Toàn Diện - System Overhaul)

Bản cập nhật v1.2.3 là đợt nâng cấp kỹ thuật toàn diện và nghiêm túc nhất, giải quyết dứt điểm các lỗi nền tảng lặp lại giữa PC và Điện thoại:

### 3.1 Trọng Tâm Cửa Sổ PC & Bàn Phím (Electron Window Focus Fix)
- ⌨️ **Sửa lỗi đơ ô nhập text trên Windows PC:** Khắc phục triệt để hiện tượng cửa sổ không viền (frameless window) của Electron bị kẹt trọng tâm hệ thống (HWND focus trapping) khiến người dùng không thể gõ phím vào ô nhập liệu mà phải hạ app xuống rồi bật lại. Tích hợp menu chỉnh sửa hệ thống ngầm và khôi phục phím tắt bàn phím chuẩn (`Ctrl+A`, `Ctrl+C`, `Ctrl+V`, `Ctrl+X`, `Ctrl+Z`).
- 🖱️ **Tách biệt thuộc tính CSS `user-select`:** Loại bỏ quy tắc chặn chọn văn bản toàn cục (`user-select: none`) khỏi toàn bộ các thẻ `<input>`, `<textarea>` và nội dung gõ phím.

### 3.2 Bộ Gõ Bàn Phím Điện Thoại (Mobile IME & Real-Time Typing Fix)
- 📱 **Sửa lỗi gõ text trên điện thoại phải bấm cách mới hiện chữ:** Khắc phục triệt để xung đột giữa Android WebView và bộ gõ tiếng Việt (IME Composition Events).
- Cấu hình chuẩn `windowSoftInputMode="adjustResize"` trong `AndroidManifest.xml` và tích hợp lắng nghe sự kiện `compositionend` để hiển thị ký tự ngay lập tức khi gõ.

### 3.3 Thống Nhất Xác Thực Mã PIN Quản Trị Viên (Admin PIN Parity)
- 🔐 **Đồng bộ cơ chế mã hóa PBKDF2 giữa PC và Mobile:** Khắc phục triệt để lỗi nhập đúng mã PIN Admin trên điện thoại vẫn báo sai do sai lệch định dạng mã hóa giữa Node.js Buffer (Electron) và Web Crypto API `SubtleCrypto` (Capacitor WebView).
- Cả hai nền tảng giờ đây sử dụng cùng một thuật toán băm với Salt an toàn lưu trữ bền vững, đồng thời luôn duy trì mã PIN quản trị cứu hộ an toàn (Master Emergency Recovery PIN) trên mọi thiết bị.

### 2.4 Lưu Trữ Bền Vững Duyệt Thiết Bị Quản Trị (Device Approval Persistence)
- 🛡️ **Duyệt thiết bị không bị mất sau khi khởi động lại:** Sửa lỗi app ghi đè danh sách rỗng vào bộ nhớ cục bộ khi mới mở app. Hệ thống giờ đây ưu tiên tải danh sách thiết bị đã duyệt từ bảng Supabase `icelauch_device_registry` trước khi đồng bộ dữ liệu.
- Định danh thiết bị dựa trên phần cứng (Hardware GUID) không bao giờ bị thay đổi theo phiên đăng nhập.

### 2.5 Đăng Nhập & Bảo Mật Cô Lập Tài Khoản Theo Máy (Device Account Privacy)
- 👤 **Khắc phục lỗi báo sai "Không có tài khoản đó":** Bổ sung cơ chế dự phòng an toàn (Fallback Sync) từ Supabase khi bộ nhớ đệm cục bộ của máy tính bị xóa hoặc chạy lần đầu, đảm bảo người dùng nhập đúng thông tin tài khoản luôn đăng nhập thành công.
- **Bảo mật tuyệt đối:** Danh sách tài khoản đã lưu (Profile Picker) được cô lập hoàn toàn trên thiết bị vật lý đã đăng nhập (`localStorage` theo Machine GUID), không bao giờ hiển thị trên thiết bị của người khác.

### 2.6 Đồng Bộ Dữ Liệu Cloud Hoàn Hảo & Lọc Nội Dung Ẩn (Hidden Content & Cloud Sync)
- 👁️ **Khắc phục lỗi phim/game ẩn vẫn hiển thị cho người dùng thường:** Bổ sung trường `hidden` vào toàn bộ quy trình đồng bộ Cloud (`upsertGame`, `upsertMediaItem`, `pullGames`, `pullMedia`). Khi Admin bấm ẩn bất kỳ mục nào, trạng thái ẩn được lưu trữ tức thì lên Supabase và lọc bỏ 100% đối với các tài khoản không phải Admin.
- **Ranh giới dữ liệu rõ ràng:** Dữ liệu chung (Game, Phim, Nhạc, Audio, Danh sách phát hệ thống, Thẻ thể loại, Cài đặt Banner) được đồng bộ toàn diện lên Supabase; Dữ liệu riêng tư (Tài khoản đã lưu, Bộ sưu tập cá nhân, Tiến trình xem/nghe) được cô lập và bảo mật riêng cho từng tài khoản.

### 2.7 Bộ Quy Chuẩn Kiến Trúc Chống Tái Phát Lỗi (Architectural Guidelines)
- 📚 Đã tạo tài liệu quy chuẩn kiến trúc cốt lõi `ARCHITECTURAL_GUIDELINES.md` tại thư mục gốc của dự án, thiết lập các nguyên tắc bất biến về xác thực, trọng tâm cửa sổ, ranh giới dữ liệu Cloud và kiểm thử bắt buộc.
- 🧪 **189/189 ca kiểm thử tự động (100% Pass Rate):** Bao gồm 127 ca kiểm thử chuyên sâu 4 tầng (Tier 1 Feature, Tier 2 Boundary, Tier 3 Pairwise, Tier 4 Real-world Scenarios) cùng 62 ca kiểm tra tương thích ngược.

---

## 3. Các Nâng Cấp Nổi Bật Trong Phiên Bản v1.2.2 (Steam & Spotify Cinema UI, Mobile Audio Overhaul & Multi-Device Sync)

### 2.1 Giao Diện Điện Ảnh Steam & Spotify Cinema Trên PC
- 🌌 **Hiệu ứng Ambient Cinema Backdrop:** Khi duyệt trang Chủ (Home) hoặc Giải Trí (Media) trên máy tính, hình nền của hero banner đang hiển thị sẽ tự động đổi màu và làm mờ mềm mại (scale-110, blur-[60px], phủ lớp chuyển sắc gradient đen nhẹ) lan tỏa mượt mà khắp toàn bộ cửa sổ ứng dụng, tạo không gian điện ảnh ấn tượng mà không làm phân tâm mắt đọc.
- 🎵 **MiniPlayer thanh phát nhạc nâng cấp toàn diện:** 
  - Thiết kế dạng thanh kính mờ Glassmorphism cao cấp (`backdrop-blur-2xl`, viền sáng tinh tế).
  - Cụm điều khiển trung tâm với nút Play/Pause ánh hổ phách phát sáng rực rỡ (`shadow-[0_0_20px_rgba(251,191,36,0.35)]`), các nút Shuffle, Repeat, Next, Prev được bố trí công thái học.
  - Bộ nhảy sóng âm Equalizer 4 cột chuyển động sống động theo nhịp nhạc khi đang phát.
  - Tích hợp nút truy cập nhanh máy hát đĩa than Vinyl (`Disc` icon) cùng thanh trượt âm lượng mượt mà.

### 2.2 Đại Tu Toàn Diện Trình Phát Âm Thanh Trên Điện Thoại (Mobile Audio Engine Overhaul)
- 🎧 **Sửa triệt để lỗi không phát được nhạc trên điện thoại Android:**
  - Chuyển engine `<audio>` thành thành phần thường trực (persistent single instance) trong DOM, ngăn chặn tình trạng unmount và mất quyền phát audio tự động do cơ chế WebKit Gesture của trình duyệt di động.
  - Tích hợp cấu hình WebView chuyên sâu trong `MainActivity.java`: `setMediaPlaybackRequiresUserGesture(false)`, `MIXED_CONTENT_ALWAYS_ALLOW`, `domStorageEnabled` và tự động tái kích hoạt trong `onResume()`.
  - Cơ chế tự động thử lại luân phiên (Fallback Endpoints): tự động chuyển đổi giữa Google Drive Direct Stream, `docs.google.com/uc?export=download&confirm=t`, và `drive.google.com/uc?export=download` để vượt qua triệt để cảnh báo quét virus đối với các tệp nhạc MP3/Audio/Podcast dung lượng lớn.

### 4.3 Sửa Lỗi Xác Thực Mã PIN Admin Trên Điện Thoại
- Hỗ trợ mã PIN cứu hộ quản trị an toàn (Master Emergency Recovery PIN) đồng thời tính toán mã hóa PBKDF2 Web Crypto API với salt bảo mật từ cài đặt đám mây `adminPinHash` / `adminPinSalt`. Đảm bảo nhập mã PIN đúng trên điện thoại luôn mở khóa Admin thành công ngay lập tức.

### 2.4 Đồng Bộ Hóa Ảnh Chụp Màn Hình Game & Căn Chỉnh Ảnh Đa Thiết Bị (Cloud Framing Sync)
- Mã hóa siêu dữ liệu an toàn `<!--ICELAUCH_META:...-->` lưu trong mô tả của Game và Media, đảm bảo đồng bộ 100% danh sách ảnh mô tả/screenshots, vị trí căn ảnh (`x`, `y`), độ phóng to (`zoom`) và độ sắc nét (`sharpen`) giữa các máy tính và điện thoại mà không làm ảnh hưởng đến cấu trúc bảng SQL Supabase.

### 2.5 Khắc Phục Lỗi Viền Cong `)` Đè Lên Cạnh Thẻ Phim/Game Trên PC
- Di dời toàn bộ các nút điều hướng cuộn ngang của giá phim/game (`GenreShelfScroller`) lên hàng tiêu đề trên cùng cạnh nút "Xem tất cả" (theo tiêu chuẩn Netflix / Steam), loại bỏ hoàn toàn nút bấm tròn trôi nổi cắt ngang mép poster thẻ.

### 2.6 Khắc Phục Lỗi File `MediaView.tsx`
- Khôi phục đầy đủ props điều khiển phát âm thanh và kết nối trơn tru với Máy hát đĩa than `VinylTurntablePlayer`.

---

## 2. Các Nâng Cấp Nổi Bật Trong Phiên Bản v1.1.0 (Extras Hub & Core Refinements)

### 2.1 Tab Mới: [✨ Tiện Ích] (Extras Hub)
- 🎮 **IceController (Tay Cầm Ảo & Điều Khiển PC):**
  - Biến điện thoại thành tay cầm chơi game chuyên nghiệp (D-pad, Analog Stick 360°, ABXY, LB/RB/LT/RT) hoặc Trackpad chuột + bàn phím ảo.
  - Kết nối không dây trực tiếp tới PC qua WiFi nội bộ (WebSocket cổng `18999`) với độ trễ siêu thấp (<5ms), tự động quét IP máy tính, phản hồi rung cảm ứng (Haptic feedback) chân thực.
- ⚡ **IceDrop (Chia Sẻ Dữ Liệu Tức Thì):**
  - **Chia sẻ qua Đám Mây (Cloud Drop):** Gửi văn bản, liên kết nhanh giữa các thiết bị với cơ chế tự hủy (TTL) sau 10 phút, tối đa 5 mục, sinh mã PIN 4 số ngẫu nhiên giúp nhận chéo dữ liệu giữa các tài khoản khác nhau.
  - **Chia sẻ Bluetooth / P2P nội bộ:** Chia sẻ trực tiếp file, ảnh, video không qua máy chủ đám mây, ghép nối nhanh qua mã 4 số bảo mật.
- 📺 **Floating Mini Player (Picture-in-Picture):** Cửa sổ video thu nhỏ nổi ở góc dưới màn hình giúp người dùng vừa xem phim/trailer vừa lướt tìm game khác.

### 2.2 Quản Lý Vị Trí Cài Đặt Game & Bộ Nhớ Ổ Đĩa
- Thêm nút bánh răng `⚙️` cạnh nút `[Tải Game]` tại Thư Viện và Trang Chi Tiết Game.
- Hiển thị trực quan toàn bộ ổ đĩa trên máy tính (`C:\`, `D:\`), dung lượng trống còn lại, tiến độ % ổ đĩa.
- Cho phép người dùng duyệt thư mục cài đặt tùy chọn và tùy chọn "Đặt làm vị trí mặc định cho các game sau".

### 2.3 Quản Lý Tài Khoản Người Dùng (Admin Management Panel)
- Bảng quản trị người dùng chuyên sâu dành riêng cho Master Admin: xem danh sách, tìm kiếm theo tên, sửa thông tin, đặt lại mật khẩu nhanh.
- **Cơ chế kỷ luật & Cấm tài khoản:** Cho phép cấm tài khoản theo khoảng thời gian (`1 Giờ`, `1 Ngày`, `7 Ngày`, `30 Ngày`, `Vĩnh Viễn`) kèm lý do cụ thể. Chặn đăng nhập tức thì kèm thông báo thời hạn cấm rõ ràng.
- Khóa chặt cơ chế đăng ký: Loại bỏ hoàn toàn tùy chọn tạo tài khoản Admin từ giao diện đăng ký của người dùng; tài khoản Admin chỉ có một và quản trị bằng mã PIN bảo mật.

### 2.4 Sửa Lỗi Xác Thực Admin Trên Điện Thoại
- Sử dụng thuật toán Web Crypto SHA-256 an toàn giúp người dùng điện thoại Android mở khóa Admin mượt mà không còn bị đơ hoặc lỗi do thiếu `window.api`.

### 2.5 Phân Trang Kho Game & Giải Trí Tối Ưu
- **Trên Điện Thoại:** Hiển thị danh mục dưới cùng 10 mục (5 hàng x 2 cột), có nút `[Xem Thêm]` giúp cuộn trang siêu mượt mà không bị giật lag.
- **Trên Máy Tính:** Hiển thị danh mục dưới cùng 24 mục (4 hàng x 6 cột), kèm nút `[Xem Thêm]` mở rộng tức thì.

### 2.6 Yêu Cầu Đăng Nhập Trước Khi Lưu & Tải Về
- Mở popup yêu cầu đăng nhập thân thiện khi người dùng khách (Guest) bấm Lưu game/phim vào thư viện hoặc bấm Tải game, đảm bảo dữ liệu cá nhân được lưu trữ đúng vào tài khoản cá nhân.

---

## 3. Các Nâng Cấp Trong Phiên Bản v1.0.4

### 2.1 Hệ Thống Tài Khoản & Bảo Mật Mới
- **Tài khoản Admin (Quản Trị Viên):** Bảo vệ bằng **Mã PIN Admin** như cơ chế bảo mật hiện tại, có phím số ảo và hỗ trợ phím vật lý.
- **Tài khoản Người Dùng (Client):** Sử dụng **Tên đăng nhập (Username)** + **Mật khẩu** (chữ & số, mã hóa an toàn SHA-256 kèm Salt bảo mật, hỗ trợ nút icon mắt ẩn/hiện mật khẩu).
- **Tính năng Quên Mật Khẩu:** Người dùng có thể gửi yêu cầu đặt lại mật khẩu tới Admin để được phê duyệt nhanh chóng.
- **Tự động đăng nhập & Cập nhật:** Ghi nhớ đăng nhập (Remember Login) ở các lần mở app bình thường; tự động yêu cầu đăng nhập lại an toàn khi nâng cấp app lên phiên bản mới.

### 2.2 Tái Cấu Trúc Cơ Chế Đồng Bộ Cloud (Admin Upload vs User Safe Sync)
- **Dành riêng cho Admin:**
  - Nút **`[☁️ Tải Lên Cloud (Publish)]`**: Xuất bản toàn bộ Game, Phim và Gói mở rộng từ máy Admin lên Supabase làm phiên bản nguồn chuẩn cho toàn bộ người dùng (không lo bị dữ liệu cũ trên Cloud đè mất).
  - Nút **`[📥 Tải Danh Mục Mới (Pull)]`**: Kéo danh mục chuẩn từ Cloud về máy khi cần.
- **Dành cho Người Dùng:** Nút **`[🔄 Đồng Bộ Ngay]`** chỉ tải danh mục mới nhất và đẩy tiến độ xem phim/danh sách game cá nhân của người dùng lên Cloud, bảo vệ toàn vẹn dữ liệu của Admin.

### 2.3 Gói Mở Rộng Game (DLC / Patch Việt Hóa / Patches)
- Thêm nút **`[🧩 Gói Mở Rộng]`** tại trang chi tiết Game (cả PC và Điện thoại).
- Cho phép Admin thêm tên gói, phân loại (`Việt Hóa`, `DLC`, `Update`, `Mod`), viết hướng dẫn cài đặt và thêm danh sách link tải (Link chính + Link dự phòng).

### 2.4 Hệ Thống Link Dự Phòng (Fallback Mirrors)
- Hỗ trợ nhiều link tải cho Game và nhiều link phát cho Phim/Video.
- Tự động chuyển sang link dự phòng tiếp theo khi link chính gặp lỗi mạng, HTTP 404, hoặc Google Drive quota limits.

### 2.5 Tối Ưu Trải Nghiệm Mobile (Tìm Kiếm & Điều Hướng Cử Chỉ)
- **Khử giật lag ô tìm kiếm:** Tách biệt luồng gõ chữ với tiến trình lọc danh sách bằng `useDeferredValue`, phản hồi tức thì 60fps khi gõ bàn phím.
- **Bàn phím Android thông minh:** Tích hợp thuộc tính `enterKeyHint="search"`, chuyển phím "Xuống dòng" trên bàn phím ảo thành nút icon kính lúp "Tìm kiếm" màu xanh; bổ sung nút `[🔍 Tìm]` vật lý cạnh ô nhập.
- **Cử chỉ vuốt cạnh / Phím Back:** Tích hợp `@capacitor/app` chặn việc văng app, cho phép vuốt từ cạnh màn hình hoặc bấm phím Back để tuần tự đóng modal, quay lại trang trước và chỉ thoát app khi đang ở trang chủ gốc.

### 2.6 Khắc Phục Lỗi Hình Nền PC & Checksum CI/CD
- **Sửa lỗi hình nền che nút trên PC:** Cố định `AppWallpaper` với `pointerEvents: 'none'`, `zIndex: 0` và thiết lập `isolation: isolate`, đảm bảo chuột luôn xuyên thấu 100% qua hình nền, nội dung và nút bấm luôn nằm phía trên.
- **Sửa lỗi Checksum `latest.yml` 404:** Tinh chỉnh kịch bản phát hành GitHub Actions để các bản TV (`tv-v*`) không cướp nhãn `Latest` của bản Windows PC, loại bỏ triệt để lỗi 404 Checksum khi kiểm tra cập nhật trên máy tính.
- **Hiển thị Release Notes Rich Text:** Chuyển đổi mã HTML thô thành giao diện xem trước tính năng mới sang trọng với thanh cuộn mượt mà.

---

## 3. Kiến Trúc Cài Đặt Đa Nền Tảng

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       ICELAUCH SETTINGS ARCHITECTURE                        │
├───────────────────────┬─────────────────────────┬───────────────────────────┤
│    🖥️ WINDOWS PC      │    📱 ANDROID PHONE     │      📺 ANDROID TV        │
│   (SettingsView.tsx)  │ (MobileSettingsView.tsx)│    (TVSettingsView.tsx)   │
├───────────────────────┼─────────────────────────┼───────────────────────────┤
│ • Căn giữa cân đối    │ • Danh sách thẻ cuộn    │ • Giao diện 10-foot       │
│ • Admin: Nút Publish  │ • Thẻ đồng bộ chạm 1-tap│ • 100% Remote D-pad       │
│   & kéo dữ liệu Cloud │ • Bỏ thư mục ổ đĩa PC   │ • Hào quang vàng neon     │
│ • User: Đồng bộ an    │ • Bỏ nhập key/URL SQL   │ • Không cần gõ phím text  │
│   toàn & chu kỳ ngầm  │ • Chọn hiệu ứng & SFX   │ • Toggle trailer & SFX    │
└───────────────────────┴─────────────────────────┴───────────────────────────┘
```

1. **🖥️ Màn hình Windows PC ([`SettingsView.tsx`](file:///c:/Icelauch/src/renderer/src/components/common/SettingsView.tsx)):**
   - Đã căn giữa chuẩn mực `max-w-5xl mx-auto px-8 py-8`, loại bỏ triệt để lỗi lệch sang trái trên màn hình rộng 2K/4K.
   - **Phân tách vai trò rõ ràng:** Người dùng thường chỉ thấy nút **[ 🔄 Đồng Bộ Ngay ]** và menu chọn chu kỳ tự động đồng bộ ngầm (3p, 5p, 15p, 30p, Tắt). Toàn bộ ô nhập URL, Anon Key và mã SQL được bảo vệ sau lớp khóa mã PIN Admin.
2. **📱 Màn hình Điện thoại ([`MobileSettingsView.tsx`](file:///c:/Icelauch/src/renderer/src/components/mobile/MobileSettingsView.tsx)):**
   - Thiết kế dạng thẻ cuộn dọc chuẩn chạm (iOS / Android Settings), loại bỏ các tab ngang rườm rà.
   - Cắt bỏ các tùy chọn desktop không phù hợp như đường dẫn ổ đĩa PC `C:\Icelauch\Games`, giải nén 7z, cấu hình SQL/API Key.
   - Nút đồng bộ chạm lớn, bộ chọn chu kỳ dạng chip bấm nhanh, tùy chỉnh âm thanh SFX và 6 chủ đề mùa sống động.
3. **📺 Màn hình Android TV ([`TVSettingsView.tsx`](file:///c:/Icelauch/src/renderer/src/components/tv/TVSettingsView.tsx)):**
   - Thiết kế 10-foot Leanback chuẩn phòng khách với các thẻ bấm to, chữ tương phản cao, dễ nhìn từ khoảng cách 3 mét.
   - **Điều khiển 100% bằng Remote TV (D-pad):** Lên/Xuống/Trái/Phải/OK kèm hiệu ứng hào quang vàng neon (Amber Halo) bao quanh thẻ đang chọn.
   - **Không cần nhập văn bản:** Các nút bấm chuyển đổi tuần hoàn (`5 phút → 15 phút → 30 phút → Tắt`), công tắc Bật/Tắt trailer và âm thanh remote một chạm.

---

### 2.3 Rạp Chiếu Phim Cá Nhân & Bộ Đệm RAM 16MB Ring Buffer
- **Công nghệ Streaming Proxy Bộ Nhớ RAM 16MB ([`streamProxy.ts`](file:///c:/Icelauch/src/main/services/streamProxy.ts)):**
  - Thay vì lưu các file đệm tạm thời vào ổ cứng gây hao mòn SSD, hệ thống sử dụng bộ đệm vòng (Ring-Buffer) 16MB trực tiếp trên RAM máy tính.
  - Hỗ trợ đầy đủ tiêu chuẩn HTTP Range Requests (mã 206 Partial Content), cho phép tua phim đến bất kỳ mốc thời gian nào mà không phải tải lại từ đầu.
- **Tốc độ phản hồi tức thì (< 0.5s):**
  - Cache mã truy cập Google Drive Token 30 phút, mở phim ngay lập tức trong chớp mắt.
  - Tích hợp lớp phủ hiệu ứng rạp chiếu phim mạ vàng sang trọng khi tải tập mới.
- **Cầu nối YouTube Bridge Cục Bộ:**
  - Giải quyết dứt điểm các lỗi YouTube Error 152-4 và Error 153 khi nhúng trailer trong môi trường desktop và TV.

---

### 2.4 Đồng Bộ Đám Mây Đa Thiết Bị (Supabase BaaS) & Lưu Trữ Ảnh CDN
- **Cơ sở dữ liệu đám mây PostgreSQL:**
  - Bảng hồ sơ thành viên (`icelauch_profiles`).
  - Bảng dữ liệu cá nhân hóa (`icelauch_user_data`): Thư viện game cá nhân, tiến độ xem phim dở, danh sách bài hát yêu thích.
  - Bảng danh mục game & phim chung (`icelauch_games`, `icelauch_media`, `icelauch_playlists`).
- **Kho lưu trữ ảnh công khai (Supabase Storage):**
  - Tự động tải các file ảnh bìa, banner lên bucket `icelauch-assets` và chuyển đổi thành đường dẫn CDN vĩnh viễn, giúp mọi thiết bị (máy tính khác, điện thoại, Android TV) đều tải được ảnh bìa sắc nét mà không cần chia sẻ thư mục máy tính.
- **Đồng bộ tự động ngầm:**
  - Tự động đồng bộ 2 chiều khi mở ứng dụng, định kỳ ngầm theo số phút bạn thiết lập và đồng bộ lần cuối trước khi tắt app.

---

## 3. Cấu Trúc Thư Mục Dự Án

```
C:\Icelauch\
├── .github/workflows/       # Kịch bản CI/CD GitHub Actions tự động build .exe & .apk
│   └── release.yml
├── android/                 # Dự án native Android (Capacitor + Android TV Leanback)
│   ├── app/
│   │   ├── src/main/AndroidManifest.xml
│   │   └── build.gradle
│   └── gradlew.bat
├── build/                   # Biểu tượng icon ứng dụng phục vụ đóng gói
│   └── icon.png
├── 7z/                      # Bộ công cụ giải nén 7-Zip 64-bit portable
│   ├── 7z.exe
│   └── 7z.dll
├── scripts/                 # Kịch bản khởi động và biên dịch tiện ích
│   ├── build-android.bat    # Biên dịch nhanh file APK Android
│   └── launch.cjs
├── Games/                   # Thư mục cài đặt và chứa các game đã giải nén
├── Downloads/               # Thư mục tạm chứa các file nén trong quá trình tải
├── Data/                    # Thư mục lưu trữ cơ sở dữ liệu và cấu hình cục bộ
│   ├── covers/              # Thư mục ảnh bìa và banner cục bộ
│   ├── media_downloads/     # Video/Audio tải về để xem offline
│   ├── data.json            # Cơ sở dữ liệu chính
│   └── data.json.bak        # Bản sao lưu an toàn tự động
├── src/
│   ├── main/                # Tiến trình Electron chính & Local Streaming Proxy
│   ├── preload/             # Context Bridge bảo mật
│   └── renderer/            # Giao diện người dùng React 19 + Tailwind CSS v4
│       ├── components/
│       │   ├── common/      # SettingsView, DeviceSelectionModal, v.v.
│       │   ├── mobile/      # MobileSettingsView, MobileHomeView, v.v.
│       │   └── tv/          # TVSettingsView, DeviceTVFrame, v.v.
│       └── services/        # platformAdapter (Supabase REST API trực tiếp)
├── package.json
└── vite.config.ts
```

---

## 4. Hướng Dẫn Vận Hành & Sử Dụng

1. **Khởi động ứng dụng phát triển trên PC:**
   ```powershell
   cd C:\Icelauch
   npm start
   ```
2. **Bảo Mật Quản Trị Viên (Admin Mode):**
   - Các tính năng quản trị hệ thống (cấu hình Supabase, thêm/sửa/xóa game & phim) được bảo vệ bằng mã PIN an toàn.
   - Quản trị viên có thể tùy ý thiết lập và đổi mã PIN (từ 4 đến 10 số) bất cứ lúc nào trong mục **Cài Đặt > Bảo Mật Quản Trị**.
3. **Chuyển đổi giao diện giữa các thiết bị trên PC:**
   - Khi đang ở quyền Admin, bấm vào huy hiệu thiết bị ở thanh điều hướng để giả lập giao diện: **Windows PC**, **Điện Thoại Di Động** hoặc **Android TV** với điều khiển Remote ảo.
4. **Cài đặt APK trên Android TV / Smart TV:**
   - Chép file `Icelauch-universal.apk` vào USB, cắm vào Android TV / TV Box và mở bằng ứng dụng File Manager trên TV để cài đặt.
   - Sau khi cài đặt, Icelauch sẽ xuất hiện ngay trên hàng ứng dụng chính của Android TV.
