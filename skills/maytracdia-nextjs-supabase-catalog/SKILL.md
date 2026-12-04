---
name: maytracdia-nextjs-supabase-catalog
description: Dùng khi xây hoặc chuyển website maytracdia.store sang Next.js + Supabase: schema danh mục thiết bị trắc địa, trang sản phẩm SSR chuẩn SEO, RLS, admin.
---

# Catalog thiết bị trắc địa trên Next.js + Supabase

Bối cảnh: maytracdia.store (Máy trắc địa Lê Linh) bán máy mới, máy đã qua sử dụng, cho thuê, hiệu chuẩn, sửa chữa. Sản phẩm: máy toàn đạc điện tử, GNSS RTK, thủy bình, kinh vĩ, quét laser 3D, UAV, phụ kiện, phần mềm. Hãng: Sokkia, Topcon, Leica, Nikon, CHCNAV, Trimble, FOIF, Comnav, Hi-Target, Stonex, GeoMax, Spectra, DJI… Khách: kỹ sư khảo sát, nhà thầu. Ngôn ngữ giao diện: tiếng Việt.

Site hiện tại có vẻ chạy PHP (Laravel). Skill này dùng khi xây bản mới dựa trên template `michaeltroya/supa-next-starter` (Next.js App Router, React, TypeScript, `@supabase/ssr`, Tailwind, shadcn/ui, TanStack Query, Vitest + RTL + MSW, ESLint/Prettier/Husky, pnpm).

## 1. Khởi tạo

```bash
pnpm create next-app -e https://github.com/michaeltroya/supa-next-starter maytracdia
cp .env.example .env.local   # điền NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY
pnpm dev
```

- Chỉ hai biến `NEXT_PUBLIC_*` trên. Service role / secret key chỉ dùng trong Route Handler / Server Action, đặt tên không có tiền tố `NEXT_PUBLIC_`.
- Dùng alias `@/` (ví dụ `@/components/ui/button`).
- Trước khi commit: `pnpm type-check && pnpm lint && pnpm test`.

## 2. Supabase client

- Server Component / Route Handler: `createServerClient` từ `@supabase/ssr` với `cookies()` của `next/headers`.
- Client Component: `createBrowserClient`.
- `proxy.ts` (Next 16 thay `middleware.ts`) làm mới phiên và chặn `/admin/*` nếu chưa đăng nhập. Quyền thật nằm ở RLS, không ở proxy.
- Trang công khai đọc dữ liệu ở server (SSR/ISR) để Google thấy nội dung; TanStack Query dùng cho tương tác phía client (lọc, tìm kiếm, admin).

## 3. Schema gợi ý

```sql
create table public.brands (id uuid primary key default gen_random_uuid(), slug text unique not null, name text not null, logo_path text);
create table public.categories (id uuid primary key default gen_random_uuid(), slug text unique not null, name text not null, parent_id uuid references public.categories(id), sort_order int default 0);
create table public.products (
  id uuid primary key default gen_random_uuid(),
  slug text unique not null check (slug ~ '^[a-z0-9]+(-[a-z0-9]+)*$'),
  name text not null, model text,
  brand_id uuid references public.brands(id),
  category_id uuid references public.categories(id),
  condition text not null check (condition in ('new','used','refurbished')),
  rentable boolean not null default false,
  price_vnd bigint,            -- null = "Liên hệ"
  rent_price_day_vnd bigint,
  specs jsonb not null default '{}'::jsonb,  -- độ chính xác góc, tầm đo, kênh GNSS...
  warranty_months int,
  description text, meta_description text,
  published boolean not null default false,
  created_at timestamptz default now(), updated_at timestamptz default now()
);
create table public.product_images (id uuid primary key default gen_random_uuid(), product_id uuid references public.products(id) on delete cascade, storage_path text not null, alt text not null, sort_order int default 0);
```

Quy tắc dữ liệu:
- Mỗi hãng chỉ một bản ghi (gộp "CHCNAV" và "CHC Navigation").
- `condition` và `rentable` là hai trường độc lập; nhãn hiển thị (Mới / Đã qua sử dụng / Cho thuê) suy ra từ dữ liệu, không nhập tay.
- `alt` ảnh bắt buộc và phải mô tả riêng từng ảnh.
- Giá lưu số nguyên VND; hiển thị bằng `Intl.NumberFormat('vi-VN', {style:'currency', currency:'VND'})`; null → "Liên hệ".

## 4. RLS

- Bật RLS cho mọi bảng. Anon chỉ `select` khi `published = true` (ảnh: khi sản phẩm cha published).
- Ghi chỉ cho admin: bảng `public.admins(user_id)` + hàm `public.is_admin()` `security definer set search_path = ''`.
- Storage bucket `products`: public read, admin write; giới hạn MIME ảnh và PDF (catalogue, chứng nhận hiệu chuẩn).
- Migration idempotent, đặt trong `supabase/migrations/`, không sửa migration đã áp dụng.

## 5. Route & SEO

Giữ URL cũ để không mất thứ hạng: `/danh-muc/[slug]`, `/san-pham/[slug]`, `/thuong-hieu/[slug]`, `/tin-tuc/[slug]`, `/dao-tao`, các trang chính sách. Nếu đổi URL phải có redirect 301 trong `next.config`.

- `generateMetadata` cho mỗi trang: title, meta description ≤160 ký tự và trọn câu, canonical, Open Graph (locale `vi_VN`).
- JSON-LD `Product` (name, brand, sku/model, image, `offers` với `priceCurrency: VND`, `itemCondition` New/Used), `BreadcrumbList`, `LocalBusiness` (tên, địa chỉ, hotline, giờ làm việc thống nhất với giao diện).
- `app/sitemap.ts` và `app/robots.ts` sinh từ DB.
- `next/image` cho ảnh, kèm `alt` từ DB.
- Tránh render lặp menu danh mục/thương hiệu nhiều lần trong DOM; menu mobile dùng chung một component với header.

## 6. Kiểm thử

- Vitest + React Testing Library cho component (thẻ sản phẩm: giá null → "Liên hệ", nhãn condition đúng).
- MSW mock Supabase REST cho test client component.
- Test helper tạo JSON-LD: đủ trường bắt buộc, không xuất `price` khi giá null.
- CI (GitHub Actions có sẵn trong starter) phải xanh trước khi merge.
