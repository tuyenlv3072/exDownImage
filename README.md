<div align="center">

# exDownImage

**Tải truyện tranh siêu tốc & dịch bóng thoại bằng AI ngay trên trình duyệt.**

Hỗ trợ hơn **105+ trang manga Nhật & quốc tế**, tự giải mã ảnh cắt mảnh, ghép trang đôi, làm nét GPU và xuất ZIP / thư mục đúng thứ tự trên cả **Máy tính** lẫn **Android**.

![Version](https://img.shields.io/badge/version-v2.0.0-6366f1?style=flat-square)
![Manifest](https://img.shields.io/badge/Manifest-V3-3b82f6?style=flat-square)
![Platform](https://img.shields.io/badge/Chrome%20%7C%20Edge%20%7C%20Brave%20%7C%20Android-10b981?style=flat-square)

</div>

---

## Điểm nổi bật

- **Tải cả chap chỉ trong vài giây** — 14 engine chuyên biệt dùng 1 luồng kết nối tối ưu và tải song song **8 luồng**, tự giải mã ảnh cắt mảnh / mã hóa và đánh số chuẩn `01, 02, 03...`.
- **Dịch truyện tranh bằng AI (Cloud & Local Pro)** — hỗ trợ **Gemini**, **OpenAI / OpenRouter / Ollama / LM Studio** và **Claude**. Dịch tự nhiên theo văn phong fansub tiếng Việt, kèm ô **Glossary xưng hô** riêng từng bộ, đọc **Gốc | Bong bóng | Phụ đề** ngay trong khung xem trước và **Xuất ảnh dịch** trực tiếp ra ZIP / thư mục.
- **Ghép trang đôi & làm nét bằng GPU** — tự phát hiện ghép 2 nửa trang ngang liền mạch (kèm đổi trái/phải & tách đôi 1 chạm), làm nét `1× / 2×` và làm sạch nền giấy cho manga bằng WebGL2.
- **Chạy mượt trên cả Máy tính & Android** — giao diện kính mờ Liquid Glass tối giản, tự có **Khung nổi (Overlay)** né chống F12 trên Desktop và hỗ trợ cài trực tiếp file `.zip` trên trình duyệt Android.

---

## Nền tảng hỗ trợ tải nhanh

| Nền tảng / Engine | Trang tiêu biểu |
| --- | --- |
| **GigaViewer** | Shonen Jump+, Tonari no Young Jump, Comic Days, Magapoke, Kurage Bunch, Sunday Webry, Comic Border... |
| **MANGA Plus** | `mangaplus.shueisha.co.jp` (nâng chất lượng `super_high`, giải mã XOR & ghép trang đôi) |
| **Bambi / Kodansha** | Pocket Shonen Magazine, K-Manga, Ciao Plus |
| **KadoComi** | `comic-walker.com` |
| **Pixiv** | Pixiv Illustration / Manga & **Pixiv Comic** |
| **SpeedBinb** | ~20+ trang đọc manga Nhật sử dụng SpeedBinb |
| **Comici+ / GANMA! / Square Enix** | Comic Action, GANMA!, Manga UP! Global |
| **Web Manga Nhật khác** | MangaPark, Zebrack, YanJan!, Alphapolis, Jumptoon, MangaOne, CoroCoro, Comic FUZ, MangaBox, Cycomi, Ura Sunday... |

> Với mọi trang web khác không nằm trong danh sách trên, exDownImage vẫn tự gom ảnh gốc, hỗ trợ **Ghi khi lật trang**, **Chọn vùng thủ công** và **Chế độ bắt sâu** cho ảnh `<canvas>` bị khóa.

---

## Cài đặt nhanh

Tải file **`exDownImage-v2.0.0.zip`** tại mục [**Releases**](https://github.com/tuyenlv3072/exDownImage/releases/latest).

### Máy tính (Chrome / Edge / Brave)
1. Giải nén file `exDownImage-v2.0.0.zip` vào một thư mục cố định.
2. Mở `chrome://extensions` (hoặc `edge://extensions`) → bật **Developer mode**.
3. Bấm **Load unpacked** → chọn thư mục vừa giải nén.

### Điện thoại Android (Lemur / Mises / Kiwi / Edge Canary)
1. Mở mục **Extensions** → bật **Developer mode**.
2. Chọn **Load from .zip / .crx** → chọn thẳng file `exDownImage-v2.0.0.zip` (không cần giải nén).

---

## Hướng dẫn dịch truyện bằng AI (3 bước)

1. Mở menu **`⋯` → `🌐 Dịch truyện AI`** (hoặc bấm nút **`🌐 Cài API dịch`**).
2. Chọn nhà cung cấp (**Gemini**, **OpenAI / Custom**, **Claude**), dán API key *(hoặc nhập Base URL nếu dùng Ollama / LM Studio không cần key)*.
3. Sau khi quét xong chap:
   - Bấm vào 1 ảnh → **`🌐 Dịch`** để xem trước (**Gốc | Bong bóng | Phụ đề**, chuyển trang bằng `←` / `→`).
   - Hoặc bấm **`🌐 Dịch chap`** để dịch cả chap, sau đó tích **`Xuất ảnh dịch`** rồi tải ZIP / thư mục.

---

## Có gì mới ở v2.0.0

- Bổ sung hệ thống **dịch bóng thoại bằng AI đa nhà cung cấp** (Cloud & chế độ Hybrid Local Pro GPU), hỗ trợ cả **tiếng Nhật, Anh, Hàn, Trung**, tự fallback khi model `503` quá tải.
- Mở rộng lên **14 engine tải nhanh (~105+ trang)** gồm SpeedBinb, Pixiv Comic, MangaPark, Zebrack, YanJan!, Alphapolis, Jumptoon, MangaOne, CoroCoro, Comic FUZ, MangaBox, Cycomi...
- Tối ưu **tải song song 8 luồng với 1 rule DNR duy nhất cho cả chap**, tăng tốc đáng kể trên MANGA Plus và toàn bộ các engine nhanh.
- Hỗ trợ đọc truyện ngay trong khung xem trước (`‹` / `›`, phím `←` / `→`) và xuất ảnh đã dịch trực tiếp ra ZIP / thư mục.
