<h1 align="center">G-Labs Voiceover: Kịch bản thành giọng đọc MP3 kèm phụ đề SRT</h1>

<p align="center"><b>Dán kịch bản, chọn giọng CapCut hoặc Microsoft Edge, nhận một tệp MP3 đã ghép kèm phụ đề SRT khớp thời lượng.</b></p>

<p align="center">
  <a href="README.md">English</a> ·
  <b>Tiếng Việt</b>
</p>

<p align="center">
  <a href="https://github.com/duckmartians/G-Labs-Voiceover/releases/latest/download/G-Labs-Voiceover-setup.exe"><img alt="G-Labs Voiceover: Tải về Windows" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Windows-0078D6?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>
  <a href="https://github.com/duckmartians/G-Labs-Voiceover/releases/latest/download/G-Labs-Voiceover-mac-arm64.dmg"><img alt="G-Labs Voiceover: Tải về Mac Apple Silicon" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Mac%20Apple%20Silicon-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://duckspace.net/voiceover/"><img alt="Trang web" src="https://img.shields.io/badge/Trang%20web-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/voiceover/"><img alt="G-Labs Voiceover - Kịch bản thành giọng đọc MP3 kèm phụ đề SRT" src="docs/screenshots/vi/cover.webp" width="860"></a></p>

Ứng dụng biến kịch bản thành giọng đọc MP3 bằng 121 giọng CapCut và 322 giọng Microsoft Edge: tự tách câu, xuất SRT, khớp phụ đề có sẵn, hội thoại nhiều giọng, Webhook API.

**Hướng dẫn đầy đủ, ảnh và video: [duckspace.net/voiceover](https://duckspace.net/voiceover/)**

---

## Bắt đầu

### Tải về

Tải bản mới nhất từ **[Releases](https://github.com/duckmartians/G-Labs-Voiceover/releases/latest)**, rồi chọn tệp theo đúng máy:

| Máy của bạn | Tải tệp | Ghi chú |
|---|---|---|
| 🪟 **Windows (64-bit)** | [`G-Labs-Voiceover-setup.exe`](https://github.com/duckmartians/G-Labs-Voiceover/releases/latest/download/G-Labs-Voiceover-setup.exe) | Bộ cài đặt |
| 🍎 **Mac chip Apple (M1/M2/M3/M4)** | [`G-Labs-Voiceover-mac-arm64.dmg`](https://github.com/duckmartians/G-Labs-Voiceover/releases/latest/download/G-Labs-Voiceover-mac-arm64.dmg) | Chỉ cho Apple Silicon |

> **Không có bản cho Mac chip Intel** - tệp `arm64` sẽ không mở được trên máy Intel.

### Cài đặt

<details open>
<summary><b>🪟 Trên Windows</b></summary>

1. Mở tệp **`G-Labs-Voiceover-setup.exe`** vừa tải.
2. Bộ cài đã ký số, nhà phát hành **DUCKMARTIANS**. Nếu bản mới vẫn hiện bảng **"Windows protected your PC"** (SmartScreen), kiểm tra nhà phát hành là DUCKMARTIANS rồi bấm **More info** → **Run anyway**.
3. Bộ cài tự chạy (không cần quyền admin, không phải chọn thư mục): cài cho tài khoản người dùng hiện tại, tạo lối tắt ở **Start Menu** và **Desktop** rồi tự mở ứng dụng khi cài xong.
4. Mở **G-Labs Voiceover** từ Start Menu hoặc lối tắt trên Desktop.

</details>

<details open>
<summary><b>🍎 Trên macOS</b></summary>

1. Mở tệp **`.dmg`** vừa tải, rồi **kéo biểu tượng G-Labs Voiceover thả vào thư mục Applications**.
2. Vào **Applications**, **bấm chuột phải** (hoặc giữ Control rồi bấm) lên **G-Labs Voiceover** → chọn **Open** → bấm **Open** lần nữa ở hộp xác nhận. *(Ứng dụng chưa được Apple ký nên phải mở kiểu này ở **lần đầu**; những lần sau mở bình thường như mọi ứng dụng.)*
3. Nếu macOS báo **"bị hỏng / không thể mở"** hoặc không thấy nút Open, mở **Terminal** và dán lệnh sau rồi Enter:
   ```bash
   xattr -dr com.apple.quarantine "/Applications/G-Labs Voiceover.app"
   ```
   Sau đó mở lại ứng dụng.

</details>

### Các bước đầu tiên

1. **Đăng nhập** - Đăng nhập Google bằng tài khoản của bạn đang có gói trả phí - ứng dụng mở trình duyệt hệ thống để đăng nhập.
2. **Dán kịch bản** - Dán văn bản hoặc nhập `.txt` / `.srt`, chọn cách ngắt câu, bộ máy CapCut hoặc Edge, rồi chọn giọng đọc.
3. **Tạo &amp; xuất** - Bấm tạo, nghe lại từng đoạn, tạo lại những đoạn chưa ưng, rồi Xuất giọng đọc, Xuất phụ đề hoặc Xuất cả gói.

---

## Tính năng

### Đọc văn bản - hai bộ máy, một quy trình

Chuyển CapCut ↔ Edge bằng một nút, giữ nguyên bảng đoạn và tham số. Ngắt theo câu, theo dòng hoặc gộp thông minh theo số ký tự; từng đoạn tạo, nghe, tạo lại và tải về riêng được. Nhập SRT và bật "khớp thời lượng phụ đề" thì câu nào dài hơn mốc sẽ được tăng tốc vừa đủ (chỉ tăng, tối đa 1,8×). Đổi tốc độ hay khoảng lặng thì ứng dụng ghép lại ngay trên máy - không gọi lại dịch vụ, không tốn lượt.

<img alt="G-Labs Voiceover: Đọc văn bản - hai bộ máy, một quy trình" src="docs/screenshots/vi/main.webp" width="760">

### Hội thoại nhiều giọng

Viết mỗi dòng theo dạng `&lt;Tên&gt; lời thoại`, gán cho mỗi nhân vật một giọng, cả đoạn hội thoại được tạo trong một lượt; phụ đề SRT giữ nguyên tên nhân vật.

<img alt="G-Labs Voiceover: Hội thoại nhiều giọng" src="docs/screenshots/vi/dialogue.webp" width="760">

### Kho giọng

322 giọng Edge và 121 giọng CapCut, nghe mẫu trước khi tốn lượt, đánh dấu giọng yêu thích. Giọng CapCut đa ngôn ngữ có nhãn 🌐: khi đọc thứ tiếng khác tiếng gốc, giọng sẽ hơi lơ lớ.

<img alt="G-Labs Voiceover: Kho giọng" src="docs/screenshots/vi/voices.webp" width="760">

### Lịch sử tạo

Mỗi lượt tạo được tự lưu, tìm được theo nội dung và nạp lại đúng thẻ đã tạo ra nó. Kịch bản, giọng đã chọn, tốc độ, khoảng lặng, mức zoom đều còn nguyên sau khi tắt mở lại ứng dụng.

<img alt="G-Labs Voiceover: Lịch sử tạo" src="docs/screenshots/vi/history.webp" width="760">

### Webhook API

Máy chủ HTTP cục bộ (mặc định `127.0.0.1:8788`) với khoá API tự sinh để script, công cụ tự động hoá hay AI agent nộp văn bản hoặc cả kịch bản và tải về `master.mp3` đã ghép, kèm SRT nếu cần. [Story Machine](https://duckspace.net/story-machine/) dùng cổng này để đọc lời bình.

<img alt="G-Labs Voiceover: Webhook API" src="docs/screenshots/vi/webhook.webp" width="760">

---

## Tặng kèm khi có bất kỳ gói trả phí nào

Voiceover không bán riêng. Ứng dụng mở cho tài khoản có **bất kỳ gói trả phí nào còn hạn**: gói Plus / Max của G-Labs Studio, gói Lite trở lên của tiện ích Auto Flow / Auto Vibes, **G-Labs Voice Studio**, **Suno Downloader** hay **Flow Music Automation**. Chỉ có gói Basic miễn phí thì không mở được.

- Đăng nhập Google bằng chính tài khoản của bạn
- Máy chủ bản quyền kiểm tra quyền mỗi lần mở ứng dụng
- Không cần GPU, không tải mô hình
- Ứng dụng chỉ khoá khi mọi gói trả phí của bạn đều đã hết hạn

---

## Yêu cầu và thông tin

| | |
|---|---|
| **Hệ điều hành** | Windows x64 · macOS Apple Silicon |
| **Mạng** | Bắt buộc có Internet - giọng được tạo trên máy chủ CapCut / Microsoft |
| **Đã kèm sẵn** | FFmpeg - không cần cài thêm |
| **Ngôn ngữ giao diện** | 11 ngôn ngữ, gồm Tiếng Việt và English; zoom giao diện 70-140% |
| **Phiên bản** | [Xem bản mới nhất trên GitHub](https://github.com/duckmartians/G-Labs-Voiceover/releases/latest) · ứng dụng tự cập nhật |
| **Lưu ý khi cài** | Windows: bộ cài đã ký số, nhà phát hành DUCKMARTIANS (nếu SmartScreen vẫn hiện với bản mới, bấm *More info → Run anyway*); macOS chuột phải → *Open*, hoặc chạy `xattr -dr com.apple.quarantine "/Applications/G-Labs Voiceover.app"`. |

---

## Nơi lưu dữ liệu

| Gì | macOS | Windows |
|---|---|---|
| Thiết lập, bản nháp kịch bản, danh sách proxy, khoá webhook (`prefs.json`), phiên đăng nhập và mã thiết bị | `~/Library/Application Support/G-Labs Voiceover` | `%APPDATA%\G-Labs Voiceover` |
| Tệp đầu ra của Webhook (đổi được ở thẻ Webhook API, khối **Lưu trữ kết quả**) | `~/Documents/G-Labs Voiceover/output/webhook/audio` | `%USERPROFILE%\Documents\G-Labs Voiceover\output\webhook\audio` |

Văn bản của bạn được gửi tới dịch vụ giọng CapCut hoặc Microsoft Edge (qua proxy nếu bạn đã cài) để đọc. Máy chủ giấy phép G-Labs chỉ dùng để đăng nhập và kiểm tra quyền dùng.

---

## Khắc phục sự cố

**"Tài khoản chưa đủ điều kiện" sau khi đăng nhập** - tài khoản chưa có gói trả phí nào còn hạn. Mua hoặc gia hạn gói rồi bấm **Thử lại**.

**"Không kết nối được máy chủ"** - ứng dụng chưa liên hệ được máy chủ giấy phép. Kiểm tra mạng rồi bấm **Thử lại**.

**"Đã đạt giới hạn thiết bị cho tài khoản này"** - tài khoản đã dùng hết số thiết bị mà máy chủ giấy phép cho phép.

**CapCut ngừng tạo hoặc báo hết lượt** - CapCut giới hạn số lượt mỗi phiên. Chuyển bộ máy sang **Microsoft Edge** (không giới hạn), hoặc thêm proxy trong **Cài đặt**.

**Windows hiện bảng "Windows protected your PC"** - bộ cài đã ký số DUCKMARTIANS, nhưng SmartScreen vẫn có thể cảnh báo với bản vừa phát hành. Kiểm tra nhà phát hành là DUCKMARTIANS rồi bấm **More info → Run anyway**.

**macOS báo ứng dụng bị hỏng / không mở được** - ứng dụng chưa được Apple ký. Chuột phải → **Open** ở lần đầu, hoặc chạy `xattr -dr com.apple.quarantine "/Applications/G-Labs Voiceover.app"`.

**Bản cập nhật không cài được** - tải bản mới nhất thủ công từ [Releases](https://github.com/duckmartians/G-Labs-Voiceover/releases/latest).

---

## Câu hỏi thường gặp

**Làm sao để có Voiceover?**<br>
Ứng dụng không bán riêng. Mua bất kỳ gói trả phí nào ([G-Labs Studio](https://duckspace.net/g-labs-studio/), Auto Flow / Auto Vibes, [G-Labs Voice Studio](https://duckspace.net/voice-studio/), [Suno Downloader](https://duckspace.net/suno-downloader/) hay [Flow Music Automation](https://duckspace.net/flow-music-automation/)), rồi đăng nhập Voiceover bằng cùng tài khoản Google.

**Nên dùng CapCut hay Edge?**<br>
Edge: 322 giọng, 142 ngôn ngữ/vùng, không giới hạn lượt - hợp làm số lượng lớn và ngôn ngữ hiếm. CapCut: 121 giọng mang chất giọng đặc trưng của CapCut, có hạn mức mỗi phiên.

**Phụ đề có khớp video của tôi không?**<br>
Nhập tệp SRT gốc và bật "khớp thời lượng phụ đề": mỗi câu giữ mốc thời gian của nó, câu nào dài hơn mốc sẽ được tăng tốc vừa đủ (tối đa 1,8×) để tệp MP3 ghép ra khớp timeline phụ đề.

**Đổi tốc độ có phải tạo lại không?**<br>
Không. Tốc độ và khoảng lặng giữa các đoạn được ghép lại ngay trên máy, không gọi lại dịch vụ đọc.

**Có cần card đồ hoạ không?**<br>
Không. Ứng dụng không chạy mô hình AI trên máy; chỉ cần Internet.

**Văn bản của tôi gửi đi đâu?**<br>
Tới dịch vụ đọc của CapCut hoặc Microsoft Edge. Thiết lập, kịch bản và lịch sử lưu trên máy bạn; máy chủ bản quyền G-Labs chỉ dùng để đăng nhập và kiểm tra quyền. Xem [Chính sách quyền riêng tư](https://duckspace.net/privacy.html#vi).

**Webhook có lộ ra ngoài mạng không?**<br>
Mặc định webhook chỉ nghe trên `127.0.0.1` và bắt buộc có khoá API; webhook chỉ chạy khi tài khoản còn quyền dùng. Có mở ra mạng LAN hay không là do bạn quyết định.

**Có hoàn tiền không?**<br>
Voiceover đi kèm gói bạn mua, nên hoàn tiền áp dụng cho gói đó: trong 24 giờ đầu sau khi thanh toán. Chi tiết ở [Chính sách hoàn tiền](https://duckspace.net/refunds.html#vi) và [Điều khoản](https://duckspace.net/terms.html#vi).

---

## Tài liệu

- [Hướng dẫn chi tiết](docs/GUIDE.vi.md): từng trang, từng tuỳ chọn và mẹo dùng
- [Tài liệu Webhook API](WEBHOOK.md)

---

## Công cụ khác

- [G-Labs Studio](https://duckspace.net/g-labs-studio/)
- [G-Labs Voice Studio](https://duckspace.net/voice-studio/)
- [G-Labs Story Machine](https://duckspace.net/story-machine/)
- [Auto Flow](https://duckspace.net/auto-flow/)
- [Xem mọi ứng dụng](https://duckspace.net/apps/)

---

<p align="center"><a href="https://duckspace.net/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>G-Labs Voiceover là công cụ độc lập, không liên kết và không được ByteDance (CapCut) hay Microsoft tài trợ hoặc xác nhận. CapCut, Microsoft và Edge là thương hiệu của chủ sở hữu tương ứng. Các dịch vụ đọc bên thứ ba có thể thay đổi hoặc giới hạn bất cứ lúc nào; bạn tự chịu trách nhiệm tuân thủ điều khoản của từng dịch vụ.</sub>
