# Changelog

## v0.1.0 (2026-12-31)
- Phiên bản đầu tiên của **FB Trend Monitor** (Rust Core + embedded Responsive Web App / PWA).
- Bộ lập lịch quét theo phút (1–1440 phút) kèm chế độ quét phân tầng (`hot` / `warm` / `cold`).
- Lưu trữ SQLite WAL kiểu `meta-stats` tốc độ cao, ghi batch 5.000+ video trong 1 transaction.
- Engine phát hiện tăng đột biến (Spike Detection) có trọng số tương tác, baseline EMA riêng từng acc, ngưỡng sàn và cooldown chống spam.
- Trình giả lập (Simulator) tích hợp sẵn 50 acc × 100 video (hỗ trợ tối đa 50.000 video), tua nhanh và bơm viral đột biến.
- Hỗ trợ kết nối Meta Graph API v21.0 cho Facebook Page thật.
- Tích hợp cảnh báo Telegram Bot (có gộp tin tự động khi nhiều video cùng tăng đột biến) và WebSocket realtime.
- Cơ chế cập nhật tự động bắt buộc từ GitHub Releases có xác minh SHA-256.
