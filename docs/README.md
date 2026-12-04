# MamaKitchen

> **A Sudanese home-cooked culinary ordering system** — Built with React 19, TypeScript, Vite, Supabase, and a custom neumorphic design system.

---

## 🌟 Overview

MamaKitchen is a bilingual (Arabic/English) food ordering platform showcasing authentic Sudanese home-cooked meals. It features a customer-facing storefront with cart and WhatsApp checkout, plus a secure admin dashboard for full menu management.

### Key Features

| Area | Capabilities |
|------|--------------|
| **Storefront** | Grid/List menu view, category filters, search, bilingual (AR/EN + RTL), cart persistence, WhatsApp order submission |
| **Admin Dashboard** | Full CRUD for dishes, image upload to Supabase Storage, stock/sale toggles, JSON compilation for static deployment |
| **Design System** | Custom neumorphic UI with warm Sudanese palette (Deep Maroon `#8C1C13`, Caramel Gold `#A67C52`, Warm Cream `#F9EDD8`), omnidirectional shadows for RTL |
| **Backend** | Supabase (PostgreSQL + Storage), Vercel Edge Functions for auth/menu APIs, HMAC-signed session cookies |
| **Performance** | Lazy-loaded admin routes, optimized images, edge caching, static JSON fallback |

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|------------|
| **Framework** | React 19 + TypeScript (strict) |
| **Build** | Vite 7 + Bun |
| **UI Library** | Mantine v7 (Headless + Core + Notifications + Form + Modals) |
| **Styling** | Custom neumorphic design system (CSS-in-JS via `style` prop) |
| **State** | React Context (Cart, Language, Menu) |
| **Routing** | React Router v7 (HashRouter) |
| **Backend** | Supabase (Postgres + Storage + RLS) |
| **API** | Vercel Edge Functions (`/api/*`) |
| **Testing** | Vitest + React Testing Library + jsdom |
| **Storybook** | Component development & visual testing |
| **Lint/Format** | ESLint (TypeScript + React hooks) + Prettier |
| **CI/CD** | GitHub Actions → Vercel |


---

## 📁 Project Structure

```
MamaKitchen/
├── api/                      # Vercel Edge Functions
│   ├── admin-auth.ts         # POST/DELETE login/logout (HMAC cookie)
│   ├── endpoints.ts          # Shared types & constants
│   ├── image.ts              # POST upload / DELETE image (Supabase Storage)
│   ├── menu.ts               # GET public menu, POST/PATCH/DELETE admin CRUD
│   └── admin/
│       └── menu.ts           # Admin menu JSON compilation
├── public/
│   └── menu.json             # Compiled static menu (fallback)
├── src/
│   ├── components/           # Reusable UI components
│   │   ├── Cart/             # Cart drawer, item, summary
│   │   ├── Layout/           # Header, Footer, Layout wrapper
│   │   ├── Menu/             # Grid/List views, filters, search, dish card
│   │   └── ui/               # Neumorphic primitives (Button, Card, Input, Modal...)
│   ├── context/              # React Context providers
│   │   ├── CartContext.tsx
│   │   ├── LanguageContext.tsx
│   │   └── MenuContext.tsx
│   ├── hooks/                # Custom hooks (useMenu, useCart, useLanguage...)
│   ├── pages/
│   │   ├── Home.page.tsx     # Storefront entry
│   │   ├── Dashboard/        # Admin dashboard (lazy-loaded)
│   │   │   ├── Dashboard.page.tsx
│   │   │   ├── components/   # Dashboard-specific components
│   │   │   └── hooks/        # Dashboard-specific hooks
│   │   └── NotFound.page.tsx
│   ├── styles/
│   │   └── neumorphic.ts     # Design system tokens & generators
│   ├── theme.ts              # Mantine theme extension
│   ├── utils/                # Helpers (orderValidation, etc.)
│   ├── App.tsx               # Root component, providers, routing
│   ├── Router.tsx            # Route definitions (HashRouter)
│   └── main.tsx              # Entry point
├── middleware.ts             # Edge middleware (admin auth protection)
├── vercel.json               # Vercel deployment config
├── .env.example              # Environment template
├── package.json
├── tsconfig.json
├── vite.config.ts
├── README.md                 # ← Pointer to docs/README.md
└── docs/                     # Full documentation
    ├── ARCHITECTURE.md
    ├── DEVELOPMENT.md
    ├── API.md
    ├── DESIGN_SYSTEM.md
    ├── DEPLOYMENT.md
    └── TODOs.md
```

---

## 📖 Documentation

| Document | Description |
|----------|-------------|
| **[Architecture](docs/ARCHITECTURE.md)** | System diagram, data flow, contexts, routing, Supabase schema, security model |
| **[Development](docs/DEVELOPMENT.md)** | Local setup, env vars, dev workflow, testing, linting, Storybook, path aliases |
| **[API Reference](docs/API.md)** | All Edge endpoints, payloads, auth model, HMAC session cookie, Supabase RPC |
| **[Design System](docs/DESIGN_SYSTEM.md)** | Neumorphic tokens (8 shadows, 5 surfaces, 6 borders, 6 radii), 7 style generators, RTL rules |
| **[Deployment](docs/DEPLOYMENT.md)** | Vercel config, middleware, required env vars, Supabase RLS, storage bucket, CI/CD |
| **[TODOs](docs/TODOs.md)** | Prioritized task list synced with codebase status |

---

## 🌍 Live Demo

> **Coming soon** — Deploy to Vercel and add your URL here.

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Run `bun run validate` (type-check + lint + format check)
4. Commit with conventional commits (`feat:`, `fix:`, `chore:`, etc.)
5. Push and open a Pull Request

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgments

- **Sudanese culinary heritage** — The heart of every dish
- **Mantine UI** — Accessible, unstyled components
- **Supabase** — Backend-as-a-service excellence
- **Vercel** — Edge hosting & serverless functions
- **Bun** — Fast JavaScript runtime & package manager
---

## 🚀 Quick Start

### Prerequisites

- **Bun** ≥ 1.0 (`curl -fsSL https://bun.sh/install | bash`)
- **Supabase** project (local or cloud)
- **Vercel** account (for deployment)

### Installation

```bash
# Clone & install
git clone <your-repo>
cd MamaKitchen
bun install

# Configure environment
cp .env.example .env.local
# Edit .env.local with your Supabase & admin credentials
```

### Environment Variables

| Variable | Required | Description |
|----------|:--------:|-------------|
| `VITE_SUPABASE_URL` | ✅ | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | ✅ | Supabase anonymous key |
| `ADMIN_USER` | ✅ | Admin dashboard username |
| `ADMIN_PASS` | ✅ | Admin dashboard password (plaintext, hashed at runtime) |
| `SESSION_SECRET` | ✅ | 32+ char secret for HMAC session cookies |
| `SUPABASE_SERVICE_ROLE_KEY` | ✅ | Service role key (server-only, for admin APIs) |
| `VITE_WHATSAPP_NUMBER` | ✅ | WhatsApp number for orders (e.g., `249912345678`) |

See [`.env.example`](../.env.example) for the full template.

### Development

```bash
# Start dev server (Vite + HMR)
bun run dev

# Run tests (watch mode)
bun run test

# Run tests once (CI)
bun run test:run

# Type-check
bun run validate

# Lint
bun run lint

# Format
bun run format

# Storybook
bun run storybook
```

### Build & Preview

```bash
# Production build
bun run build

# Preview production build locally
bun run preview
```