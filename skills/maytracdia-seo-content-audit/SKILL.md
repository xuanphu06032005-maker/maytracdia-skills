---
name: maytracdia-seo-content-audit
description: Dùng khi rà soát hoặc sửa SEO, nội dung và độ nhất quán của maytracdia.store: meta, alt ảnh, tên hãng, NAP, nhãn sản phẩm, structured data.
---

# Audit SEO & nội dung maytracdia.store

Áp dụng cho site hiện tại (PHP) lẫn bản Next.js. Trả lời bằng tiếng Việt.

## 1. Cách làm

1. Lấy trang bằng WebFetch (trang chủ, 2–3 danh mục, 3–5 sản phẩm gồm mới/cũ/cho thuê, một trang thương hiệu, Tin tức, Đào tạo, một trang chính sách). Nếu WebFetch bị chặn hoặc cần DOM thật, dùng trình duyệt.
2. Chấm từng mục trong checklist, ghi URL cụ thể làm bằng chứng.
3. Xuất báo cáo: vấn đề → trang → mức độ (Cao/Trung/Thấp) → cách sửa. Báo cáo dài → làm doc; vài điểm → trả lời trong chat.
4. Không tự bịa số liệu kinh doanh (số năm, số khách, địa chỉ, giờ làm việc); hỏi chủ site giá trị đúng khi có mâu thuẫn.

## 2. Checklist

**Meta & kỹ thuật**
- Title duy nhất mỗi trang, có từ khóa + thương hiệu, ≤60 ký tự.
- Meta description trọn câu, không kết thúc bằng "...", 120–160 ký tự, không trùng giữa các trang.
- Canonical đúng; trang tìm kiếm/sắp xếp (`?sort=`) có `noindex` hoặc canonical về danh mục.
- Một H1 mỗi trang, H1 trang chủ nói rõ lĩnh vực (không chỉ slogan).
- Link sản phẩm trỏ đúng trang sản phẩm (ví dụ Nikon AC-2S không trỏ về `/san-pham/may-thuy-binh` chung chung).
- GTM/GA nhúng bằng script, không lộ ra dạng link văn bản; chỉ chạy sau khi đồng ý cookie.
- Link mạng xã hội sạch tham số tracking.
- Sitemap, robots.txt tồn tại và khớp URL thật.

**Nội dung & nhất quán**
- Tên doanh nghiệp dùng một dạng thống nhất (chọn giữa "Máy trắc địa Lê Linh" và "Trắc Địa Lê Linh").
- NAP (tên, địa chỉ, điện thoại) giống nhau ở header, footer, trang liên hệ, Google Business Profile, JSON-LD.
- Cam kết dịch vụ không mâu thuẫn ("24/7" vs giờ làm việc 8:00–17:30 T2–T7).
- Mỗi hãng một trang (gộp CHCNAV / CHC Navigation, redirect 301 trang trùng).
- Nhãn sản phẩm đúng thực tế: Mới / Đã qua sử dụng / Cho thuê không dùng lẫn; "Mới" không gắn bừa cho phụ kiện.
- Giá hoặc "Liên hệ" rõ ràng; giá thuê ghi đơn vị (ngày/tuần/tháng).
- Trang sản phẩm có thông số kỹ thuật dạng bảng (độ chính xác, tầm đo, pin, kênh GNSS…), bảo hành, tình trạng hiệu chuẩn.
- Giảm khối/CTA lặp và menu danh mục lặp nhiều lần trên trang.
- Tin tức / Đào tạo có bài thật (hướng dẫn dùng máy, so sánh model, quy trình hiệu chuẩn) — nếu trống thì ẩn link.

**Ảnh**
- Alt riêng cho từng ảnh, mô tả nội dung thật (ví dụ "Khảo sát địa hình bằng máy RTK CHCNAV i73 tại …"), không dùng chung "Ảnh công trình thực tế".
- Ảnh sản phẩm có kích thước hợp lý, định dạng WebP/AVIF, lazy-load dưới màn hình đầu.

**Structured data**
- `LocalBusiness` / `Store` trên trang chủ và liên hệ (openingHours khớp thực tế).
- `Product` + `Offer` (VND, `itemCondition`), bỏ `price` khi là "Liên hệ".
- `BreadcrumbList` trên danh mục/sản phẩm.
- Kiểm tra bằng Rich Results Test trước khi báo "đạt".

## 3. Đầu ra

Bảng vấn đề xếp theo mức độ, kèm 3 việc nên làm trước. Nếu người dùng có repo của site, đề xuất thay đổi cụ thể theo file; nếu không, viết hướng dẫn sửa trong trang quản trị.
