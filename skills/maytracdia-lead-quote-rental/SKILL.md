---
name: maytracdia-lead-quote-rental
description: Dùng khi làm form báo giá, đặt thuê máy, đăng ký hiệu chuẩn/sửa chữa, nút Zalo/hotline và thông báo lead cho maytracdia.store (Next.js + Supabase).
---

# Lead, báo giá và đặt thuê cho maytracdia.store

Hiện trạng: site chỉ có nút "Mua ngay", Zalo và hotline; không có giỏ hàng, form hay đặt lịch, nên lead không được ghi lại. Mục tiêu: giữ Zalo/hotline (kênh khách quen dùng) và thêm form có cấu trúc để lưu, đo và xử lý lead.

Nguồn pattern: starter `supa-next-starter` (Route Handler, Server Action, `@supabase/ssr`) + cách chống spam đã dùng ở portfolio hoangquocviet (HMAC IP, rate limit bằng RPC chỉ cho service_role, honeypot, kiểm origin).

## 1. Loại yêu cầu

| `kind` | Trường riêng |
|---|---|
| `quote` | sản phẩm, số lượng, cần VAT? |
| `rental` | sản phẩm, ngày bắt đầu, ngày kết thúc, nơi dùng (tỉnh), cần kỹ thuật viên? |
| `calibration` | hãng/model máy khách, số serial, cần giấy chứng nhận? |
| `repair` | hãng/model, mô tả lỗi, ảnh (tùy chọn) |
| `training` | khóa, số người |

Trường chung: họ tên, số điện thoại (bắt buộc), Zalo cùng số?, email (tùy chọn), công ty, ghi chú, trang nguồn, UTM.

## 2. Schema

```sql
create table public.leads (
  id uuid primary key default gen_random_uuid(),
  kind text not null check (kind in ('quote','rental','calibration','repair','training')),
  product_id uuid references public.products(id),
  name text not null check (char_length(name) between 2 and 80),
  phone text not null check (phone ~ '^(\+84|0)[0-9]{9,10}$'),
  email text, company text, note text check (char_length(note) <= 4000),
  details jsonb not null default '{}'::jsonb,
  source_path text, utm jsonb,
  status text not null default 'new' check (status in ('new','contacted','quoted','won','lost','spam')),
  created_at timestamptz not null default now()
);
alter table public.leads enable row level security;
revoke all on public.leads from anon, authenticated;
-- admin đọc/cập nhật qua policy dùng public.is_admin(); insert chỉ từ server bằng service role.
```

Rental: thêm ràng buộc `details->>'end_date' >= details->>'start_date'` ở tầng validate; nếu quản lý tồn máy cho thuê thì tách bảng `rental_units` + `rental_bookings` với exclusion constraint trên `tstzrange` để chống trùng lịch.

## 3. Luồng gửi

1. Form client (shadcn/ui `Form` + zod) validate sớm, có trường honeypot ẩn.
2. Gửi tới Route Handler `app/api/leads/route.ts` (hoặc Server Action):
   - Kiểm `Origin` trùng host; honeypot có giá trị → trả 200 giả.
   - Validate lại bằng cùng schema zod (không tin client).
   - IP → HMAC-SHA256 với secret server; gọi RPC rate limit (ví dụ 3 lần/2 phút, chặn leo thang). Không lưu IP gốc.
   - Insert bằng client service role tạo trong server (không `NEXT_PUBLIC_`).
   - Thông báo cho nhân viên: email (Resend) và/hoặc bot Telegram/Zalo OA; lỗi thông báo không được làm mất lead đã lưu.
3. Trang cảm ơn hiển thị mã yêu cầu, giờ phản hồi thật (8:00–17:30, Thứ Hai–Thứ Bảy — không ghi "24/7" nếu không đúng) và nút Zalo để nhắn ngay.

## 4. Zalo / hotline

- Zalo: `https://zalo.me/<số>`; hotline: `tel:<số>`; lấy số từ một file cấu hình duy nhất.
- Trên trang sản phẩm, link Zalo kèm tin nhắn soạn sẵn không khả dụng trên mọi thiết bị — đặt tên/model sản phẩm trong form thay vì phụ thuộc vào Zalo.
- Đo chuyển đổi: bắn sự kiện GA4 (`generate_lead` với `kind`, `click_zalo`, `click_call`) chỉ sau khi người dùng đồng ý cookie phân tích.
- Nút "Mua ngay" nên mở form `quote` điền sẵn sản phẩm, trừ khi đã có luồng thanh toán thật.

## 5. Admin

Trang `/admin/leads`: lọc theo `kind`, `status`, ngày; đổi trạng thái; xuất CSV. Bảo vệ bằng proxy + RLS `is_admin()`.

## 6. Kiểm thử

- Unit test schema zod: số điện thoại VN hợp lệ/không hợp lệ, ngày thuê ngược.
- Test Route Handler với MSW mock Supabase/Resend: honeypot, origin sai (403), bị rate limit (429), email lỗi nhưng lead vẫn lưu.
- Không dùng số điện thoại/email thật của khách trong test.
