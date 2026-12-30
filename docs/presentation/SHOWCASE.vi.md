<p align="center"><img src="images/banner-vi.png" alt="Hermes Inbox Organizer"></p>

# Showcase: Hermes Inbox Organizer

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Phân loại Gmail mới vào tám nhãn và để Hermes soạn nháp thư cần trả lời.

Tải về: [PowerPoint](hermes-inbox-organizer-vi.pptx) · [PDF](hermes-inbox-organizer-vi.pdf)

## Hộp thư của bạn thay đổi thế nào

| Trước đây | Với dự án này |
| --- | --- |
| Bản tin và hoá đơn che mất thư cần xử lý | Chỉ 1: To Respond và 2: FYI ở lại hộp thư đến |
| Trả lời thư luôn bắt đầu từ trang trắng | Bản nháp theo giọng của bạn đã nằm sẵn trong chuỗi thư |
| Quên mất ai chưa trả lời mình | Thư bạn đã gửi chuyển sang 6: Awaiting Reply |

## Cách plugin xử lý thư

<img src="images/features-vi.png" alt="Tám nhãn đánh số; Luật trước, mô hình sau; Bản nháp trả lời; Học từ chỗ bạn sửa; Nhiều tài khoản; Token được mã hoá">

## Từ thư mới đến bản nháp

<img src="images/flow-vi.png" alt="Báo thư mới → Kéo về → Phân loại → Gắn nhãn → Soạn nháp">

## Kho gồm những gì

| Thành phần | Nhiệm vụ |
| --- | --- |
| hermes_inbox_organizer/ | Plugin: daemon, phân loại, nhãn, công cụ, dashboard |
| oauth-callback/ | Trang tĩnh hiện mã OAuth để bạn dán lại |
| deploy/ | Hook khởi động và shim cho dashboard |
| docs/ | Hướng dẫn Google Cloud, OAuth, đồng bộ, bảo mật, dashboard |
| tests/ | Bộ test chạy offline |

## Bốn bước tới nhãn đầu tiên

1. Cài gói bằng pip vào môi trường của Hermes
2. Tạo Google Cloud project, OAuth client và topic Pub/Sub
3. Chạy hermes-inbox-organizer setup rồi status
4. Khởi động lại Hermes và kết nối Gmail bằng chat

```bash
pip install "hermes-inbox-organizer[live]"
hermes plugins enable inbox_organizer

# Google Cloud once: docs/google-bootstrap.md (about 10 minutes)
hermes-inbox-organizer setup
hermes-inbox-organizer status

# restart Hermes, then in chat: "connect a Gmail account"
```

## Trước khi nối hộp thư

- **Nội dung thư tới nhà cung cấp mô hình.** Thư chưa rõ loại được gửi tới endpoint bạn cấu hình; có thể là máy chủ cục bộ
- **Hãy publish ứng dụng OAuth.** Ở chế độ thử nghiệm, Google cho refresh token hết hạn sau 7 ngày
- **Bắt buộc có danh sách chủ sở hữu.** Không đặt danh sách này thì không ai nối được hộp thư, đây là chủ ý

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hermes-inbox-organizer-vi.pdf)
