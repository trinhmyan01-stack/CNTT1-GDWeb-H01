# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 03
- **Họ tên: Trịnh Mỹ An**
- **Lớp: CNTT1**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file meomap/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 1 / 2 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [x] Thẻ dọc dưới 768px, nằm ngang từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `@media (min-width: 768)` | Thiếu đơn vị `px` nên trình duyệt bỏ qua toàn bộ media query này. Từ bề rộng 768px trở lên (tablet & desktop), `.hero` và `.card` vẫn bị xếp dọc (`column`) và ảnh `.hero-img` vẫn rộng `100%` thay vì nằm ngang. | Thêm đơn vị `px`: `@media (min-width: 768px)` |
| 2 | `.card { flex-direction: column; }` (thiếu xử lý `.card-img`) | Ở bề rộng dưới 768px (điện thoại), quy tắc gốc `.card-img { flex: 0 0 40%; }` vẫn còn tác dụng nên khi thẻ xếp dọc, ảnh không rộng hết thẻ (`width: 100%`). | Thêm `.card-img { flex: 0 0 auto; width: 100%; }` ở quy tắc gốc và đặt lại `.card-img { flex: 0 0 40%; width: auto; }` bên trong `@media (min-width: 768px)`. |
| 3 | `@media (min-width: 1024px) { .card { flex-basis: 50%; } }` | Từ bề rộng 1024px trở lên, vì có `gap` giữa các thẻ nên `50% + 50% + gap > 100%`, khiến 2 thẻ không thể đứng cùng một hàng mà bị rớt dòng (vẫn chỉ hiển thị 1 thẻ/hàng). | Đổi `flex-basis: 50%;` thành `flex-basis: 48%;` |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 351px | Không |
| 768px | 1 | 691.2px | Không |
| 1280px | 1 | 1140px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Ở 1280px số thẻ trên hàng đầu vẫn là 1 thay vì 2 (khác yêu cầu Mục 4.7) và ở 768px thẻ vẫn xếp dọc. Nguyên nhân là do trong `style.css`: `.card-list` chưa có `display: flex; flex-wrap: wrap;`, quy tắc `@media (min-width: 768)` bị thiếu đơn vị `px` nên trình duyệt bỏ qua, và trong `@media (min-width: 1024px)` đang dùng `flex-basis: 50%` thay vì `48%`.

