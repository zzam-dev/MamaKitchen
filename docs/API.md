# API Reference

> Complete reference for all Vercel Edge Functions, authentication cookies, request/response payloads, and Supabase data access in MamaKitchen.

---

## 🌐 Overview & Runtime

All backend endpoints live in `api/` and run on the **Vercel Edge Runtime** (`export const config = { runtime: 'edge' }`).

| Endpoint | File | Auth Required | Purpose |
|----------|------|---------------|---------|
| `POST /api/admin-auth` | `api/admin-auth.ts` | Public | Verify credentials and issue `mama_admin_session` cookie |
| `DELETE /api/admin-auth` | `api/admin-auth.ts` | Public | Clear `mama_admin_session` cookie (logout) |
| `GET /api/menu` | `api/menu.ts` | Public | Fetch live dishes from Supabase `dishes` table |
| `POST /api/menu` | `api/menu.ts` | Admin cookie | Upsert one or more dishes |
| `PATCH /api/menu` | `api/menu.ts` | Admin cookie | Partially update an existing dish by `id` |
| `DELETE /api/menu` | `api/menu.ts` | Admin cookie | Delete a dish by `?id=` or reset table with `?reset=true` |
| `POST /api/image` | `api/image.ts` | Admin cookie | Upload dish image to Supabase Storage (`Product Images`) |
| `DELETE /api/image` | `api/image.ts` | Admin cookie | Remove dish image from Supabase Storage by `?path=` |

Endpoint constants exported for frontend usage in [`api/endpoints.ts`](../api/endpoints.ts):
- `API_ENDPOINTS.PUBLIC_MENU` &rarr; `'/api/menu'`
- `API_ENDPOINTS.ADMIN_MENU` &rarr; `'/api/admin/menu'`

---

## 🔐 Authentication & Session Model

Admin endpoints and `/admin` / `/dashboard` routes share a **stateless HMAC-SHA256 cookie** verification scheme.

```mermaid
sequenceDiagram
    participant Client as Browser / Dashboard
    participant Auth as POST /api/admin-auth
    participant MW as Edge Middleware / API Auth
    participant Env as Server Env Vars

    Client->>Auth: POST { username, password }
    Auth->>Env: Read ADMIN_USER, ADMIN_PASS, SESSION_SECRET
    alt Valid credentials
        Auth->>Auth: HMAC-SHA256("mama_kitchen_admin_session_v1", secret)
        Auth-->>Client: 200 OK + Set-Cookie: mama_admin_session=<hex>; HttpOnly; SameSite=Strict; Secure; Max-Age=28800
    else Invalid credentials
        Auth->>Auth: 400ms brute-force delay
        Auth-->>Client: 401 { error: "Incorrect username or password" }
    end

    Client->>MW: Request /admin or PATCH /api/menu (Cookie attached)
    MW->>MW: Constant-time safeEqual(cookieToken, expectedHMAC)
    alt Match
        MW-->>Client: Request allowed
    else Missing or forged
        MW-->>Client: 302 /admin-login (pages) or 401 Unauthorized (API)
    end
```

### Cookie Specification

| Attribute | Value | Security Purpose |
|-----------|-------|------------------|
| **Name** | `mama_admin_session` | Session identifier |
| **Value** | 64-char hex HMAC-SHA256 digest of `mama_kitchen_admin_session_v1` | Prevents forgery without server-side session storage |
| **HttpOnly** | `true` | Blocks `document.cookie` reads (XSS defense) |
| **SameSite** | `Strict` | Blocks cross-origin cookie transmission (CSRF defense) |
| **Secure** | `true` | Restricts transmission to HTTPS |
| **Path** | `/` | Valid across app routes and `/api/*` |
| **Max-Age** | `28800` | 8-hour session lifetime |

**Secret Resolution Order (`api/admin-auth.ts`, `api/menu.ts`, `api/image.ts`, `middleware.ts`):**
1. `process.env.SESSION_SECRET` (recommended production value)
2. Fallback: `` `session_${process.env.ADMIN_PASS}` `` if `SESSION_SECRET` is omitted
3. Local/unconfigured fallback: `'mama_kitchen_default_session_secret_2026'`

> [!NOTE]
> Constant-time comparison (`safeEqual`) is used when verifying cookies to prevent timing side-channel attacks.

---

## 🔑 Auth Endpoints (`/api/admin-auth`)

### `POST /api/admin-auth`
Validates administrator username and password against `ADMIN_USER` (defaults to `'admin'`) and `ADMIN_PASS`.

**Request Body:**
```json
{
  "username": "admin",
  "password": "your-password"
}
```

**Responses:**
- `200 OK` — Sets `mama_admin_session` cookie:
  ```json
  { "success": true }
  ```
- `400 Bad Request` — Malformed JSON:
  ```json
  { "error": "Invalid JSON body" }
  ```
- `401 Unauthorized` — Wrong username/password (after 400ms delay):
  ```json
  { "error": "Incorrect username or password" }
  ```
- `500 Internal Server Error` — `ADMIN_PASS` not configured in environment:
  ```json
  { "error": "ADMIN_PASS is not set in Vercel environment variables." }
  ```

---

### `DELETE /api/admin-auth`
Clears the `mama_admin_session` cookie by setting `Max-Age=0`.

**Response (`200 OK`):**
```json
{ "success": true }
```

---

## 🍽 Menu Endpoints (`/api/menu`)

`api/menu.ts` translates between frontend `ClientDish` objects and PostgreSQL `DbDishRow` columns (`dishes` table):

| Client (`DishItem`) | Database (`public.dishes`) | Notes |
|---------------------|----------------------------|-------|
| `perPiece.price` | `perPiecePrice` | Flattened numeric column |
| `perPiece.discountedPrice` | `perPieceDiscountedPrice` | Flattened numeric column |
| `storagePath` | `storage_path` | Snake-case column for Storage cleanup |
| `sizes` | `sizes` | Stored as `jsonb` array |

### `GET /api/menu`
Public endpoint. Queries `dishes` ordered by `id ASC`. Returns an empty array if the table has no rows (no automatic seeding on read).

**Response (`200 OK`):**
```json
{
  "dishes": [
    {
      "id": 1,
      "title": "Agashi Sandwich",
      "title_ar": "سندوتش الأقاشي",
      "description": "Crispy Agashi chicken fillet...",
      "description_ar": "سندوتش أقاشي الدجاج المقرمش...",
      "image": "agashi",
      "category": "main",
      "sale": true,
      "available": true,
      "sizes": [{ "label": "S", "price": 75, "discountedPrice": 55 }]
    }
  ]
}
```

---

### `POST /api/menu`
Admin-only (`401` if unauthorized). Upserts a single dish or batch of dishes (`onConflict: 'id'`).

**Request Body:**
```json
{
  "dish": {
    "id": 48291042,
    "title": "Sudanese Foul",
    "description": "Slow-simmered fava beans...",
    "image": "maincourse",
    "category": "main",
    "sale": false,
    "available": true,
    "sizes": [{ "label": "S", "price": 60 }]
  }
}
```
*(Also accepts `{ "dishes": [...] }` for batch upserts.)*

**Responses:**
- `200 OK`: `{ "success": true }`
- `400 Bad Request`: `{ "error": "Missing dish payload" }`
- `401 Unauthorized`: `{ "error": "Unauthorized" }`

---

### `PATCH /api/menu`
Admin-only. Fetches the existing row by `id`, merges `updated` fields in memory, and upserts the row back to Supabase.

**Request Body:**
```json
{
  "id": 1,
  "updated": {
    "available": false
  }
}
```

**Responses:**
- `200 OK`: `{ "success": true }`
- `400 Bad Request`: `{ "error": "Missing id or updated fields" }`
- `404 Not Found`: `{ "error": "Dish not found" }`

---

### `DELETE /api/menu`
Admin-only. Supports single-dish removal or full reset to `src/data/dishes.json`.

**Query Parameters:**
- `?id=<number>` — Deletes the dish with matching `id`.
- `?reset=true` — Deletes all rows (`id != -1`) and upserts all seed items from `src/data/dishes.json`.

**Responses:**
- `200 OK`: `{ "success": true }`
- `400 Bad Request`: `{ "error": "Invalid dish id" }`

---

## 🖼 Image Storage Endpoints (`/api/image`)

Admin-only endpoints backed by the Supabase Storage bucket **`Product Images`** (`STORAGE_BUCKET = 'Product Images'`). Reusable server helpers also exist in [`api/_lib/supabase.ts`](../api/_lib/supabase.ts).

### `POST /api/image`
Uploads a dish photo using `multipart/form-data` with upsert enabled.

**FormData Fields:**
- `file` (`File`) — Image binary
- `productId` (`string`) — Dish ID used as object filename (`${productId}.${ext}`)

**Response (`200 OK`):**
```json
{
  "publicUrl": "https://<project>.supabase.co/storage/v1/object/public/Product%20Images/48291042.jpg",
  "storagePath": "48291042.jpg"
}
```

### `DELETE /api/image?path=<storagePath>`
Removes an image object from the `Product Images` bucket.

**Response (`200 OK`):**
```json
{ "success": true }
```
- `400 Bad Request` if `path` query parameter is missing.

---

## 🏠 Local Development Server Middleware

During local development (`bun run dev`), [`vite.config.ts`](../vite.config.ts) mounts a lightweight dev middleware at `/api/admin-auth` that reads `ADMIN_USER` and `ADMIN_PASS` from `.env.local`. Full Edge testing across `/api/menu` and `/api/image` can be run against a deployed Vercel Preview or `vercel dev`.
