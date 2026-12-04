# MamaKitchen TODOs

> Prioritized task backlog synchronized with the current codebase state. (Mirror of [`docs/TODOs.md`](docs/TODOs.md).)

---

## ✅ Recently Completed
- [x] **Supabase Migration (`api/menu.ts`, `MenuContext.tsx`):** Replaced `localStorage` source of truth with PostgreSQL `public.dishes` synced across all devices.
- [x] **Supabase Storage Integration (`api/image.ts`):** Added dish photo upload/delete endpoints backed by the `Product Images` bucket.
- [x] **Secure Admin Auth (`api/admin-auth.ts`, `middleware.ts`, `AdminLogin.page.tsx`):** Implemented server-side credentials check, HMAC-SHA256 `HttpOnly` session cookies, and Edge Middleware protection for `/admin` and `/dashboard`.
- [x] **Codebase Modularization:** Split `DishCard`, `CartDrawer`, `Dashboard`, `locales/`, and centralized symmetrical neumorphic tokens (`src/styles/neumorphic.ts`).
- [x] **Vercel SPA Routing (`vercel.json`):** Configured SPA rewrites excluding `/api/`, module paths, and static assets.

---

## 🗄 Data & Sync (Remaining)
- [ ] **Fix image deletion endpoint path mismatch:** `MenuContext.deleteImage` calls `/api/admin/image?path=...` while the Edge Function route is `/api/image` (`api/image.ts`). Align the path and remove unused legacy `api/_lib/supabase.ts` / `api/endpoints.ts` references if superseded.
- [ ] **Clean up orphaned image files on dish deletion/duplication:** Delete associated Supabase Storage objects when a dish is deleted from `/admin`.
- [ ] **Surface API sync errors in UI:** Show Mantine notifications/inline errors when `/api/menu` or `/api/image` mutations fail instead of only logging to `console.error`.

---

## 🛠 Admin Dashboard & Ordering
- [ ] Modify the dashboard:
  - [ ] Add item quantities / limited-stock count tracking.
  - [ ] Verify order integrity & pricing server-side or via pre-checkout validation before opening WhatsApp.
  - [ ] Explore non-WhatsApp ordering alternatives (direct order logging in Supabase / email / webhook notifications).
  - [ ] Add descriptive user-facing error messages across dashboard forms and upload flows.

---

## 🎨 UI & Code Quality
- [ ] Clean up the UI:
  - [ ] Add lazy loading (Mantine / React `Suspense` + `React.lazy`) for `/admin`, `DashboardPage`, and heavy modals/drawers to reduce the main bundle size (~645 kB).
  - [ ] Audit image rendering fallbacks and loading skeletons while `/api/menu` is fetching (`loading` state).
- [ ] Review the codebase & documentation alignment:
  - [ ] Sync any doc references (`HashRouter` vs `createBrowserRouter` in `docs/README.md` / `docs/ARCHITECTURE.md`) and run `bun run validate`.

---

## 📣 Marketing
- [ ] Build an automatic WhatsApp ad / daily special post generator from active `sale` dishes.
