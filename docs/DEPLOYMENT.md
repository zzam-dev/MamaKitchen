# Deployment Guide

> Production deployment checklist for Vercel, Edge Middleware, environment variables, Supabase schema/RLS, Storage buckets, and CI/CD.

---

## 🚀 Deployment Architecture

```mermaid
flowchart LR
    Dev["Developer Push (GitHub)"] --> CI["GitHub Actions\n(.github/workflows/npm_test.yml)"]
    Dev --> VercelBuild["Vercel Build\n(tsc && vite build)"]
    VercelBuild --> Static["Static SPA Bundle (dist/)"]
    VercelBuild --> EdgeFn["Vercel Edge Functions\n(/api/admin-auth, /api/menu, /api/image)"]
    VercelBuild --> EdgeMW["Edge Middleware\n(middleware.ts)"]
    EdgeMW --> Static
    EdgeFn --> SupaDB[("Supabase PostgreSQL\npublic.dishes + RLS")]
    EdgeFn --> SupaStore["Supabase Storage\nProduct Images bucket"]
```

---

## ▲ Vercel Configuration

### 1. SPA Rewrite Rules ([`vercel.json`](../vercel.json))
Client-side routes such as `/admin`, `/admin-login`, and `/menu` must fall back to `/index.html` without hijacking API routes or module assets:

```json
{
  "rewrites": [
    {
      "source": "/((?!api/|assets/|src/|@.*|node_modules/|.*\\..*).*)",
      "destination": "/index.html"
    }
  ]
}
```

### 2. Edge Middleware ([`middleware.ts`](../middleware.ts))
Runs at the Vercel Edge **before** `/index.html` is served for protected routes:
- **Matcher:** `['/admin', '/admin/:path*', '/dashboard', '/dashboard/:path*']`
- **Action:** Reads the `mama_admin_session` cookie and compares it against the HMAC-SHA256 signature of `mama_kitchen_admin_session_v1`.
- **Fallback:** Missing or tampered cookies immediately trigger a `302` redirect to `/admin-login`.

---

## 🔐 Required Environment Variables

Configure these in **Vercel Dashboard &rarr; Project Settings &rarr; Environment Variables** across **Production**, **Preview**, and **Development**.

| Variable | Exposure | Required | Purpose |
|----------|----------|----------|---------|
| `ADMIN_USER` | Server-only | Optional (defaults to `admin`) | Admin login username |
| `ADMIN_PASS` | Server-only | **Yes** | Admin login password |
| `SESSION_SECRET` | Server-only | Recommended | 64-char hex secret for signing session cookies |
| `SUPABASE_URL` | Server-only | **Yes** | Supabase project URL (`https://<ref>.supabase.co`) |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only | **Yes** | Service role key for Postgres + Storage operations in Edge Functions |

> [!CAUTION]
> **NEVER prefix any of these variables with `VITE_`.** Variables starting with `VITE_` are inlined into the client JavaScript bundle during `vite build` and become readable by anyone in browser DevTools.

### Generate `SESSION_SECRET`
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

---

## 🗄 Supabase Setup

### 1. Database Schema & Row Level Security (RLS)
Run this in **Supabase Dashboard &rarr; SQL Editor &rarr; New query**:

```sql
create table if not exists public.dishes (
  id bigint primary key,
  title text not null,
  title_ar text not null default '',
  description text not null default '',
  description_ar text not null default '',
  image text not null default 'maincourse',
  "uploadedDataUrl" text,
  storage_path text,
  category text not null default 'main',
  sale boolean not null default false,
  available boolean not null default true,
  sizes jsonb not null default '[]'::jsonb,
  "perPiecePrice" numeric,
  "perPieceDiscountedPrice" numeric,
  created_at timestamptz not null default now()
);

-- Always enable RLS on tables in the exposed public schema
alter table public.dishes enable row level security;

-- Public read-only access using the explicit TO clause
create policy "Public read access"
  on public.dishes
  for select
  to anon, authenticated
  using (true);
```

> [!NOTE]
> No `INSERT`, `UPDATE`, or `DELETE` RLS policies are granted to `anon` or `authenticated`. All mutations go exclusively through `/api/menu` using `SUPABASE_SERVICE_ROLE_KEY` after verifying the `mama_admin_session` cookie.

### 2. Initial Data Seeding
- **`GET /api/menu`** intentionally leaves an empty table empty.
- Calling **`DELETE /api/menu?reset=true`** (as an authenticated admin) or using the Dashboard reset button clears the table and seeds all dishes from [`src/data/dishes.json`](../src/data/dishes.json).

### 3. Storage Bucket (`Product Images`)
1. Go to **Supabase Dashboard &rarr; Storage &rarr; New bucket**.
2. Name the bucket exactly **`Product Images`** (must match `STORAGE_BUCKET` in `api/image.ts`).
3. Enable **Public bucket** so customer browsers can load uploaded dish images via `getPublicUrl()`.
4. Uploads and deletions are executed server-side via `POST /api/image` and `DELETE /api/image` using `SUPABASE_SERVICE_ROLE_KEY`.

---

## 🔄 CI/CD Pipeline

### GitHub Actions ([`.github/workflows/npm_test.yml`](../.github/workflows/npm_test.yml))
Triggered on every pull request (`pull_request` across all branches):
1. Installs dependencies (`yarn`).
2. Runs production build (`npm run build` &rarr; `tsc && vite build`).
3. Runs test suite (`npm test` &rarr; `vitest run`).

### Production Release Flow
1. Verify locally:
   ```bash
   bun run test && bun run build
   ```
2. Push to `master` (or merge PR):
   ```bash
   git push origin master
   ```
3. Vercel automatically deploys the updated static bundle, Edge Middleware, and Edge Functions.
4. Smoke-test in production:
   - `/` loads menu dishes from `/api/menu`
   - `/admin` redirects unauthenticated visitors to `/admin-login`
   - Logging in unlocks `/admin` and allows creating/editing dishes and uploading photos
