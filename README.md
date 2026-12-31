# FB Trend Monitor

Ứng dụng **quản lý lượt tương tác và phát hiện video Facebook tăng đột biến theo phút** — tối ưu cho hệ thống nhiều kênh (50+ acc × 100+ video), chạy siêu nhẹ bằng **Rust Core + Web App / PWA** dùng chung trên **PC, iPhone và Android**.

> **Lưu ý:** Repository này **chỉ chứa bản phát hành (Releases) và hướng dẫn sử dụng**. Toàn bộ mã nguồn được lưu giữ ở kho riêng tư (private).

---

## ✨ Tính năng nổi bật

- **Quét theo phút linh hoạt (1–1440 phút):** Thiết lập trực tiếp trên giao diện, không cần khởi động lại app.
- **Quét phân tầng thông minh (Tiered Polling):** Video mới/đang viral (`hot`) quét mỗi chu kỳ, video 2–14 ngày (`warm`) quét mỗi 3 chu kỳ, video cũ (`cold`) quét mỗi 12 chu kỳ để tiết kiệm hạn mức Meta API.
- **Phát hiện tăng đột biến (Spike Detection):** Tính tốc độ điểm tương tác có trọng số ($\Delta\text{View} \times 0.1 + \Delta\text{Like} \times 1 + \Delta\text{Comment} \times 4 + \Delta\text{Share} \times 8$), so sánh với **mức nền riêng của từng acc** và lọc nhiễu bằng ngưỡng sàn + cooldown chống spam.
- **Lưu trữ SQLite WAL siêu tốc:** Kiểu `meta-stats`, lưu snapshot theo thời gian, xem biểu đồ tăng trưởng từng video trực tiếp trong app.
- **Cảnh báo tức thời:** Đẩy thông báo realtime lên PC/Mobile qua WebSocket + hỗ trợ **Telegram Bot** (tự động gom tin khi nhiều video cùng nổ trend).
- **Trình giả lập tải lớn tích hợp sẵn:** Thử nghiệm ngay **50 acc × 100 video (5.000 video)** hoặc mở rộng tới **20.000+ video**, có tua nhanh thời gian và nút **🔥 Bơm Viral Đột Biến**.
- **Cập nhật tự động bắt buộc:** Khi có bản mới trên trang Releases, ứng dụng tự khóa giao diện cũ, tải bản mới, kiểm tra mã **SHA-256**, thay thế file chạy và khởi động lại.

---

## 📥 1. Tải về & Chạy trên PC (Windows x64)

1. Vào mục **[Releases](https://github.com/GuenHiep/fb-trend-monitor-releases/releases/latest)**.
2. Tải file `fb-trend-monitor-windows-x64.exe` đặt vào một thư mục riêng (ví dụ `D:\FB-Trend-Monitor\`).
3. Nhấn đúp để chạy. Lần đầu chạy, app sẽ:
   - Mở thẳng **cửa sổ ứng dụng Desktop có giao diện quản lý, biểu đồ (chart) và danh sách** (không hiện màn hình đen CMD).
   - Tự tạo cơ sở dữ liệu SQLite tại thư mục `data\fb-trend-monitor.db`.
   - Tự khởi tạo sẵn **50 tài khoản giả lập × 100 video (5.000 video)** kèm **5 chu kỳ lịch sử** để biểu đồ và danh sách sống động ngay từ giây đầu tiên.
   - Đồng thời mở cổng mạng `http://127.0.0.1:8787` (và link LAN) để điện thoại truy cập.

*(Chạy chế độ server không giao diện trên VPS: `.\fb-trend-monitor-windows-x64.exe --headless --port 9000`)*

---

## 📱 2. Mở & cài đặt lên điện thoại (iOS / Android)

Khi app đang chạy trên PC, màn hình **Tổng quan** (và cửa sổ terminal) sẽ hiển thị đường dẫn mạng nội bộ dạng:

```text
http://192.168.1.xxx:8787
```

1. Đảm bảo điện thoại kết nối **cùng mạng Wi-Fi** với PC (hoặc dùng **Tailscale / Cloudflare Tunnel** nếu muốn xem từ xa qua 4G/5G).
2. Mở link trên Safari (iPhone) hoặc Chrome (Android).
3. Chọn **Chia sẻ → Thêm vào màn hình chính** (*Add to Home Screen*) để dùng như một app độc lập toàn màn hình.

> **Mẹo:** Trên Windows, nếu điện thoại không truy cập được, hãy cho phép `fb-trend-monitor-windows-x64.exe` (hoặc cổng `8787`) qua **Windows Defender Firewall** ở mạng Private.

---

## 🧪 3. Trải nghiệm chế độ Giả lập (50+ acc × 100+ video)

Mặc định app mở ở chế độ **Giả lập (Simulator)**:

1. Vào tab **Tài khoản & Giả lập** → chọn nhanh gói `50×100`, `100×100`, `200×100` hoặc nhập số tùy ý → bấm **Khởi tạo dữ liệu giả lập**.
2. Bấm nút **🔥 Bơm Viral** ở thanh trên cùng để kích hoạt đột biến cho một vài video ngẫu nhiên (hoặc mở biểu đồ chi tiết 1 video cụ thể rồi bấm bơm thử).
3. Bấm **↻ Quét ngay** (hoặc chỉnh **Tua nhanh** ví dụ `5` giây/chu kỳ) để xem app phát hiện spike, cập nhật bảng xếp hạng **Top Video Đang Tăng Đột Biến** và bắn cảnh báo realtime.

---

## 📡 4. Kết nối Facebook Page thật (Meta Graph API)

> Meta chỉ cung cấp API chính thức cho **Facebook Page / Page Profile** (không hỗ trợ lấy số liệu video tự động trên nick cá nhân thường).

1. Tạo App trên [Meta for Developers](https://developers.facebook.com/), lấy **Page Access Token** dài hạn cho từng Page cần theo dõi.
2. Trong app, vào tab **Tài khoản & Giả lập** → mục **Thêm Facebook Page thật** → nhập Tên Page, Page ID và Page Access Token.
3. Chuyển công tắc chế độ sang **Meta Graph API (Thật)**.
4. Vào tab **Cài đặt & Cập nhật** để đặt chu kỳ quét theo phút (khuyên dùng `5–15` phút cho 50 Page).

---

## 📨 5. Cấu hình cảnh báo Telegram Bot

1. Mở Telegram, tìm `@BotFather` → gửi lệnh `/newbot` → làm theo hướng dẫn để lấy **Bot Token**.
2. Nhắn một tin bất kỳ vào bot vừa tạo.
3. Lấy **Chat ID** của bạn (qua `@userinfobot` hoặc Chat ID của Group nhận cảnh báo).
4. Vào tab **Cài đặt & Cập nhật** → bật **Telegram Bot**, dán Token & Chat ID → bấm **Gửi tin nhắn kiểm tra** → **Lưu toàn bộ cài đặt**.

---

## 🔄 6. Cơ chế cập nhật tự động bắt buộc

- Ứng dụng kiểm tra phiên bản mới tại repo này ngay khi khởi động và định kỳ mỗi **10 phút** (hoặc bấm **Kiểm tra cập nhật ngay** trong Cài đặt).
- Khi có bản mới hơn (ví dụ từ `v0.1.0` → `v0.1.1`):
  1. App khóa toàn bộ thao tác cũ và hiện màn hình yêu cầu cập nhật.
  2. Tự động tải file `.exe` mới qua HTTPS từ GitHub Releases chính thức.
  3. Đối chiếu mã **SHA-256** và cấu trúc file thực thi trước khi thay thế.
  4. Tự thay thế binary và khởi động lại (dữ liệu `data\fb-trend-monitor.db` được giữ nguyên hoàn toàn).

---

## 📝 Lịch sử phiên bản

Xem chi tiết tại [CHANGELOG.md](./CHANGELOG.md).
