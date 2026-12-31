# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 07
- **Họ tên:** Nguyễn Hoàng Minh Phúc
- **Lớp:** CNTT2
- **Link repository:** [Pha2](https://github.com/oatlarper-code/HN-K26-CNTT2_GDWeb_H01/edit/main/bai_lam_pha2.md)
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** [Link trò chuyện](https://share.gemini.google/JVRka4TRWjI5)

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file tochanh/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 |height: 300px; (trong khối img)|Ở mọi bề rộng (320px–1400px): ảnh bị ép chiều cao cố định 300px, mất tỉ lệ gốc (méo/kéo dãn hoặc cắt khung), vi phạm yêu cầu ảnh co giãn giữ tỉ lệ.|Đổi thành max-width: 100%; và height: auto; (không ép width: 100% cố định nếu không cần).|
| 2 |Thứ tự @media (min-width: 1024px) đặt trước @media (min-width: 768px)|Từ 1024px trở lên (đặc biệt 1024px–1400px): quy tắc .card { flex-basis: 48%; } ở 768px đứng sau nên ghi đè 1024px, khối thẻ vẫn chỉ 2 thẻ/hàng thay vì 3 thẻ/hàng (vi phạm mobile-first truy vấn nhỏ đặt trước).|Đưa @media (min-width: 768px) lên trước, sau đó mới tới @media (min-width: 1024px).|
| 3 |flex-basis: 33.33%; (trong @media (min-width: 1024px) cho .card)|Từ 1024px trở lên: không khớp yêu cầu flex-basis: 31% cho 3 thẻ/hàng; khi kết hợp gap / viền dễ làm 3 thẻ không đủ chỗ và rớt dòng hoặc gây tràn ngang.|Đổi thành flex-basis: 31%; (và đảm bảo dưới 768px có quy tắc gốc flex-basis: 100% / flex: 1 1 100%).|

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px |1|~351px (tính từ .container 90% của 390px = 351px, box-sizing: border-box)|Không (không thấy thanh cuộn ngang trên ảnh)|
| 768px |2|~324px (ước tính: .container 90% của 768px = 691.2px, gap: 16px, 48% ≈ 324px)|Không|
| 1280px |3|~372px (ước tính: .container bị giới hạn max-width: 1200px, 31% của 1200px = 372px)|Không|

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
