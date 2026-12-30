# BÀI LÀM PHA 2 – HACKATHON 01 (ĐỀ ÔN TẬP)

- **Mã đề:** Ôn tập
- **Họ tên:** Võ Phan Đăng Khoa (N26DTCN014)
- **Lớp:** cNtt1
- **Link repository:**https://github.com/khoavo050408-crypto/CNTT1_GDWeb_OnTap.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file cinesao/css/style.css.

- [x] Ảnh co giãn
- [x] Thẻ phim 1 / 2 / 3 mỗi hàng
- [x] Header, hero, chân trang xếp dọc dưới 768px
- [x] Sidebar dưới nội dung dưới 1024px, bên phải từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `.layout { flex-direction: column; }` thiếu `align-items: stretch` | Dưới 1024px, sidebar (và khối nội dung) không rộng hết khung vì vẫn giữ `align-items: flex-start` của Mục 4.6 | Thêm `align-items: stretch;` cho `.layout`, và đặt lại `flex-start` từ 1024px |
| 2 | Trong `@media (min-width: 1024px)`: `.movie-card { flex-basis: 33.33%; }` | Từ 1024px chỉ có 2 thẻ mỗi hàng, vì 3 thẻ 33.33% cộng 2 khoảng cách 1.5rem vượt quá 100% | Đổi thành `flex-basis: 30%;` |
| 3 | Thiếu `.hero-img { width: 100%; }` ở quy tắc gốc | Dưới 768px ảnh hero chỉ rộng 45% (theo Mục 4.6), không rộng hết khung | Thêm `.hero-img { width: 100%; }` ở quy tắc gốc, giữ `45%` từ 768px |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ phim trên hàng đầu | Chiều rộng thẻ phim đầu tiên (px) | Sidebar nằm bên phải hay bên dưới | Trang có cuộn ngang không |
|---|---|---|---|---|
| 390px | 1 | 351 | Bên dưới | Không |
| 768px | 2 | 331.77 | Bên dưới | Không |
| 1280px | 3 | 246 | Bên phải | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Số đo ở cả 3 bề rộng khớp yêu cầu Mục 4.7, trang không cuộn ngang.
