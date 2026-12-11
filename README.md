# exDownImage

Extension tải ảnh chất lượng cao theo đúng thứ tự trang (`01, 02, 03...`) từ mọi trang web — đặc biệt tối ưu cho trang đọc truyện tranh / manga có ảnh cắt mảnh, khóa `<canvas>`, trang ngang bị tách đôi và bẫy chống F12. Hỗ trợ cả **Máy tính (Chrome / Edge / Brave)** và **Điện thoại Android (Lemur / Mises / Kiwi / Edge Canary)**.

---

## Tính năng nổi bật (v1.5.1)

- **Giao diện Liquid Glass tối giản:** Chỉ 1 nút chính **`Quét ảnh`** tự động thông minh + menu **`⋯`** cất gọn các công cụ nâng cao (*Quét nhanh đoạn đang xem, Ghi khi lật trang, Chọn vùng thủ công, Chế độ khung nổi né chống F12*) + thanh tiến trình `%` trực tiếp.
- **Tải siêu tốc cho các bộ đọc manga lớn:**
  - Tự nhận diện chuẩn **GigaViewer** (*Shonen Jump+, Tonari no Young Jump, Comic Days, Magapoke, Kurage Bunch, Sunday Webry...*) — giải mã lưới 4×4 về ảnh gốc sắc nét trong vài giây.
  - Hỗ trợ đọc nhanh **MANGA Plus** (nâng lên `Super High` + giải mã XOR + tự ghép trang đôi).
  - Nâng cấp **Chế độ bắt sâu** ghi & vẽ lại lệnh `drawImage` cho các trang khóa `<canvas>` tổng quát, lọc sạch nút mũi tên `<` `>` và banner/quảng cáo khỏi **Nội dung chính**.
- **Ghép trang đôi / trang ngang hoàn chỉnh:**
  - Tự động ghép 2 nửa trang ngang xếp sát nhau thành 1 tấm liền mạch (mặc định bật `Ghép đôi`).
  - Ghép thủ công 1 chạm (`◫`) trên mọi trang, kèm nút **`⇄` Đổi trái/phải** và **`✂` Tách đôi** tức thì không cần quét lại.
- **Tùy chọn làm nét & định dạng xuất (nút gạt kính 1 chạm):**
  - **Làm nét:** `Gốc` *(mặc định)* • `1×` • `2×` (GPU WebGL2 + tùy chọn `Sạch nền` cho manga) kèm cửa sổ soi 100% Trước / Sau.
  - **Định dạng:** `Gốc` *(mặc định, giữ nguyên không nén lại)* • `PNG` • `JPG` (chất lượng 92%, tự lót nền trắng).
  - Xuất **ZIP** hoặc lưu thẳng vào **Thư mục** (máy tính).

---

## Cách cài đặt

Tải file **`exDownImage-v1.5.1.zip`** mới nhất tại mục **[Releases](https://github.com/tuyenlv3072/exDownImage/releases/latest)**.

### Trên máy tính (Chrome / Edge / Brave)
1. Tải file `exDownImage-v1.5.1.zip` về máy và **giải nén** ra một thư mục cố định.
2. Mở trình duyệt, vào `chrome://extensions` (hoặc `edge://extensions`).
3. Bật **Developer mode (Chế độ nhà phát triển)** ở góc phải trên.
4. Bấm **Load unpacked (Tải tiện ích đã giải nén)** → chọn thư mục vừa giải nén.
5. Ghim biểu tượng **exDownImage** lên thanh công cụ và sử dụng!

### Trên điện thoại Android (Lemur / Mises / Kiwi Browser)
1. Tải thẳng file `exDownImage-v1.5.1.zip` về điện thoại (không cần giải nén).
2. Mở mục **Extensions** trong trình duyệt → bật **Developer mode**.
3. Chọn **Load from .zip / Load unpacked** → chọn file `exDownImage-v1.5.1.zip` vừa tải.
4. Mở trang truyện → bấm biểu tượng **exDownImage** để mở **Khung nổi Liquid Glass**.
