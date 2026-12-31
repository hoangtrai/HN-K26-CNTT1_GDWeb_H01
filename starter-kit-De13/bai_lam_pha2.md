# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 13
- **Họ tên:** Hoàng Văn Trái
- **Lớp:** CNTT1
- **Link repository:** https://github.com/hoangtrai/HN-K26-CNTT1_GDWeb_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://share.gemini.google/uZEfs5mQEeOy

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file xuyenviet/css/style.css.

- [ x] Ảnh co giãn
- [ x] Khối thẻ 1 / 2 / 2 thẻ mỗi hàng
- [ x] Header xếp dọc dưới 768px, một hàng từ 768px
- [ ] Chân trang xếp dọc dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 Ảnh cố định chiều cao thay vì giữ tỉ lệ |height: 300px; (trong khối img) |Ảnh bị méo, cắt xén hoặc kéo giãn sai tỉ lệ gốc khi đổi kích thước khung chứa, không đúng yêu cầu max-width: 100%; height: auto;. | Đổi thành max-width: 100%; và height: auto; (bỏ height: 300px;).|
| 2  Đảo ngược hướng xếp của .header-inner giữa mobile và >= 768px| Gốc: flex-direction: row; align-items: stretch;

@media (min-width: 768px): flex-direction: column; align-items: center;|Dưới 768px header vẫn nằm ngang thay vì xếp dọc kéo hết chiều ngang; từ 768px trở lên header lại xếp dọc thay vì về 1 hàng như Mục 4.6. |Gốc đặt flex-direction: column; align-items: stretch; (hoặc ghi đè lại align-items đúng Mục 4.6); trong @media (min-width: 768px) đổi thành flex-direction: row; và khôi phục align-items theo Mục 4.6. |
| 3 Sai flex-basis của thẻ (.card) ở breakpoint >= 768px|.card { flex-basis: 50%; } (trong @media (min-width: 768px)) |Vi phạm yêu cầu 2 thẻ từ 768px (flex-basis: 48%); nếu có gap hoặc border/padding dễ làm 2 thẻ không vừa 1 hàng hoặc gây tràn ngang.| Đổi flex-basis: 50%; thành flex-basis: 48%; (và đặt quy tắc mobile-first 1 thẻ/hàng cho .card ở ngoài media query nếu cần).|

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | | | |
| 768px | | | |
| 1280px | | | |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
