# KẾ HOẠCH — Deploy 3 web lên **Cloudflare Pages** (kết nối GitHub)

- Ngày tạo: 2026-12-11 (bản sửa: **Cloudflare Pages + Git**; đã setup xong phần repo — xem §14)
- Phạm vi: 3 app Next.js độc lập, mỗi app là **một git repo riêng trên GitHub**:
  - **Khách hàng** — repo `helloworld-cmyk/nmcnpm` — thư mục local `/Users/phong/hust-bai-tap-or-code/nmcnpm`
  - **Admin** — repo `helloworld-cmyk/nmcnpm-admin` — thư mục local `/Users/phong/hust-bai-tap-or-code/nmcnpm-admin`
  - **Tài xế** — repo `Another001/locdz` — thư mục local `/Users/phong/hust-bai-tap-or-code/nmcnpm-taixe/locdz` *(repo `locdz` là gốc app, KHÔNG có thư mục con)*
- Quyết định: **chỉ dùng Cloudflare Pages**, deploy qua **Connect to Git**. Code đẩy lên GitHub → Cloudflare tự build + phát hành. **Không dùng Workers, không dùng `wrangler deploy`, không cần máy cá nhân chạy lệnh deploy.**
- Trạng thái: ✅ **phần repo đã setup xong** (đã dọn wrangler, sửa script, thêm `.nvmrc` + `.env.production`; cả 3 app build static thành công — chi tiết §14). ⏳ **Còn lại do bạn làm trên dashboard Cloudflare**: push code lên GitHub → Connect to Git → (tuỳ chọn) custom domain, và cấu hình CORS backend.

---

## 1. Cách hoạt động (luồng triển khai)

```
Bạn: git push  ──►  GitHub repo  ──►  Cloudflare Pages (clone)
                                         │
                                         ├─ npm ci            (đọc package-lock.json)
                                         ├─ npm run build      (next build → tạo out/)
                                         └─ phát hành thư mục  out/  tại URL *.pages.dev
```

- **Một repo = một Pages project.** Ba repo → ba project: `vivuviet-khach`, `vivuviet-admin`, `vivuviet-taixe`.
- **Push tự động deploy**: đẩy nhánh production → deploy production; đẩy nhánh khác → preview URL riêng.
- Mỗi lần đổi code chỉ cần **commit + push lên GitHub**; Cloudflare tự build lại.
- Biến `NEXT_PUBLIC_*` **đã đóng gói trong repo** qua `.env.production` (xem §3) → Pages build tự đọc, không cần khai env trên dashboard.

---

## 2. Hiện trạng codebase (đã kiểm tra)

| Hạng mục | Kết quả | Ảnh hưởng Pages |
| --- | --- | --- |
| Framework | Next.js **16.4.x** (App Router), React 19, Turbopack | Node ≥ 20.9 khi build → đã khoá Node 22 qua `.nvmrc` |
| `next.config.ts` (cả 3) | `output: "export"` + `images: { unoptimized: true }`; đã bỏ `cacheComponents`/`partialPrefetching` | ✅ Static export |
| Data fetching | 100% client-side (`axios` + `@tanstack/react-query` + `zustand`) | Không cần SSR/runtime |
| Route Handlers / Server Actions / Middleware / route động | **Không có** | Static export hợp lệ |
| Build output | `out/` — cả 3 app build OK, có `index.html` + `404.html` + từng route `.html` | Pages phát hành `out/` |
| GitHub remote | Khách `helloworld-cmyk/nmcnpm`, Admin `helloworld-cmyk/nmcnpm-admin`, Tài xế `Another001/locdz` | Dùng để Connect to Git |
| Nhánh hiện tại | Khách `TestTest`, Admin `TestTest`, Tài xế `DcuLocCodeNguNhuCCHo` | Chọn làm **Production branch** hoặc merge vào `main` |

---

## 3. Biến môi trường API

Giá trị backend đã biết: **`https://vivuviet-backend-abq6.onrender.com/`** (Render). Đã **commit sẵn vào `.env.production`** ở mỗi repo → Pages build đọc tự động (Next hiển thị `Environments: .env.production` khi build).

| App | Var | File đã tạo |
| --- | --- | --- |
| Khách | `NEXT_PUBLIC_API_BASE_URL` | `.env.production` |
| Admin | `NEXT_PUBLIC_API_BASE_URL` | `.env.production` |
| Tài xế | `NEXT_PUBLIC_API_URL` | `.env.production` |

**Việc cần làm:**
1. ⏳ Backend public (đang ở Render) **+ CORS** cho origin của 3 Pages domain (kèm `Authorization`, `Content-Type`, preflight `OPTIONS`):
   ```
   APP_CORS_ALLOWED_ORIGINS=https://vivuviet-khach.pages.dev,https://vivuviet-admin.pages.dev,https://vivuviet-taixe.pages.dev
   ```
   (thêm cả 3 custom domain nếu gắn — §11)
2. Đổi backend URL = sửa `.env.production` rồi push (vì `NEXT_PUBLIC_*` inline lúc build).
3. Lưu ý Render free tier **ngủ khi rảnh** → request đầu có thể chậm/503.

> Nếu muốn ghi đè từ dashboard: khai env cùng tên trong Pages → Settings → Environment variables (Production + Preview). Biến trên dashboard **thắng** `.env.production`.

---

## 4. Bảng định danh 3 app

| App | Repo GitHub | Branch production | Pages project name | Env var | Domain gợi ý |
| --- | --- | --- | --- | --- | --- |
| Khách | `helloworld-cmyk/nmcnpm` | `TestTest` (hoặc `main`) | `vivuviet-khach` | `NEXT_PUBLIC_API_BASE_URL` | `khach.vivuviet.vn` |
| Admin | `helloworld-cmyk/nmcnpm-admin` | `TestTest` (hoặc `main`) | `vivuviet-admin` | `NEXT_PUBLIC_API_BASE_URL` | `admin.vivuviet.vn` |
| Tài xế | `Another001/locdz` | `DcuLocCodeNguNhuCCHo` (hoặc `main`) | `vivuviet-taixe` | `NEXT_PUBLIC_API_URL` | `taixe.vivuviet.vn` |

> Project name quyết định URL mặc định: `https://<project>.pages.dev`.

---

## 5. Điều kiện tiên quyết

- [ ] Tài khoản Cloudflare (Pages miễn phí, không cần thẻ).
- [ ] GitHub đã được **ủy quyền cho Cloudflare Pages** khi "Connect to Git" (cần chọn **cả repo `helloworld-cmyk` và `Another001`**).
- [ ] Code trên nhánh deploy đã **commit + push** (2 repo Khách/Admin & Tài xế còn nhiều thay đổi chưa commit).
- [ ] URL backend + CORS (§3).
- [x] ✅ Node khi build: khoá Node **22** bằng `.nvmrc` (Pages tự dùng, không cần set `NODE_VERSION`).
- [x] ✅ Env `NEXT_PUBLIC_*`: có sẵn trong `.env.production`.
- [x] ✅ `out/` build được ở local (đã verify cả 3).

---

## 6. Tạo Pages project qua GitHub (làm 3 lần, mỗi app một lần)

Vào **Cloudflare Dashboard → Workers & Pages → Create → tab Pages → Connect to Git** (UI 2026 có thể nằm trong "Create application").

1. **Connect to Git** → Authorize GitHub → chọn repo tương ứng.
2. **Begin setup**, điền:
   - **Project name**: `vivuviet-khach` / `vivuviet-admin` / `vivuviet-taixe`
   - **Production branch**: nhánh ở §4 (`TestTest` / `TestTest` / `DcuLocCodeNguNhuCCHo`, hoặc `main` nếu merge trước)
   - **Framework preset**: `Next.js (Static HTML Export)`
   - **Build command**: `npm run build`
   - **Build output directory**: `out`
   - **Root directory (advanced)**: **để trống cho cả 3** (app nằm ngay gốc repo)
3. **Environment variables**: **có thể bỏ trống** (đã có `.env.production` + `.nvmrc` trong repo). Chỉ khai nếu muốn ghi đè (vd backend URL khác).
4. **Save and Deploy** → Cloudflare chạy `npm ci` → `npm run build` → phát hành `out/`.
5. Lặp cho đủ 3 project.

---

## 7. Bảng Build settings (tóm tắt để nhập)

| Trường | Giá trị | Ghi chú |
| --- | --- | --- |
| Framework preset | `Next.js (Static HTML Export)` | tự set command + output |
| Build command | `npm run build` | = `next build`, tạo `out/` |
| Build output directory | `out` | khớp `output: "export"` |
| Root directory | *(trống)* | app ở gốc repo với cả 3 |
| Node version | *(không cần nhập)* | đã khoá qua `.nvmrc` = 22 |
| Install command | *(mặc định `npm ci`)* | có `package-lock.json` |

- **Không** cần `@cloudflare/next-on-pages` (đó là cho SSR/edge; app này export tĩnh thuần).
- **Không** cần `wrangler.jsonc` (đã xóa).

---

## 8. Deploy & kiểm thử

- [ ] Mở `https://<project>.pages.dev` → render đúng, không lỗi 500.
- [ ] DevTools → Network: gọi API tới `https://vivuviet-backend-abq6.onrender.com`, **không lỗi CORS**.
- [ ] Đăng nhập → token lưu `localStorage`; refresh 401 hoạt động (cả 3 app).
- [ ] Điều hướng `<Link>`, font, logo/ảnh hiển thị đúng.
- [ ] Tài xế: chỉ tài khoản DRIVER vào được.
- [ ] Trang 404 hiển thị đúng (Next sinh `404.html`, Pages tự phục vụ).
- [ ] Xem thử trước production: push nhánh khác → Cloudflare tạo **Preview deployment** riêng.

---

## 9. Vòng lặp cập nhật (cách bạn "chỉ cần up src code")

- Sửa code → `git add` → `git commit` → `git push` lên **nhánh production** → Cloudflare **tự build + deploy**.
- Đổi backend URL: sửa `.env.production` → commit → push (hoặc sửa env trên dashboard rồi Retry deployment).
- Xem log build/rollback tại **Deployments** của từng project.

---

## 10. Dọn dẹp tàn dư hướng Workers — ✅ ĐÃ XONG

- [x] Xóa `wrangler.jsonc` ở gốc cả 3 app.
- [x] `package.json`: bỏ script `deploy` (wrangler); đổi `preview` → `npx serve out` (xem thử `out/` local).
- [ ] (Tuỳ chọn) `.gitignore` còn `.wrangler/` + `.open-next/` → giữ cũng vô hại.

---

## 11. Gắn custom domain + HTTPS (tuỳ chọn)

- Trong từng Pages project: **Custom domains → Set up a domain** → nhập `khach.vivuviet.vn` / `admin.vivuviet.vn` / `taixe.vivuviet.vn`.
- Domain đã ở Cloudflare cùng tài khoản → DNS tự thêm (CNAME), SSL tự cấp. Nhà cung cấp khác → trỏ CNAME về `<project>.pages.dev`.
- Sau khi gắn domain, **thêm origin mới vào CORS backend** (§3) rồi restart backend.

---

## 12. Rủi ro & lưu ý

| Rủi ro | Giảm thiểu |
| --- | --- |
| Backend chưa CORS cho `*.pages.dev` (+ custom domain) | Cấu hình CORS + preflight `OPTIONS`; restart backend |
| Quên commit/push nhánh production | Push trước; 3 repo còn nhiều file chưa commit |
| Render free tier ngủ → request đầu chậm | Chấp nhận, hoặc nâng gói/Giữ ấm |
| Đổi backend URL mà quên build lại | Sửa `.env.production` rồi push, hoặc Retry deployment |
| GitHub App chưa được cấp quyền chọn repo | "Configure GitHub App" khi Connect to Git để cấp quyền `helloworld-cmyk` + `Another001` |
| Ba nhánh khác nhau (không phải `main`) | Set Production branch đúng nhánh, hoặc merge về `main` cho gọn |

Chi phí: Pages **miễn phí** — băng thông không giới hạn, 500 build/tháng.

---

## 13. Checklist tổng (thứ tự thực thi)

1. [ ] Commit + push code hiện tại lên GitHub (mỗi repo, nhánh deploy ở §4). *(repo đã sẵn sàng, chỉ còn commit/push)*
2. [ ] Backend CORS cho `*.pages.dev` (+ custom domain).
3. [ ] Cloudflare → Connect to Git → tạo project `vivuviet-khach` (repo `nmcnpm`): preset Static HTML Export, build `npm run build`, output `out`, root trống. *(env/Node đã có sẵn trong repo)*
4. [ ] Lặp cho `vivuviet-admin` (repo `nmcnpm-admin`).
5. [ ] Lặp cho `vivuviet-taixe` (repo `locdz`).
6. [ ] Verify theo §8.
7. [ ] (Tuỳ chọn) Gắn custom domain + cập nhật CORS backend.

---

## 14. TRẠNG THÁI THỰC THI

### ✅ Đã hoàn thành (setup repo — 2026-12-11)

Áp dụng cho **cả 3 app** (`nmcnpm`, `nmcnpm-admin`, `nmcnpm-taixe/locdz`):

| Việc | Chi tiết |
| --- | --- |
| Static export | `next.config.ts` đã có `output: "export"` + `images: { unoptimized: true }`; bỏ `cacheComponents`/`partialPrefetching` |
| Xóa tàn dư Workers | Xóa `wrangler.jsonc` |
| Sửa `package.json` | Bỏ script `deploy` (wrangler); `preview` → `npx serve out` |
| Khoá Node | Thêm `.nvmrc` = `22` |
| Env production | Thêm `.env.production` (`NEXT_PUBLIC_API_BASE_URL` cho Khách/Admin, `NEXT_PUBLIC_API_URL` cho Tài xế) = `https://vivuviet-backend-abq6.onrender.com/` |
| Cho phép commit env | `.gitignore` thêm `!.env.production` (đã verify không bị ignore) |
| Verify build | `npm run build` thành công cả 3: **Khách 9 route**, **Admin 10 route**, **Tài xế 9 route** — tất cả `○ Static`; `out/` có `index.html` + `404.html` + từng route `.html` |

**Kết quả:** mỗi repo giờ đã **tự đủ** để Cloudflare Pages build mà **không cần khai env/Node trên dashboard** — chỉ cần Connect to Git.

### ⏳ Còn lại (bạn tự làm)

1. **Push code** lên GitHub (nhánh deploy) — repo đã sẵn sàng, hiện còn thay đổi chưa commit.
2. **Connect to Git** trên Cloudflare → tạo 3 Pages project (§6/§7).
3. **CORS backend** cho 3 domain Pages (+ custom domain nếu gắn) — §3.
4. (Tuỳ chọn) gắn custom domain — §11.

### Hướng dẫn nhanh (copy-paste)

**Bước 1 — Push code (mỗi repo):**
```bash
# Khách
cd /Users/phong/hust-bai-tap-or-code/nmcnpm
git add -A && git commit -m "chore: setup Cloudflare Pages (static export, .env.production, node 22)" && git push origin TestTest

# Admin
cd /Users/phong/hust-bai-tap-or-code/nmcnpm-admin
git add -A && git commit -m "chore: setup Cloudflare Pages (static export, .env.production, node 22)" && git push origin TestTest

# Tài xế
cd /Users/phong/hust-bai-tap-or-code/nmcnpm-taixe/locdz
git add -A && git commit -m "chore: setup Cloudflare Pages (static export, .env.production, node 22)" && git push origin DcuLocCodeNguNhuCCHo
```

**Bước 2 — Trên Cloudflare (làm 3 lần):** Workers & Pages → Create → Pages → Connect to Git → chọn repo → preset `Next.js (Static HTML Export)`, build `npm run build`, output `out`, root trống → Save and Deploy.

**Bước 3 — Cập nhật CORS backend:**
```
APP_CORS_ALLOWED_ORIGINS=https://vivuviet-khach.pages.dev,https://vivuviet-admin.pages.dev,https://vivuviet-taixe.pages.dev
```
→ restart backend.

**Xem thử local `out/` (tuỳ chọn):**
```bash
npm run build && npm run preview   # = npx serve out
```
