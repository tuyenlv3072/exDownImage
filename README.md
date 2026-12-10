# exDownImage

Tiện ích mở rộng trình duyệt (Chromium Manifest V3) giúp **tải toàn bộ ảnh sắc nét theo đúng thứ tự trang (`01`, `02`, `03`...)** từ mọi trang web — đặc biệt tối ưu cho các trang đọc truyện tranh / manga / webtoon có tải lười, giấu link CDN, cắt ghép mảnh ảnh, hoặc chặn F12.

> **Tải bản cài đặt mới nhất (không cần cài Node.js hay lập trình):**
>
> **[⬇ Tải exDownImage v1.2.0 (.zip) tại mục Releases](https://github.com/tuyenlv3072/exDownImage/releases/latest)**

---

## Tính năng chính

- **Chạy trên mọi trang web** — tự động chọn cách lấy ảnh nét nhất (tải file gốc `srcset`/`data-original`, đọc trực tiếp `<canvas>`, ghép lại cụm ảnh cắt mảnh thành 1 file liền mạch, hoặc dự phòng chụp cắt màn hình).
- **Lọc thông minh ưu tiên nội dung chính:** Tự tích chọn sẵn cụm trang truyện/ảnh chính, tách riêng logo, icon, banner quảng cáo xuống mục **Ảnh phụ** (mặc định không tích, chỉ tải nếu bạn tự chọn).
- **Đánh số chuẩn thứ tự đọc (`01, 02, 03...`):** Luôn đánh số liền mạch theo đúng ảnh bạn tích chọn (tự đệm `001` nếu từ 100 ảnh trở lên), có nút đảo chiều **Phải → Trái** cho truyện Nhật.
- **3 chế độ gom ảnh linh hoạt:**
  - **Quét nhanh:** Lấy ngay ảnh đang hiện sẵn trên trang.
  - **▶ Tự cuộn gom ảnh:** Tự kéo từ đầu đến cuối trang (dọc hoặc ngang), gom và giữ lại ảnh ngay khi hiện ra (chống trang xóa ảnh cũ khi cuộn xa).
  - **● Ghi khi lật trang:** Dành cho trang chỉ hiện 1–2 trang một lần — bạn lật tay tới đâu, tiện ích tự bắt và nối đuôi tới đó.
- **Công cụ Chọn vùng:** Rê chuột (hoặc chạm trên điện thoại) để khoanh đúng khung chứa ảnh muốn tải.
- **Chạy trên cả Máy tính & Điện thoại Android:**
  - Máy tính: dùng **Side Panel** gọn bên phải, kèm chế độ **Khung nổi (`Alt + Shift + E`)** để né các trang chống F12 đo chiều rộng cửa sổ.
  - Điện thoại Android: tự mở **Khung trượt nổi** tối ưu cảm ứng, tự thu gọn thành viên thuốc nhỏ khi đang cuộn/lật trang.
- **Tùy chọn làm nét ảnh (mặc định là Ảnh gốc):** Hỗ trợ giữ nguyên **Ảnh gốc (Mặc định)**, **Sắc nét 1×**, **Phóng nét 2×** (GPU WebGL2 siêu nhẹ) kèm **Sạch nền manga** và cửa sổ **Phóng 100% soi Trước / Sau**.
- **Xuất file gọn gàng:** Tải thành 1 file **`.zip`** (mặc định, giữ nguyên chất lượng) hoặc tải vào **thư mục con** (trên máy tính).

---

## Hướng dẫn cài đặt

### 1. Trên Máy tính (Chrome / Edge / Brave / Cốc Cốc)

1. Vào trang **[Releases mới nhất](https://github.com/tuyenlv3072/exDownImage/releases/latest)** và tải file **`exDownImage-v1.2.0.zip`**.
2. **Giải nén** file `.zip` ra một thư mục cố định trên máy (ví dụ: `exDownImage-v1.2.0`, tránh xóa thư mục này sau khi cài).
3. Mở trình duyệt và truy cập địa chỉ:
   - Chrome / Brave / Cốc Cốc: `chrome://extensions`
   - Microsoft Edge: `edge://extensions`
4. Bật công tắc **Developer mode (Chế độ dành cho nhà phát triển)**.
5. Bấm **Load unpacked (Tải tiện ích đã giải nén)** và chọn đúng thư mục bạn vừa giải nén (bên trong có file `manifest.json`).
6. Ghim biểu tượng **exDownImage** (mũi tên tải màu xanh tím) lên thanh công cụ và sử dụng ngay.

---

### 2. Trên Điện thoại Android (Edge Mobile / Mises Browser / Lemur Browser / Kiwi Browser)

> *Lưu ý: Ứng dụng Google Chrome mặc định trên điện thoại và Safari trên iPhone chưa hỗ trợ cài trực tiếp tiện ích mở rộng dạng `.zip`.*

1. Tải thẳng file **`exDownImage-v1.2.0.zip`** từ mục **[Releases mới nhất](https://github.com/tuyenlv3072/exDownImage/releases/latest)** về điện thoại (**không cần giải nén**).
2. Mở trình duyệt hỗ trợ extension trên Android (ví dụ **Mises Browser**, **Lemur Browser**, **Kiwi Browser**, hoặc **Edge Android** bản hỗ trợ nạp `.zip`/`.crx`).
3. Vào mục **Extensions (Tiện ích mở rộng)** → bật **Developer mode**.
4. Chọn **Load from `.zip`** (hoặc `+ (from .zip/.crx/.user.js)`) → chọn đúng file `exDownImage-v1.2.0.zip` vừa tải.
5. Mở trang web/truyện bất kỳ → bấm biểu tượng **exDownImage** để mở **Khung trượt nổi** từ dưới màn hình.

---

## Hướng dẫn sử dụng nhanh

1. Mở trang web hoặc chap truyện bất kỳ → bấm biểu tượng **exDownImage** trên thanh công cụ.
2. Chọn chế độ gom ảnh phù hợp:
   - Trang đã hiện sẵn hết ảnh → bấm **Quét nhanh**.
   - Trang truyện dài phải kéo mới tải hết ảnh → bấm **▶ Tự cuộn gom ảnh** rồi chờ chạy xong.
   - Trang chỉ hiện từng trang và phải bấm mũi tên lật → bấm **● Ghi khi lật trang**, tự lật từ trang 1 đến hết rồi bấm **⏹ Kết thúc ghi**.
   - Trang bố cục lạ lọc chưa chuẩn → bấm **Chọn vùng** rồi bấm chọn khung chứa ảnh trên trang.
3. Kiểm tra danh sách ảnh trong **Nội dung chính** (đã đánh số sẵn `01, 02, 03...`).
   - Nhấn vào bất kỳ ảnh nào để xem phóng to, dùng **Phóng 100%** để soi nét hoặc bấm **Chụp lại (Màn hình)** riêng nếu 1 tấm nào bị lỗi ghép.
   - Nếu gặp trang ẩn sâu WebGL hoặc tự xóa `blob:`, bấm nút **Bật & tải lại** hiện trên bảng (chỉ bật riêng cho tên miền đó, không ảnh hưởng trang khác).
4. (Tùy chọn) Ở mục **Làm nét** phía dưới cùng: giữ nguyên **Ảnh gốc (Mặc định)**, hoặc chọn **Sắc nét 1×** / **Phóng nét 2×** (+ **Sạch nền manga** nếu cần).
5. Bấm **⬇ Tải ZIP** (khuyên dùng trên cả máy tính & điện thoại) hoặc **📁 Thư mục** (máy tính).

### Mẹo khi gặp trang chặn F12 trên máy tính
Một số trang đo độ rộng cửa sổ khi mở Side Panel bên phải và hiểu nhầm là đang mở F12. Nếu gặp trường hợp đó:
- Nhấn phím tắt **`Alt + Shift + E`**, hoặc
- Nhấn **chuột phải trên trang → Mở exDownImage (Khung nổi né chống F12)**, hoặc
- Bấm nút **Khung nổi** ở góc bảng Side Panel (có thể bấm **Về Side Panel** bất cứ lúc nào để đổi lại).

---

## Câu hỏi thường gặp

- **Tiện ích có gửi dữ liệu hay ảnh của tôi ra máy chủ ngoài không?**
  Không. Mọi thao tác quét, ghép mảnh, làm nét (WebGL2/CPU) và đóng gói `.zip` đều chạy 100% cục bộ trên trình duyệt của bạn.
- **Tại sao khi cập nhật bản mới tôi cần tải lại?**
  Vì cài thủ công qua Developer Mode nên trình duyệt không tự cập nhật từ cửa hàng. Khi có bản mới ở mục **Releases**, bạn tải file `.zip` mới, giải nén đè vào thư mục cũ (hoặc chọn lại thư mục mới) rồi bấm nút **↻ Reload** trên thẻ tiện ích.
