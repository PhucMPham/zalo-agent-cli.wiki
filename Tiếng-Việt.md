# zalo-agent-cli — Tiếng Việt

Công cụ CLI tự động hóa Zalo — đa tài khoản, proxy, chuyển khoản ngân hàng, thanh toán QR.

> **Cảnh báo:** API Zalo không chính thức — tài khoản có thể bị khóa. Tự chịu trách nhiệm.

## Cài đặt

```bash
npm install -g zalo-agent-cli
```

## Bắt đầu nhanh

### 1. Đăng nhập

```bash
zalo-agent login
```

Quét QR bằng **Zalo app > Quét mã QR** (không dùng camera thường). Thông tin tự động lưu tại `~/.zalo-agent-cli/`.

### 2. Tìm bạn bè

```bash
zalo-agent friend search "Phúc"
```

### 3. Lắng nghe tin nhắn (lấy thread ID)

```bash
zalo-agent listen
```

Mỗi tin nhắn đến sẽ hiện `threadId`. Dùng `--json` để lấy dạng JSON.

### 4. Gửi tin nhắn

```bash
# Gửi cho cá nhân
zalo-agent msg send <THREAD_ID> "Xin chào!"

# Gửi vào nhóm
zalo-agent msg send <THREAD_ID> "Xin chào nhóm!" -t 1
```

## Danh sách lệnh

| Nhóm lệnh | Mô tả | Docs |
|------------|--------|------|
| `msg` | Gửi tin nhắn, hình, file, voice, video, sticker, link, thẻ ngân hàng, QR | [Messages](Messages) |
| `friend` | Danh sách, tìm, thêm, xóa, chặn, biệt danh, gợi ý | [Friends](Friends) |
| `group` | Tạo, đổi tên, thành viên, cài đặt, link, ghi chú, lời mời | [Groups](Groups) |
| `conv` | Tắt thông báo, ghim, lưu trữ, ẩn hội thoại, tự xóa | [Conversations](Conversations) |
| `profile` | Xem/cập nhật hồ sơ, ảnh đại diện, quyền riêng tư | [Profile](Profile) |
| `poll` | Tạo, bỏ phiếu, đóng khảo sát | [Polls](Polls) |
| `reminder` | Tạo, sửa, xóa nhắc nhở | [Reminders](Reminders) |
| `auto-reply` | Quản lý trả lời tự động | [Auto-Reply](Auto-Reply) |
| `quick-msg` | Tin nhắn nhanh đã lưu | [Quick Messages](Quick-Messages) |
| `label` | Nhãn hội thoại | [Labels](Labels) |
| `catalog` | Cửa hàng Zalo Shop & sản phẩm | [Catalog](Catalog) |
| `listen` | Lắng nghe tin nhắn real-time, webhook, lưu JSONL | [Listener](Listener) |
| `account` | Đa tài khoản & proxy | [Accounts](Accounts) |

## Hướng dẫn

- [Đa tài khoản & Proxy](Multi-Account-&-Proxy)
- [Cài đặt trên VPS](VPS-Setup)
- [Thẻ ngân hàng & QR chuyển khoản](Bank-Card-&-QR-Payments)
- [Bảo mật](Security)

## Tính năng

- Đăng nhập QR qua HTTP server tự động (browser + terminal)
- Đa tài khoản với proxy riêng biệt (1:1)
- 90+ lệnh phủ hết tính năng Zalo
- Thẻ ngân hàng (55+ ngân hàng VN) & QR VietQR
- Lắng nghe real-time với webhook & lưu JSONL local
- Output `--json` cho mọi lệnh — scripting & AI agents
- Credentials mã hóa tại chỗ (quyền 0600)

## Ủng hộ

Nếu tool này giúp bạn tiết kiệm thời gian, hãy mua cho chúng tôi một ly cà phê!

Quét QR tại [trang chính](https://github.com/PhucMPham/zalo-agent-cli#support-us) bằng app ngân hàng bất kỳ.
