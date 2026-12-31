# Changelog

## v0.2.6 (2027-01-01)
- **Phân cấp `👥 Acc & Fanpage` (nhấn tên Acc để xem toàn bộ Fanpage của Acc đó):**
  - **Cột trái — Danh sách Acc (Nick Facebook):** Hiển thị `🌐 Tất cả Fanpage` cùng từng Acc với tổng số Page, tổng video, `👁️ View`, `👍 Like`, `💬 Comment`, badge số video đang hot và số Page lỗi. Có ô tìm kiếm Acc và nút `+ Acc mới`.
  - **Cột phải — Danh sách Fanpage theo Acc đang chọn:** Nhấn bất kỳ tên Acc nào bên trái sẽ lọc đúng các Fanpage của Acc đó và tự điền sẵn tên Acc khi thêm/đổi token/nhập hàng loạt.
  - **Tự nhận diện tên nick Facebook từ Meta:** Khi dùng **`🔑 Đổi Token Vĩnh Viễn`**, nếu để trống ô *Tên Acc*, app tự gọi `GET /me?fields=name` lấy đúng tên nick Facebook gắn cho toàn bộ Fanpage tìm thấy.
  - **Quản lý linh hoạt 1 bấm:** Nút **`✏️ Đổi tên Acc`** (đổi hàng loạt qua `POST /api/owners/rename`), nút **`👤`** trên từng dòng Fanpage để chuyển Page sang Acc khác, hỗ trợ cột thứ 5 (`Tên Acc`) trong **Nhập hàng loạt**, và tự nhóm Simulator thành `Acc Giả Lập #01`, `#02`...
  - **Migration SQLite an toàn:** Tự động thêm cột `accounts.owner_name` và index trên DB cũ, **không mất dữ liệu**.

## v0.2.5 (2027-01-01)
- **Công cụ `🔑 Đổi Token Vĩnh Viễn` ngay trong tab Fanpage (miễn phí 100%):** Dán `App ID` + `App Secret` + `User Access Token` ngắn hạn → app tự gọi Meta đổi sang token 60 ngày rồi lấy **Never-Expiring Page Access Token** cho từng Fanpage (hỗ trợ chế độ *chỉ cập nhật Page đang có*, *chọn từng Page mới*, hoặc *thêm tất cả*; không lưu `App Secret`).
- **Đếm đủ cả comment gốc & reply:** Chuyển truy vấn Meta Graph API sang `comments.filter(stream).summary(true).limit(0)` (tự động fallback về `comments.summary(true).limit(0)` nếu gặp lỗi mã `100`).
- **Cảnh báo Token hết hạn / lỗi API tức thì:**
  - Banner đỏ trên **Tổng quan** + hiển thị rõ lý do lỗi (vd: `Token hết hạn (190)`) ngay trên từng dòng **Fanpage**.
  - Nút **`🔑`** sửa nhanh Token cho từng Fanpage riêng lẻ (lưu xong tự xóa trạng thái lỗi và quét lại ngay).
  - Tự động gửi **1 tin cảnh báo Telegram** khi có Fanpage chuyển từ `ok → error` (không spam lặp lại ở các chu kỳ sau).
- **Chuông & thông báo màn hình Windows:** Tích hợp âm thanh chuông Web Audio + Web Notification khi phát hiện video trending (kèm công tắc bật/tắt `sound_alert_enabled` và nút **🔔 Thử chuông & thông báo** trong Cài đặt).
- **Script chạy nền 24/7 (`scripts/setup-background-24x7.ps1`):** Đăng ký (hoặc `-Uninstall`) tác vụ tự động chạy `--headless` khi đăng nhập Windows.

## v0.2.4 (2026-12-31)
- **Hiển thị chi tiết `View`, `Like`, `Comment`, `Share` & tỷ lệ tương tác (`TT %`)** đồng bộ trên toàn bộ ứng dụng:
  - **API & SQLite (`Account`):** Bổ sung tổng hợp `total_likes`, `total_comments`, `total_shares` và mức tăng mới nhất `delta_views`, `delta_likes`, `delta_comments`, `delta_shares` theo từng Fanpage.
  - **Tab `📋 Fanpage`:** Tách rõ từng cột `👁️ View`, `👍 Like`, `💬 Comment`, `↗ Share`, `TT %`, kèm nhãn `+Δ` màu xanh ngay dưới số tổng khi có tăng trưởng mới.
  - **Tab `🎬 Video & Xu hướng` & bảng Top Video trên Tổng quan:** Tách cột `View`, `Like`, `Comment`, `Share` (kèm `+Δ`) và `TT %` thay vì gộp chung.
  - **Danh sách Tài khoản nổi bật (Tổng quan):** Hiển thị nhanh `video • 👁️ view • 👍 like • 💬 cmt`.
  - **Modal chi tiết video:** Mở rộng thành 8 thẻ chỉ số (`Tổng View`, `Tổng Like`, `Tổng Comment`, `Tổng Share`, `Tỷ lệ tương tác`, `Tốc độ điểm/phút`, `Hệ số đột biến`, `Tầng quét` kèm `+Δ`) và bổ sung **bảng lịch sử 10 lần quét gần nhất**.

## v0.2.3 (2026-12-31)
- **Tách biệt hoàn toàn dữ liệu theo chế độ (`META API` ↔ `GIẢ LẬP`):** Khi ở `META API`, toàn bộ Tổng quan, Biểu đồ, Danh sách Fanpage, Video và Cảnh báo **chỉ hiển thị Fanpage & video thật** (không bị trộn 5.000 video giả lập).
- **Tab `📋 Fanpage` riêng biệt:**
  - Bảng quản lý Fanpage đầy đủ: `Follower`, `Số video`, `Tổng View`, `Tổng tương tác`, `Đang hot`, trạng thái/lần quét cuối, tìm kiếm & lọc theo trạng thái.
  - Thao tác nhanh 1 bấm: `🎬` mở danh sách video của đúng Page đó, `↗` mở thẳng Fanpage trên Facebook, `Bật/Tắt`, `Xóa`.
  - Hỗ trợ **nhập hàng loạt 50+ Fanpage** từ văn bản CSV/TXT (`Tên Page,Page ID,Page Access Token,Followers`).
- **Tách riêng tab `🧪 Giả lập`** và ẩn nút `🔥 Bơm Viral` khi đang chạy chế độ thật.
- **Lấy chính xác lượt xem Reels thật** qua `/{video_id}/video_insights` (`fb_reels_total_plays` / `total_video_views` / `blue_reels_play_count`) và tự cập nhật `followers_count` của Page.
- **Biểu đồ Top 8** hiển thị rõ cả **Tên video • Tên Fanpage**.

## v0.2.2 (2026-12-31)
- **Sửa 2 lỗi thực tế với Meta Graph API (đã kiểm chứng trên Fanpage thật `FB Trend Test Lab`):**
  - Bỏ trường `shares` khỏi truy vấn `/{page_id}/videos` và `/{page_id}/video_reels` (tránh lỗi HTTP 400 `(#100) Tried accessing nonexisting field (shares)`).
  - Hỗ trợ đọc định dạng thời gian `created_time` kiểu `%Y-%m-%dT%H:%M:%S%z` (`+0000` không dấu `:`) của Meta để phân loại chính xác video/Reel mới đăng vào tầng `hot`.

## v0.2.1 (2026-12-31)
- Thiết kế & tích hợp **logo riêng** cho FB Trend Monitor đồng bộ trên mọi nơi:
  - Icon nhúng trực tiếp vào file `fb-trend-monitor-windows-x64.exe` (đa kích thước `16–256px`).
  - Icon thanh tiêu đề cửa sổ Windows, taskbar và shortcut Desktop.
  - Logo sidebar, favicon và icon màn hình chính điện thoại PWA (`192×192`, `512×512`).

## v0.2.0 (2026-12-31)
- **Cửa sổ ứng dụng Desktop Windows gốc (WebView2):** Mở thẳng giao diện quản lý `1380×860`, **ẩn hoàn toàn cửa sổ dòng lệnh đen**. Vẫn giữ cổng LAN cho iPhone/Android truy cập cùng Wi-Fi.
- **Bộ 3 biểu đồ tương tác trực quan ngay trên Tổng quan:**
  - Biểu đồ xu hướng quét (đường diện tích `Δ View` + cột `Spike phát hiện`).
  - Biểu đồ Donut phân bổ tầng quét `Hot` / `Warm` / `Cold`.
  - Biểu đồ cột ngang Top 8 video có hệ số đột biến cao nhất (bấm trực tiếp để mở biểu đồ chi tiết).
- **Danh sách Tài khoản nổi bật** trên Tổng quan (bấm vào acc để lọc video của acc đó).
- **Biểu đồ chi tiết video kép:** Kết hợp đường tổng `Views` (cam) và cột `Δ View` (xanh) theo từng lần quét.
- **Tự động khởi tạo 5 chu kỳ lịch sử có sẵn viral** ngay lần mở đầu để biểu đồ và danh sách sống động tức thì.
- Migration SQLite tự động bổ sung `total_delta_views` cho DB cũ từ `v0.1.0` (không mất dữ liệu).

## v0.1.0 (2026-12-31)
- Phiên bản đầu tiên của **FB Trend Monitor** (Rust Core + embedded Responsive Web App / PWA).
- Bộ lập lịch quét theo phút (1–1440 phút) kèm chế độ quét phân tầng (`hot` / `warm` / `cold`).
- Lưu trữ SQLite WAL kiểu `meta-stats` tốc độ cao, ghi batch 5.000+ video trong 1 transaction.
- Engine phát hiện tăng đột biến (Spike Detection) có trọng số tương tác, baseline EMA riêng từng acc, ngưỡng sàn và cooldown chống spam.
- Trình giả lập (Simulator) tích hợp sẵn 50 acc × 100 video (hỗ trợ tối đa 50.000 video), tua nhanh và bơm viral đột biến.
- Hỗ trợ kết nối Meta Graph API v21.0 cho Facebook Page thật.
- Tích hợp cảnh báo Telegram Bot (có gộp tin tự động khi nhiều video cùng tăng đột biến) và WebSocket realtime.
- Cơ chế cập nhật tự động bắt buộc từ GitHub Releases có xác minh SHA-256.
