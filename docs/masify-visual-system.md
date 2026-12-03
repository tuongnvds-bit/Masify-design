# Masify brand visual system

**Phiên bản 2.0 · 03/12/2026.** Phạm vi: toàn bộ website Masify EU và visual sale page cho nhiều nhóm sản phẩm. Nguồn đối chiếu: [danh mục Masify](https://masify.eu/collections/all), [một trang sản phẩm Masify](https://masify.eu/products/banda-rotuliana-masify?variant=67886607106281), [Activeflow](https://myactiveflow.com/products/flow-starter-kit). Các mã dưới đây là màu thấy trong CSS trang Masify, cần đối chiếu brand master trước khi xuất bản thiết kế mới.

## 1. Hạt nhân nhận diện

**Masify = chăm sóc bản thân dễ tiếp cận, thực tế, tự tin trong sinh hoạt hằng ngày.** Dù SKU thuộc chăm sóc cơ thể, tóc, da, giấc ngủ hay thiết bị gia đình, trang vẫn có cảm giác cùng một thương hiệu: sáng, rõ, có năng lượng, trình bày chức năng cụ thể và cho khách thấy sản phẩm thật. Tránh buộc mọi SKU vào chủ đề thể thao hoặc một màu sản phẩm cố định.

| Lớp cố định của thương hiệu | Lớp linh hoạt theo SKU |
|---|---|
| Logo Masify; navy và xanh Masify; nền trắng với mảng cong/gradient xanh băng; Outfit cho heading và DM Sans cho body; card bo mềm; icon nét gọn; CTA navy | Màu sắc vật lý của sản phẩm; người mẫu, bối cảnh, vấn đề khách gặp; loại bằng chứng; cách dùng; câu hỏi thường gặp; thứ tự section; visual cơ chế khi phù hợp |

Không dùng màu, logo, số liệu hay ảnh của Activeflow hoặc American BioLabs làm tài sản Masify. Hai website đó chỉ cung cấp pattern về bố cục và cách kể chuyện.

## 2. Màu và background

| Token | Mã | Vai trò |
|---|---|---|
| `navy` | `#1F3B6B` | Heading, CTA, icon, cột Masify trong bảng so sánh |
| `navy-deep` | `#142849` | Chữ chính, nền tối có kiểm soát |
| `blue` | `#2E5597` | Line, chú giải, trạng thái chọn |
| `blue-light` | `#8DB4F5` | Highlight và mảng cong |
| `ice` | `#EEF4FE` / `#F5F8FD` | Card và section nền phụ |
| `border` | `#DCE4F0` | Viền và divider |
| `white` | `#FFFFFF` | Nền chính |

**Background signature:** nền trắng rộng, mảng cong xanh nhạt đi vào từ một cạnh hoặc nằm sau packshot, chuyển sắc rất nhẹ và bóng mềm. Sản phẩm cần tách rõ khỏi nền. Nếu sản phẩm trắng/sáng, thêm viền hoặc bóng xám xanh thật nhẹ; nếu sản phẩm đen, giữ khoảng trắng để nhìn rõ cấu tạo. Nền navy chỉ dành cho khối nhấn như bảo đảm, CTA hoặc cột so sánh; tối đa một khối lớn trong mỗi màn hình. Có thể luân phiên section trắng và ice, không đổi màu nền theo từng SKU tùy hứng.

Màu vàng của sao rating, đỏ/cam của khuyến mại, xanh WhatsApp hoặc màu thực của sản phẩm là màu chức năng, không phải accent thương hiệu. Không dùng màu khuyến mại để viết claim thường trực.

## 3. Chữ, lưới và component

- **Heading:** Outfit, đậm, navy. Hero đề xuất 32–40 px desktop / 26–32 px mobile. Heading section 28–36 / 24–30 px. Mỗi heading truyền một ý.
- **Body/UI:** DM Sans 15–17 px, line-height 1.45–1.6; nhãn phụ tối thiểu 13 px. Nội dung dài nên chia card/accordion thay vì thu nhỏ chữ.
- **Ngôn ngữ:** sale page của `masify.eu` dùng tiếng Tây Ban Nha tự nhiên; tài liệu nội bộ có thể bằng tiếng Việt. Không trộn ngôn ngữ trong cùng visual.
- **Lưới:** hero hai cột ở desktop (ảnh và thông tin mua); mobile một cột với visual chính trước. Khoảng cách đề xuất giữa section 48–80 px desktop / 32–56 px mobile; giữa card 16–24 px.
- **Card:** trắng hoặc ice, viền border, radius 12–20 px, bóng rất nhẹ. Một card = một lợi ích, câu hỏi hoặc bằng chứng.
- **Pill:** ngắn, nền ice/xanh nhạt, chữ navy; dùng cho nhãn section, “Más vendido” và thuộc tính có thật. Tối đa hai pill cùng cấp.
- **Icon:** nét gọn, đồng nhất stroke, màu navy/xanh; không trộn ảnh 3D, emoji và line icon trong một cụm.
- **CTA:** navy + chữ trắng, bo tròn, động từ cụ thể. Một CTA chính mỗi vùng quyết định; sticky CTA mobile chỉ khi không che nội dung và có tên/giá đúng biến thể.
- **Accordion và bảng:** đường chia mảnh, tiêu đề ngắn. Cột Masify có thể dùng nền navy để dẫn mắt, nhưng tiêu chí so sánh phải đo hoặc kiểm chứng được.

Các kích thước là đề xuất triển khai, không phải token đo từ mã gốc.

## 4. Hệ hình ảnh cho nhiều nhóm sản phẩm

**Bộ ảnh tối thiểu mỗi SKU:** (1) packshot rõ toàn sản phẩm, (2) ảnh đang dùng đúng cách, (3) cận cảnh 2–3 chi tiết quyết định, (4) ảnh kích thước/phụ kiện trong hộp, (5) ảnh tình huống đời sống, (6) ảnh chỉ dẫn/lưu ý nếu cần. Ưu tiên ảnh thật hoặc 3D chính xác cấu tạo. Không dựng thêm bộ phận, đầu cắm, màu hoặc kết quả sản phẩm không có thật.

- **Thiết bị:** chụp nút bấm, nguồn điện, đầu tiếp xúc, mức điều chỉnh và trạng thái khi dùng. Visual cơ chế chỉ mô tả điều đã xác nhận trong tài liệu.
- **Mỹ phẩm/chăm sóc tóc:** chụp kết cấu, bao bì, lượng dùng, thứ tự dùng. Thành phần và nồng độ phải khớp nhãn/tài liệu; before/after chỉ dùng khi có ảnh thật, điều kiện chụp nhất quán và quyền sử dụng.
- **Phụ kiện hỗ trợ cơ thể:** ảnh toàn sản phẩm, vị trí đeo, cách chỉnh, chất liệu, kích thước. Không biến sơ đồ minh họa thành kết quả điều trị.
- **Giấc ngủ/đời sống:** bối cảnh thật, kín đáo, nhẹ nhàng; tránh dựng cảnh bệnh viện hoặc đau đớn quá mức.
- **UGC:** video dọc 9:16, ánh sáng thật, hành động dùng sản phẩm xuất hiện sớm. Dải UGC ngang là pattern học từ Activeflow; nội dung, nhân vật và quyền sử dụng phải thuộc Masify.

Ảnh gallery sản phẩm nên có crop 1:1 hoặc 4:5; UGC 9:16. Luôn kiểm tra crop mobile, giữ bộ phận sản phẩm và vùng thao tác trong khung.

## 5. Quy tắc visual theo section

1. **Hero:** packshot hoặc in-use rõ, headline nói kết quả sử dụng có thể chứng minh, tối đa bốn bullet, rating/đánh giá nếu có dữ liệu, lựa chọn mua và CTA.
2. **Vấn đề/ngữ cảnh:** câu hỏi gần với đời sống khách, card tình huống; không phóng đại nỗi sợ.
3. **Cách hoạt động:** 2–4 bước hoặc sơ đồ đơn giản: tính năng → cơ chế được xác nhận → lợi ích thực tế. Không đưa thuật ngữ kỹ thuật không giải thích.
4. **Chi tiết sản phẩm:** macro, cấu tạo, chất liệu/thành phần, kích thước, biến thể, những gì trong hộp.
5. **Bằng chứng:** UGC, review, hướng dẫn thật, tài liệu kiểm chứng; chọn loại bằng chứng phù hợp SKU. Các con số lấy động từ nguồn, không vẽ cố định vào ảnh evergreen.
6. **So sánh:** chỉ so sánh các tiêu chí kiểm chứng được, nêu đối tượng so sánh rõ. Không dùng tick của Masify để ám chỉ ưu thế chưa được kiểm nghiệm.
7. **Tin cậy và FAQ:** giao hàng, thanh toán, đổi trả, bảo hành theo thị trường và SKU; câu hỏi cụ thể về dùng, an toàn, tương thích, bảo quản.
8. **CTA cuối:** tóm lại sản phẩm, gói và điều kiện mua; tránh lặp cả hero.

Nguồn pattern cấu trúc: [Activeflow reference](activeflow-reference.md). Khung nội dung chi tiết: [Sale page content framework](sale-page-content-framework.md).

## 6. Quy trình từ brief đến xuất bản

1. Lập [SKU input sheet](sale-page-content-framework.md#2-phieu-dau-vao-bat-buoc-cho-moi-sku): ảnh thật, thông số, cách dùng, khách hàng, claim, bằng chứng, chính sách.
2. Chọn một thông điệp chính và 3–4 điểm khác biệt có căn cứ. Viết outline trước khi thiết kế ảnh.
3. Ghép đúng visual với đúng câu hỏi khách hàng; mỗi khối một ý. Giữ màu và background Masify xuyên suốt.
4. Kiểm tra claim, ảnh người dùng, giá/ưu đãi, review, chính sách và biến thể với nguồn hiện hành.
5. Kiểm tra desktop/mobile, tương phản, crop, độ đọc và thứ tự CTA. Bàn giao file theo SKU, section, ngôn ngữ, kích thước, phiên bản.

## 7. Tránh dùng

- Đóng khung cả thương hiệu trong một sản phẩm, một hoạt động hoặc một đối tượng khách.
- Copy headline, claim khoa học, số liệu, review, logo hay hình ảnh của website tham chiếu.
- Gradient neon, nhiều màu accent, bóng sâu, card quá dày, chữ dồn trên ảnh.
- Hình cơ chế y khoa hay biểu đồ kết quả không có nguồn chứng minh.
- Giá, countdown, lượng review hoặc ưu đãi nằm trong ảnh evergreen.
