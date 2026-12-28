# G-Labs Voiceover: hướng dẫn chi tiết

[Về README](../README.vi.md) · [duckspace.net/voiceover](https://duckspace.net/voiceover/)

---

## Đăng nhập (quyền dùng đi kèm gói G-Labs)

**Voiceover không bán riêng.** Ứng dụng mở khoá cho **tài khoản của bạn có bất kỳ gói trả phí nào còn hạn**: G-Labs Studio, Auto Flow / Auto Vibes (từ gói Lite trở lên), **G-Labs Voice Studio**, **Suno Downloader** hay **Flow Music Automation**. Chỉ có gói Basic miễn phí không mở được. Xem [các gói & công cụ](https://duckmartians.info).

Bấm **Đăng nhập với Google** bằng tài khoản Google đã liên kết với gói G-Labs - ứng dụng mở trình duyệt hệ thống để đăng nhập. Máy chủ giấy phép xác nhận gói mỗi lần mở ứng dụng và tiếp tục kiểm tra lại trong lúc ứng dụng chạy; khi gói gốc hết hạn, ứng dụng khoá lại. Cấu hình dịch vụ giọng chỉ được gửi cho phiên đủ quyền, nên **cả hai bộ máy (CapCut và Edge) đều cần tài khoản đủ điều kiện**.

Ứng dụng **tự cập nhật** từ GitHub Releases: trên Windows nó tải bộ cài mới rồi chạy; trên macOS nó tải `.dmg` mới và mở ra để bạn kéo vào Applications.

---

## Lần chạy đầu tiên

1. **Mở app và đăng nhập bằng Google** với tài khoản của bạn có gói trả phí.
2. **Mở tab Đọc văn bản** và dán kịch bản - hoặc **Nhập từ file** để nạp `.txt` hay `.srt`.
3. **Chọn cách ngắt câu** (mỗi câu, mỗi dòng, hoặc gộp thông minh theo số ký tự), chọn bộ máy **CapCut** hoặc **Microsoft Edge** và một **giọng**.
4. Bấm **Tạo tất cả**. Nghe từng đoạn và tạo lại đoạn nào chưa ưng.
5. Chỉnh **tốc độ** và **khoảng lặng** giữa các đoạn nếu cần, rồi **Xuất giọng đọc** (MP3), **Xuất phụ đề** (SRT) hoặc **Xuất cả gói** (ZIP gồm cả hai).

---

## Tính năng

![Màn hình chính](screenshots/vi/cover.webp)

- **Hai bộ máy, một quy trình** - chuyển qua lại **CapCut** và **Microsoft Edge** mà không đổi gì khác: cùng bảng đoạn, cùng thiết lập, cùng cách xuất. Edge không giới hạn lượt, nên còn là lối thoát khi CapCut bị siết.
- **Tách câu thông minh** - mỗi câu một đoạn, mỗi dòng một đoạn, hoặc **gộp thông minh** theo số ký tự; từng đoạn tự tạo, nghe lại, tạo lại và tải riêng.
- **Nhập .txt / .srt** - nhập SRT giữ nguyên mốc thời gian từng câu, và **"khớp thời lượng phụ đề"** tăng tốc câu nào dài hơn ô của nó (chỉ tăng, tối đa 1.8×) để audio ghép ra bám đúng timeline phụ đề.
- **Chế độ Hội thoại** - viết `<Tên> lời thoại` mỗi dòng, gán một giọng cho mỗi nhân vật, cả đoạn hội thoại tạo trong một lượt; SRT xuất ra giữ tên nhân vật.
- **Đổi tốc độ & khoảng lặng không cần tạo lại** - hai thanh trượt tốc độ và khoảng nghỉ chỉ ghép lại tại máy: không gọi dịch vụ, không tốn lượt.
- **Xuất file** - MP3 đã ghép, SRT, hoặc cả gói ZIP. Tên tệp có số thứ tự, vài chữ đầu và thời gian, nên bản xuất mới không bao giờ ghi đè bản cũ.
- **Nghe thử giọng** - mỗi giọng có mẫu sẵn để nghe trước khi tạo; giọng đa ngôn ngữ có mẫu cho từng thứ tiếng.
- **Kho proxy** - dán proxy đủ định dạng; mỗi lượt gọi CapCut/Edge xoay vòng qua danh sách, có nút kiểm tra lại để nhận diện loại proxy và đánh dấu cái hỏng.
- **Webhook API** (tuỳ chọn bật) - máy chủ HTTP cục bộ để script và AI agent điều khiển (xem bên dưới).
- **Ghi nhớ công việc** - bản nháp kịch bản, bảng đoạn, giọng đã chọn, tốc độ, khoảng lặng, giọng yêu thích, mức zoom, ngôn ngữ và thẻ đang mở đều còn nguyên sau khi tắt mở lại.
- **Zoom toàn giao diện** (70-140%) ngay trên titlebar, bố cục co giãn thật.
- **Đóng gói sẵn ffmpeg** - không cần cài gì thêm, không cần GPU.
- **11 ngôn ngữ giao diện** - Tiếng Việt, English, हिन्दी, Türkçe, Português, 简体中文, اردو (phải-sang-trái), বাংলা, Русский, Español, ไทย.

### Nên dùng bộ máy nào?

| | CapCut | Microsoft Edge |
|---|---|---|
| Số giọng | 121 | **322**, 142 ngôn ngữ/vùng |
| Giới hạn | có hạn mức mỗi phiên | không |
| Hợp cho | chất giọng đặc trưng CapCut | làm số lượng lớn, ngôn ngữ hiếm |

Một số giọng CapCut là **một model đa ngôn ngữ** chứ không phải người bản xứ - chúng có nhãn 🌐, vì khi đọc ngôn ngữ không phải tiếng gốc sẽ hơi lơ lớ. Giọng bản địa nghe tự nhiên; nhãn này để bạn chọn cho đúng ý.

---

## Các trang

### 🔊 Đọc văn bản

![Đọc văn bản](screenshots/vi/main.webp)

Không gian làm việc chính. Dán hoặc nhập kịch bản, chọn cách ngắt câu, bộ máy và giọng, rồi **Tạo tất cả**. Mỗi dòng trong bảng đoạn nghe, tạo lại và tải riêng được. Khi đã nhập SRT, bật **khớp thời lượng phụ đề** để mỗi câu nằm đúng mốc gốc. Khung **Nghe cả bài & xuất file** phát bản đã ghép và xuất MP3, SRT hoặc cả gói ZIP.

### 💬 Hội thoại

![Hội thoại](screenshots/vi/dialogue.webp)

Viết cuộc hội thoại theo dạng `<Tên> lời thoại`, mỗi dòng một câu, rồi gán giọng cho từng nhân vật. Cả đoạn hội thoại tạo trong một lượt với giọng riêng từng khối, và SRT xuất ra giữ tên người nói.

### 🎙 Giọng đọc

![Giọng đọc](screenshots/vi/voices.webp)

Kho giọng - 322 giọng Edge và 121 giọng CapCut. Nghe thử từng giọng bằng mẫu có sẵn và đánh dấu yêu thích; giọng CapCut đa ngôn ngữ có nhãn 🌐.

### 🕘 Lịch sử

![Lịch sử](screenshots/vi/history.webp)

Mỗi lượt tạo tự lưu trong phiên làm việc hiện tại, tìm được theo nội dung, và nạp lại đúng thẻ đã tạo ra nó.

### ⚙️ Cài đặt - kho proxy

![Kho proxy](screenshots/04-proxy.png)

Dán proxy đủ định dạng (`host:port:user:pass`, `user:pass@host:port`, `socks5://…`, IPv6) vào danh sách lưu; mỗi lượt gọi CapCut/Edge xoay vòng lần lượt qua danh sách. **Kiểm tra lại** dò từng proxy, tự nhận diện loại (HTTP / SOCKS4 / SOCKS5) và đánh dấu cái hỏng để xoá một nhát. Mật khẩu được che trong danh sách.

### 🌐 Webhook API

![Webhook API](screenshots/vi/webhook.webp)

Biến Voiceover thành máy chủ tự động hoá cục bộ. Thẻ có các khối giống G-Labs Studio:

- **Điều khiển Server**: IP (`127.0.0.1` = chỉ máy này, `0.0.0.0` hoặc IP LAN = máy khác trong mạng gọi được), cổng (mặc định `8788`), URL kèm nút sao chép, **Khởi động** / **Dừng Server**, và **Tự động khởi động server khi mở app**. Khi server đang chạy thì IP và cổng bị khoá.
- **Khóa API**: gửi kèm header `X-API-Key` (hoặc `Authorization: Bearer`). **Tạo** đổi khoá mới, khoá cũ hết tác dụng ngay; **Sao chép** để chép khoá.
- **Lưu trữ kết quả**: âm thanh tạo qua webhook lưu ở thư mục riêng (`<thư mục lưu>/audio`), có dung lượng đang dùng, tự xoá tệp cũ hơn 1 / 3 / 7 / 14 / 30 ngày và nút **Dọn dẹp** chỉ đụng tới thư mục con đó.
- **Hướng dẫn sử dụng**: 5 bước từ lấy khoá tới tải kết quả, kèm nút **Mở tài liệu webhook** để gửi cho AI agent.

Bật server rồi gọi từ công cụ của bạn:

```bash
curl -X POST http://127.0.0.1:8788/api/tts \
  -H "X-API-Key: <khoá lấy trong panel>" -H "Content-Type: application/json" \
  -d '{"provider":"edge","text":"Xin chào","voice":"vi-VN-HoaiMyNeural","srt":true}'
# → { "task_id": "…" }  → chờ GET /api/status/{id}  → tải ở /api/files
```

Nộp `text` hoặc mảng `segments`, nhận một tệp `master.mp3` đã ghép (kèm tệp từng đoạn và SRT nếu yêu cầu). Xác thực bằng khoá API riêng do ứng dụng tự sinh mỗi máy; chỉ sinh giọng khi tài khoản đủ quyền; máy chủ bind `127.0.0.1` trừ khi bạn mở ra mạng LAN. Tài liệu đầy đủ - mọi endpoint, trường body và cấu trúc phản hồi - nằm ở **[WEBHOOK.md](../WEBHOOK.md)**, viết để một AI agent đọc là tích hợp được ngay.

### 🌍 Giao diện phải-sang-trái

![Giao diện tiếng Urdu](screenshots/06-rtl-urdu.png)

Giao diện đổi được giữa 11 ngôn ngữ; tiếng Urdu (اردو) dùng bố cục phải-sang-trái hoàn chỉnh.
