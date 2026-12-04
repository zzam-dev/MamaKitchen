# Architecture Overview

> System design, data flow, and technical architecture of MamaKitchen.

---

## 🏗 High-Level System Diagram

```mermaid
graph TB
    subgraph Client["Client (Browser)"]
        UI[React 19 App]
        CartCtx[CartContext]
        LangCtx[LanguageContext]
        MenuCtx[MenuContext]
        Router[React Router v7<br/>HashRouter]
    end

    subgraph Edge["Vercel Edge Network"]
        MW[Middleware<br/>middleware.ts]
        AuthAPI[/api/admin-auth<br/>POST login / DELETE logout]
        MenuAPI[/api/menu<br/>GET public / POST PATCH DELETE admin]
        ImageAPI[/api/image<br/>POST upload / DELETE]
        AdminMenuAPI[/api/admin/menu<br/>Compile JSON]
    end

    subgraph Backend["Supabase"]
        DB[(PostgreSQL<br/>dishes table)]
        Storage[Storage<br/>Product Images bucket]
        RLS[Row Level Security]
    end

    UI --> CartCtx
    UI --> LangCtx
    UI --> MenuCtx
    UI --> Router
    Router --> MW
    MW --> AuthAPI
    MW --> MenuAPI
    MW --> ImageAPI
    AuthAPI --> DB
    MenuAPI --> DB
    ImageAPI --> Storage
    AdminMenuAPI --> DB
    DB --> RLS
    Storage --> RLS
```

---

## 🔄 Data Flow

### 1. Storefront Load (Public)

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant Edge as Vercel Edge
    participant Supabase

    User->>Browser: Opens /
    Browser->>Edge: GET / (HTML + JS)
    Edge-->>Browser: index.html + bundled JS
    Browser->>MenuCtx: useEffect → loadMenu()
    MenuCtx->>Edge: GET /api/menu
    Edge->>Supabase: SELECT * FROM dishes
    Supabase-->>Edge: dishes[] (JSON)
    Edge-->>MenuCtx: { dishes, categories }
    MenuCtx-->>UI: Render menu grid
```

### 2. Add to Cart → WhatsApp Checkout

```mermaid
sequenceDiagram
    participant User
    participant CartCtx
    participant UI
    participant WhatsApp

    User->>UI: Clicks "Add to Cart"
    UI->>CartCtx: addItem(dish, qty)
    CartCtx->>CartCtx: Update localStorage (cart)
    CartCtx-->>UI: Cart drawer opens
    User->>UI: Clicks "Checkout via WhatsApp"
    UI->>CartCtx: generateWhatsAppMessage()
    CartCtx-->>UI: Formatted message string
    UI->>WhatsApp: window.open(whatsapp://send?text=...)
```

### 3. Admin Login & Session

```mermaid
sequenceDiagram
    participant Admin
    participant Browser
    participant Edge
    participant Supabase

    Admin->>Browser: Opens /dashboard
    Browser->>Edge: GET /dashboard
    Edge->>MW: Check admin_session cookie
    alt Valid HMAC + not expired
        MW-->>Browser: Allow (serve dashboard)
    else Invalid/Missing
        MW-->>Browser: 302 /login
    end
    Admin->>Browser: Enters credentials
    Browser->>Edge: POST /api/admin-auth {user, pass}
    Edge->>Supabase: Verify ADMIN_USER / ADMIN_PASS (env)
    Edge->>Edge: Create session { user, exp, iat }
    Edge->>Edge: HMAC-SHA256(payload, SESSION_SECRET) → signature
    Edge-->>Browser: Set-Cookie: admin_session=payload.signature; HttpOnly; Secure; SameSite=Lax; Max-Age=28800
    Browser->>Edge: GET /dashboard (with cookie)
    Edge->>MW: Verify HMAC + exp
    MW-->>Browser: Serve dashboard
```

### 4. Admin Menu CRUD

```mermaid
sequenceDiagram
    participant Admin
    participant Dashboard
    participant Edge
    participant Supabase

    Admin->>Dashboard: Create/Edit/Delete dish
    Dashboard->>Edge: POST/PATCH/DELETE /api/menu
    Edge->>MW: Verify admin_session cookie
    alt Authorized
        Edge->>Supabase: INSERT/UPDATE/DELETE dishes
        Supabase-->>Edge: Result
        Edge-->>Dashboard: Success
        Dashboard->>Dashboard: Refetch menu (invalidate cache)
    else Unauthorized
        Edge-->>Dashboard: 401
    end
```

---

## ⚛ React Context Architecture

### Context Hierarchy

```mermaid
graph TD
    App[App.tsx] --> LanguageProvider[LanguageProvider]
    LanguageProvider --> CartProvider[CartProvider]
    CartProvider --> MenuProvider[MenuProvider]
    MenuProvider --> Router[Router]
    Router --> Layout[Layout]
    Layout --> Pages[Pages]
```

### Context Responsibilities

| Context | File | Responsibility | Persistence |
|---------|------|----------------|-------------|
| **LanguageContext** | `src/context/LanguageContext.tsx` | Current locale (`ar`/`en`), RTL direction, translations | `localStorage.lang` |
| **CartContext** | `src/context/CartContext.tsx` | Cart items (dish + qty), add/remove/clear, WhatsApp message generation | `localStorage.cart` |
| **MenuContext** | `src/context/MenuContext.tsx` | Dishes array, categories, loading/error state, refetch trigger | In-memory (refetched on mount) |

### Provider Order (Important)

```tsx
// App.tsx — order matters
<LanguageProvider>
  <CartProvider>
    <MenuProvider>
      <Router />
    </MenuProvider>
  </CartProvider>
</LanguageProvider>
```

> `MenuProvider` consumes `LanguageContext` for localized names; `CartProvider` is independent. `LanguageProvider` sits at the top so the `dir` attribute is set on `<html>` before first render.

---

## 🛣 Routing

### Route Map

```
/
├── /                          → Home.page.tsx (Storefront)
├── /dashboard                 → Dashboard.page.tsx (Lazy) — Protected
├── /dashboard/compile-menu    → CompileMenu page (Lazy) — Protected
└── *                          → NotFound.page.tsx
```

### Layouts

| Route Pattern | Layout Component | Description |
|---------------|------------------|-------------|
| `/` | `StorefrontLayout` | Header (logo, lang toggle, cart), footer, main content |
| `/dashboard/*` | `AdminLayout` | Sidebar nav, top bar (logout), main content area |

### Middleware Protection

```typescript
// middleware.ts
export const config = {
  matcher: ['/dashboard/:path*'],
};
```

> The app uses **HashRouter** for static-hosting compatibility. Middleware runs on Vercel Edge before the SPA loads and verifies the `admin_session` HMAC cookie.

---

## 🗄 Supabase Schema

### `dishes` Table

```sql
CREATE TABLE dishes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name_ar TEXT NOT NULL,
  name_en TEXT NOT NULL,
  description_ar TEXT,
  description_en TEXT,
  price DECIMAL(10,2) NOT NULL,
  category TEXT NOT NULL,           -- e.g., 'mains', 'sides', 'drinks', 'desserts'
  image_url TEXT,                   -- Supabase Storage public URL
  is_available BOOLEAN DEFAULT true,
  is_on_sale BOOLEAN DEFAULT false,
  sale_price DECIMAL(10,2),
  display_order INTEGER DEFAULT 0,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

-- Indexes
CREATE INDEX idx_dishes_category ON dishes(category);
CREATE INDEX idx_dishes_available ON dishes(is_available) WHERE is_available = true;
CREATE INDEX idx_dishes_display_order ON dishes(display_order);
```

### Row Level Security (RLS)

```sql
-- Public read access (storefront sees only available)
CREATE POLICY "Public read dishes" ON dishes
  FOR SELECT USING (is_available = true);

-- Admin full access via service role
CREATE POLICY "Admin full access" ON dishes
  FOR ALL USING (auth.role() = 'service_role');
```

### Storage Bucket

| Bucket | Public | Policies |
|--------|:------:|----------|
| `Product Images` | ✅ | `INSERT`/`DELETE` for `service_role` only |

---

## 🔐 Security Model

### Authentication Flow

```
Admin Credentials (env) → POST /api/admin-auth
                        → Verify against ADMIN_USER/ADMIN_PASS
                        → Create session payload: { user, exp, iat }
                        → HMAC-SHA256(payload, SESSION_SECRET) → signature
                        → Cookie: admin_session=payload.signature
```

### Session Cookie

| Attribute | Value |
|-----------|-------|
| Name | `admin_session` |
| Value | `base64url(payload).base64url(signature)` |
| HttpOnly | ✅ |
| Secure | ✅ (HTTPS only) |
| SameSite | `Lax` |
| Max-Age | 8 hours (28800s) |
| Path | `/` |

### HMAC Verification (Edge)

```typescript
// api/admin-auth.ts — verifySession()
function verifySession(cookieValue: string): SessionPayload | null {
  const [payloadB64, sigB64] = cookieValue.split('.');
  const payload = JSON.parse(atob(payloadB64));
  const expectedSig = await hmacSha256(SESSION_SECRET, payloadB64);
  if (sigB64 !== expectedSig) return null;
  if (payload.exp < Date.now()) return null;
  return payload;
}
```

### Environment Variables (Server-Only)

| Variable | Used In | Exposure |
|----------|---------|----------|
| `ADMIN_USER` | `api/admin-auth.ts` | Server only |
| `ADMIN_PASS` | `api/admin-auth.ts` | Server only |
| `SESSION_SECRET` | `api/admin-auth.ts`, `middleware.ts` | Server only |
| `SUPABASE_SERVICE_ROLE_KEY` | All admin APIs | Server only |
| `VITE_SUPABASE_URL` | Client + Server | Public (anon) |
| `VITE_SUPABASE_ANON_KEY` | Client + Server | Public (anon) |

---

## 📦 Build & Deployment Artifacts

### Static JSON Fallback (`public/menu.json`)

Generated by `POST /api/admin/menu/compile`:

```json
{
  "generatedAt": "2025-01-15T10:30:00.000Z",
  "categories": [
    { "id": "mains", "name_ar": "أطباق رئيسية", "name_en": "Main Dishes", "displayOrder": 1 },
    { "id": "sides", "name_ar": "مقبلات", "name_en": "Sides", "displayOrder": 2 }
  ],
  "dishes": [
    {
      "id": "uuid",
      "name_ar": "فلافل",
      "name_en": "Falafel",
      "description_ar": "طازجة ومقرمشة",
      "description_en": "Fresh and crispy",
      "price": 15.00,
      "category": "sides",
      "image_url": "https://...supabase.co/.../falafel.jpg",
      "is_available": true,
      "is_on_sale": false,
      "display_order": 1
    }
  ]
}
```

### Vercel Output

| Artifact | Path | Purpose |
|----------|------|---------|
| SPA | `dist/` | `index.html` + assets |
| Edge Functions | `.vercel/output/functions/` | `/api/*` handlers |
| Middleware | `.vercel/output/functions/middleware` | Auth protection |
| Static Files | `public/` → `dist/` | `menu.json`, images |

---

## 🧩 Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| **HashRouter** | Works on static hosting (GitHub Pages, Netlify, Vercel static) without server config |
| **Edge Functions** | Low latency, global distribution, no cold starts for auth/menu |
| **Supabase Service Role** | Bypasses RLS for admin operations; never exposed to client |
| **HMAC Session Cookie** | Stateless, no DB lookup, works across edge regions |
| **Neumorphic CSS-in-JS** | Dynamic shadows for RTL/LTR, theme-aware, no CSS bundle |
| **localStorage for Cart/Lang** | Persists across sessions, no backend needed |
| **Menu JSON Compilation** | Static fallback for edge caching, works if Supabase is down |