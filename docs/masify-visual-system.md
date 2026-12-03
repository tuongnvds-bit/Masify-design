# Masify visual system cho website

**Phiên bản:** 1.0 · **Nguồn quan sát:** [trang Banda Rotuliana Masify](https://masify.eu/products/banda-rotuliana-masify?variant=67886607106281) và [Flow Starter Kit Activeflow](https://myactiveflow.com/products/flow-starter-kit), ngày 03/12/2026.

## 1. Định hướng

**Masify = chuyển động có hỗ trợ, dễ hiểu, đáng tin.** Giữ nhận diện thể thao gần gũi đang có: navy Masify, xanh sáng, sản phẩm đen, nền trắng với mảng xanh cong và bóng nhẹ. Mượn từ Activeflow cách dẫn mắt rõ ràng, cấu trúc giải thích từng câu hỏi, bằng chứng khách hàng và các thành phần giao diện gọn. Visual phải giúp khách hiểu sản phẩm đặt ở đâu, hoạt động thế nào và phù hợp hoạt động nào.

| Giữ của Masify | Bổ sung từ Activeflow |
|---|---|
| Logo, navy và xanh Masify; nền trắng, gradient xanh băng và mảng cong; packshot đen lớn; chữ Outfit/DM Sans; giọng năng động | Nhãn pill gọn; card lợi ích và niềm tin có khoảng thở; chuỗi UGC chân thực; bảng so sánh dễ quét; section giải quyết từng câu hỏi; FAQ tối giản |

**Nguyên tắc quyết định:** Masify là nguồn chuẩn về màu, nền, logo, hình sản phẩm và claim. Activeflow chỉ là nguồn tham chiếu về cấu trúc và cách hiển thị.

## 2. Màu và background

Các mã sau được lấy từ CSS/HTML trang Masify; kiểm tra lại với brand master trước khi đưa vào file thiết kế chính thức.

| Token | Giá trị | Vai trò |
|---|---|---|
| `masify-navy` | `#1F3B6B` | Heading, CTA chính, icon tròn, đường nhấn |
| `masify-navy-deep` | `#142849` | Chữ trên nền sáng, khối thông tin nền tối |
| `masify-blue` | `#2E5597` | Xanh phụ, đường line và chi tiết minh họa |
| `masify-blue-light` | `#8DB4F5` | Mảng cong, highlight mềm |
| `masify-ice` | `#EEF4FE` / `#F5F8FD` | Nền card và section phụ |
| `masify-border` | `#DCE4F0` | Viền card và divider |
| `white` | `#FFFFFF` | Nền chủ đạo |
| `black-product` | gần `#171C1A` | Chỉ dùng cho hình sản phẩm/chữ tối cần thiết |

**Rule background:** ưu tiên nền trắng, thêm một mảng cong xanh băng từ mép ảnh hoặc phía sau sản phẩm như trang hiện tại. Gradient rất nhẹ, tâm sáng và rìa xanh. Giữ đủ nền trắng để mép sản phẩm đen rõ. Section nội dung có thể luân phiên trắng và `masify-ice`; tối đa một vùng navy đậm trong mỗi màn hình. Không thay mảng cong Masify bằng nền xám studio của Activeflow trên toàn trang.

**Màu ngoại lệ:** màu cam đỏ trong khuyến mại hiện tại chỉ dùng cho thông tin ưu đãi có thật; không biến thành màu accent của hệ thống. Sao vàng dành cho rating.

## 3. Typography

- **Heading:** Outfit, sans-serif; đậm, hình khối rõ, màu navy. Hero gợi ý 32–40 px desktop, 26–30 px mobile. Headline tối đa 2–3 dòng.
- **Body và UI:** DM Sans, sans-serif; 15–17 px, line-height 1.45–1.6. Chữ phụ nhỏ nhất 13 px trên mobile.
- **Nhãn pill:** DM Sans 11–13 px, semibold; một thông điệp ngắn như “Ajuste regulable”.
- Dùng tiếng Tây Ban Nha trong visual site `masify.eu`. Câu ngắn, cụ thể, diễn đạt lợi ích thao tác; không dùng toàn bộ chữ in hoa cho phần giải thích dài.
- Giữ hierarchy: nhãn → headline → một câu giải thích → 3–4 điểm lợi ích/CTA. Nội dung trên ảnh chỉ gồm một ý chính và một chú thích ngắn.

## 4. Lưới, nhịp và component

- **Hero desktop:** hai cột gần 50/50. Ảnh packshot lớn bên trái, nội dung mua hàng bên phải. Trên mobile xếp ảnh trước, sau đó rating, headline, lợi ích và CTA.
- **Khoảng cách đề xuất:** 16–24 px giữa card, 48–80 px giữa section desktop, 32–56 px mobile. Đây là thông số triển khai đề xuất, không phải số đo CSS gốc.
- **Card lợi ích:** nền `masify-ice`, viền `masify-border`, radius 12–16 px; icon tick navy nhỏ. Một card = một đặc tính và một lợi ích rõ.
- **Badge:** pill xanh nhạt/navy cho “Más vendido”, “Ajuste regulable”, “30 días de garantía”. Dùng tối đa 2 badge cạnh nhau.
- **CTA:** navy Masify, chữ trắng, radius lớn; một CTA chính trong mỗi vùng quyết định. Sticky CTA mobile có ảnh sản phẩm nhỏ, tên ngắn, giá và nút.
- **Accordion:** dòng trắng, divider xanh xám mảnh, dấu cộng/chevron navy. Câu hỏi phải là câu khách thực sự hỏi.
- **Trust cards:** 3–4 card đồng dạng cho giao hàng, bảo đảm, hỗ trợ và hình ảnh thật. Icon line navy, không thay bằng quá nhiều icon khác phong cách.

## 5. Rule ảnh và đồ họa

### Packshot

Giữ sản phẩm đen là nhân vật chính. Nền trắng + mảng cong xanh nhạt Masify, ánh sáng mềm, bóng tiếp xúc nhẹ. Ảnh đầu tiên cho thấy toàn bộ vòng đai và khóa; các ảnh sau cận cảnh đệm silicone, hai khóa và chất liệu dây. Không phủ text lên vùng cấu tạo quan trọng. Logo trên sản phẩm phải thật, không dựng sai.

### Cách đeo và cơ chế

Dùng ảnh người thật ở 3 góc: toàn thân trong hoạt động, trung cảnh vùng chân, cận cảnh vị trí đeo **ngay dưới xương bánh chè**. Đồ họa cơ chế có line xanh Masify và chú thích ngắn, dễ đọc. Nếu dùng sơ đồ giải phẫu, ghi rõ “Esquema ilustrativo”; tránh hình gợi ý kết quả lâm sàng khi chưa có bằng chứng.

### Lifestyle và UGC

Mượn Activeflow nhịp gallery video dọc 9:16, người thật, ánh sáng đời thường, cử động thật. Với Masify: đi bộ, lên cầu thang, pádel/pickleball. Luân phiên tuổi và vóc dáng; không chỉ có người mẫu thể thao. Mỗi video có một hành động rõ trong 1–2 giây đầu: đeo, chỉnh khóa, bước đi. Không dùng filter da/ánh sáng quá giả.

### Review

Card nền trắng hoặc xanh băng rất nhạt, sao nhỏ, tên và trạng thái xác minh nếu có dữ liệu thật. Chỉ dùng review và số liệu có thể truy xuất từ Masify. Trang đang hiển thị 4,8 và 556 opiniones; con số này phải lấy động từ trang bán hàng khi triển khai, không đóng cứng vào visual.

## 6. Chuỗi section đề xuất cho trang sản phẩm

1. **Hero / quyết định mua:** packshot lớn; rating; headline lợi ích; bốn đặc tính hiện có; lựa chọn 1 hoặc 2 băng; giá/CTA.
2. **Tôi có cần không?** nền `masify-ice`, 3–5 card tình huống: đi bộ, cầu thang, môn vận động. Nêu tình huống, tránh chẩn đoán.
3. **Đeo và điều chỉnh thế nào?** chuỗi 3 bước với ảnh cận: đặt dưới xương bánh chè → vòng dây → chỉnh khóa. Thêm video ngắn nếu có.
4. **Vì sao thiết kế này khác?** ảnh macro đệm silicone, dây và khóa; một đặc tính mỗi card. Bảng so sánh có cột Masify nền navy, tick xanh Masify, nhưng chỉ đưa tiêu chí và đối chứng đã kiểm chứng.
5. **Người dùng thực tế:** dải UGC dọc, review card, rating từ dữ liệu thật.
6. **Yên tâm mua:** 30 ngày, giao hàng, thanh toán và hỗ trợ theo chính sách hiện hành; FAQ sạch.
7. **CTA cuối:** packshot nhỏ và quyết định gói, không lặp toàn bộ hero.

## 7. Áp dụng element Activeflow: ranh giới rõ

| Pattern Activeflow | Cách dùng trên Masify |
|---|---|
| Hero hai cột, ảnh lớn | Giữ, nhưng dùng mảng cong xanh băng Masify và ảnh băng đầu gối |
| Pill + icon bullet | Chuyển sang navy/xanh Masify và nội dung cấu tạo đã xác nhận |
| Card vấn đề/lợi ích | Nền trắng hoặc `masify-ice`, tình huống vận động cụ thể |
| UGC video ngang | Video người dùng Masify đeo/chỉnh/di chuyển, quyền sử dụng rõ |
| Bảng so sánh cột nổi | Chỉ dùng với dữ liệu có căn cứ, cột Masify navy |
| Review + trust block | Dùng review/chính sách Masify, không mượn số liệu của Activeflow |

## 8. Quy tắc claim và kiểm duyệt

Không dùng “chữa đau”, “phục hồi gân”, “hiệu quả lâm sàng” hoặc hình before/after nếu không có tài liệu chứng minh. Dùng mô tả cấu tạo và thao tác đang có trên trang: đệm silicone contoured, áp lực cục bộ dưới xương bánh chè, dây điều chỉnh, xương bánh chè không bị che. Tránh đưa thông tin khuyến mại, giá, thời gian giao hoặc số review cố định vào ảnh evergreen; các thông tin đó nên là text UI có thể cập nhật.

## 9. Checklist bàn giao visual

- [ ] Logo, navy, xanh sáng, nền trắng và mảng cong đúng Masify.
- [ ] Packshot đúng cấu tạo, không che khóa/đệm silicone.
- [ ] Mỗi visual có một thông điệp chính, đọc rõ ở mobile.
- [ ] Body và heading dùng DM Sans/Outfit; tương phản đủ trên nền xanh nhạt.
- [ ] UGC/review có nguồn và quyền sử dụng; số liệu lấy từ Masify.
- [ ] Claim sản phẩm, chính sách và ưu đãi khớp trang hiện hành.
- [ ] Ảnh desktop và mobile đã crop riêng, không cắt vùng đầu gối/đai.
- [ ] File xuất có tên SKU, vị trí sử dụng, kích thước và phiên bản.
