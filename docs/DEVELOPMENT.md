# Development Guide

> Local setup, workflow, tooling, and contribution guidelines for MamaKitchen.

---

## 🖥 Local Environment Setup

### Prerequisites

| Tool | Version | Install Command |
|------|---------|-----------------|
| **Bun** | ≥ 1.1 | `curl -fsSL https://bun.sh/install \| bash` |
| **Node.js** | ≥ 20 (for tooling compatibility) | `bun add -g node@20` or nvm |
| **Git** | ≥ 2.40 | OS package manager |
| **VS Code** | Latest | <https://code.visualstudio.com> |

### Recommended VS Code Extensions

```json
// .vscode/extensions.json
{
  "recommendations": [
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "bradlc.vscode-tailwindcss",
    "mikestead.dotenv",
    "formulahendry.auto-rename-tag",
    "christian-kohler.path-intellisense"
  ]
}
```

### First-Time Setup

```bash
# 1. Clone repository
git clone <your-repo-url>
cd MamaKitchen

# 2. Install dependencies (uses bun.lockb)
bun install

# 3. Copy environment template
cp .env.example .env.local

# 4. Configure .env.local (see below)

# 5. Verify setup
bun run validate    # Type-check + lint + format check
bun run test:run    # Run tests once
```
---

## ⚙ Environment Variables

### `.env.local` (Required for Development)

```bash
# Supabase (Client-safe — exposed to browser via VITE_)
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

# Admin Auth (Server-only — NEVER prefix with VITE_)
ADMIN_USER=admin
ADMIN_PASS=your-secure-password
SESSION_SECRET=generate-with-openssl-rand-base64-32

# Supabase Service Role (Server-only)
SUPABASE_SERVICE_ROLE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

# WhatsApp (Client-safe)
VITE_WHATSAPP_NUMBER=249912345678
```

### Generate `SESSION_SECRET`

```bash
# Option 1: OpenSSL (recommended)
openssl rand -base64 32

# Option 2: Node.js
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"

# Option 3: Bun
bun -e "console.log(crypto.getRandomValues(new Uint8Array(32)).reduce((s,b)=>s+b.toString(16).padStart(2,'0'),''))"
```

### Environment Variable Rules

| Prefix | Exposure | Use For |
|--------|----------|---------|
| `VITE_` | **Client + Server** (injected at build) | Public config: Supabase URL, anon key, WhatsApp number |
| *(no prefix)* | **Server only** (Edge functions) | Secrets: passwords, service keys, session secret |

> ⚠️ **Never** commit `.env.local` — it's in `.gitignore`. Use Vercel dashboard for production env vars.
---

## 🔧 Development Workflow

### Available Scripts (`package.json`)

| Command | Description |
|---------|-------------|
| `bun run dev` | Start Vite dev server with HMR (port 5173) |
| `bun run build` | Production build to `dist/` |
| `bun run preview` | Preview production build locally |
| `bun run test` | Vitest watch mode |
| `bun run test:run` | Single test run (CI) |
| `bun run test:ui` | Vitest UI dashboard |
| `bun run validate` | `tsc --noEmit` + `eslint .` + `prettier --check .` |
| `bun run lint` | ESLint only |
| `bun run format` | Prettier write |
| `bun run typecheck` | TypeScript only (`tsc --noEmit`) |
| `bun run storybook` | Start Storybook (port 6006) |
| `bun run build-storybook` | Build static Storybook to `storybook-static/` |

### Typical Dev Session

```bash
# Terminal 1: Dev server
bun run dev

# Terminal 2: Tests (watch)
bun run test

# Terminal 3: Storybook (optional)
bun run storybook

# Before commit:
bun run validate    # Must pass
```

### Git Hooks (Husky)

```bash
# Installed automatically via `bun install` (prepare script)
# Runs on pre-commit:
#   - lint-staged (eslint --fix + prettier --write on staged files)
# Runs on commit-msg:
#   - commitlint (conventional commits)
```
---

## 📝 Code Conventions

### TypeScript

- **Strict mode**: Enabled (`tsconfig.json`)
- **No `any`**: Use `unknown` or proper types
- **Interfaces over types** for object shapes
- **Explicit return types** on exported functions
- **Path aliases**: `@/*` → `src/*`

```ts
// ✅ Good
interface Dish {
  id: string;
  name_ar: string;
  name_en: string;
  price: number;
}

export function formatPrice(price: number, locale: 'ar' | 'en'): string {
  return new Intl.NumberFormat(locale, { style: 'currency', currency: 'SDG' }).format(price);
}

// ❌ Avoid
function formatPrice(price: any) { ... }
```

### React

- **Function components** with hooks
- **Named exports** for components
- **Colocate** types with components
- **Custom hooks** for reusable logic (`useMenu`, `useCart`, `useLanguage`)

```tsx
// ✅ Component pattern
interface DishCardProps {
  dish: Dish;
  onAdd: (dish: Dish) => void;
}

export function DishCard({ dish, onAdd }: DishCardProps) {
  const { t } = useLanguage();
  return (
    <NeumorphicCard onClick={() => onAdd(dish)}>
      <Text>{t === 'ar' ? dish.name_ar : dish.name_en}</Text>
    </NeumorphicCard>
  );
}
```

### Styling (Neumorphic System)

- **Never write raw CSS** — use `style` prop with generators from `src/styles/neumorphic.ts`
- **RTL-aware**: Use `getNeumorphicShadow(..., { rtl })` for omnidirectional shadows
- **Theme-aware**: Generators accept `theme: 'light' | 'dark'`

```tsx
// ✅ Correct
<div style={getNeumorphicCardStyle({ theme: 'light', rtl: false })} />

// ❌ Avoid
<div className="my-custom-class" />
```

### File Naming

| Type | Convention | Example |
|------|------------|---------|
| Components | PascalCase + `.tsx` | `DishCard.tsx` |
| Hooks | `use` + PascalCase + `.ts` | `useMenu.ts` |
| Contexts | PascalCase + `Context.tsx` | `CartContext.tsx` |
| Utilities | camelCase + `.ts` | `orderValidation.ts` |
| Pages | PascalCase + `.page.tsx` | `Home.page.tsx` |
| Types | PascalCase + `.types.ts` | `menu.types.ts` |

---

## 🧪 Testing

### Stack

- **Vitest** — Fast unit/integration tests
- **React Testing Library** — Component testing
- **jsdom** — DOM environment
- **@testing-library/user-event** — User interactions

### Test Structure

```
src/
├── test/
│   ├── setup.ts              # Global test setup (jest-dom, RTL config)
│   └── utils/
│       └── renderWithProviders.tsx  # Wrapper with all contexts
├── components/**/*.test.tsx  # Component tests
├── context/**/*.test.tsx     # Context tests
└── hooks/**/*.test.ts        # Hook tests
```

### Running Tests

```bash
# Watch mode (TDD)
bun run test

# CI mode (single run, coverage)
bun run test:run

# With UI dashboard
bun run test:ui
```

### Writing Tests

```tsx
// src/components/Menu/DishCard.test.tsx
import { render, screen, fireEvent } from '@/test/utils/renderWithProviders';
import { DishCard } from './DishCard';
import { vi } from 'vitest';

describe('DishCard', () => {
  const mockDish = {
    id: '1',
    name_ar: 'فلافل',
    name_en: 'Falafel',
    price: 15,
    category: 'sides',
    is_available: true,
  };

  it('renders dish name in current language', () => {
    render(<DishCard dish={mockDish} onAdd={vi.fn()} />);
    expect(screen.getByText('Falafel')).toBeInTheDocument();
  });

  it('calls onAdd when clicked', () => {
    const onAdd = vi.fn();
    render(<DishCard dish={mockDish} onAdd={onAdd} />);
    fireEvent.click(screen.getByText('Falafel'));
    expect(onAdd).toHaveBeenCalledWith(mockDish);
  });
});
```

### Test Utilities

```tsx
// src/test/utils/renderWithProviders.tsx
import { render } from '@testing-library/react';
import { LanguageProvider } from '@/context/LanguageContext';
import { CartProvider } from '@/context/CartContext';
import { MenuProvider } from '@/context/MenuContext';

export function renderWithProviders(ui: React.ReactElement) {
  return render(
    <LanguageProvider>
      <CartProvider>
        <MenuProvider>{ui}</MenuProvider>
      </CartProvider>
    </LanguageProvider>
  );
}
```
---

## 📚 Storybook

### Purpose

- Develop UI components in isolation
- Visual regression testing
- Design system documentation

### Running

```bash
bun run storybook        # Dev server at http://localhost:6006
bun run build-storybook  # Static build to storybook-static/
```

### Story Structure

```
src/
├── components/
│   ├── ui/
│   │   ├── NeumorphicButton.stories.tsx
│   │   ├── NeumorphicCard.stories.tsx
│   │   └── NeumorphicInput.stories.tsx
│   ├── Menu/
│   │   └── DishCard.stories.tsx
│   └── Cart/
│       └── CartDrawer.stories.tsx
```

### Story Template

```tsx
// src/components/ui/NeumorphicButton.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { NeumorphicButton } from './NeumorphicButton';

const meta: Meta<typeof NeumorphicButton> = {
  title: 'UI/NeumorphicButton',
  component: NeumorphicButton,
  tags: ['autodocs'],
  argTypes: {
    variant: { control: 'select', options: ['primary', 'secondary', 'ghost'] },
    size: { control: 'select', options: ['sm', 'md', 'lg'] },
  },
};

export default meta;
type Story = StoryObj<typeof NeumorphicButton>;

export const Primary: Story = { args: { children: 'Click me', variant: 'primary' } };
export const Secondary: Story = { args: { children: 'Click me', variant: 'secondary' } };
export const Loading: Story = { args: { children: 'Loading...', loading: true } };
```

---

## 🔍 Linting & Formatting

### ESLint Config (Flat Config)

```js
// eslint.config.js
export default [
  ...typescript.configs.recommended,
  ...react.configs.recommended,
  ...reactHooks.configs.recommended,
  {
    rules: {
      '@typescript-eslint/no-explicit-any': 'error',
      '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
      'react-hooks/exhaustive-deps': 'warn',
    },
  },
];
```

### Prettier Config

```json
// .prettierrc
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 100,
  "bracketSpacing": true,
  "arrowParens": "avoid"
}
```

### Run Commands

```bash
bun run lint       # Check only
bun run format     # Auto-fix formatting
bun run validate   # Type-check + lint + format check (CI gate)
```
---

## 🐛 Debugging

### VS Code Launch Config

```json
// .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug Vitest",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/node_modules/vitest/vitest.mjs",
      "args": ["run"],
      "console": "integratedTerminal"
    },
    {
      "name": "Debug Vite Dev",
      "type": "chrome",
      "request": "launch",
      "url": "http://localhost:5173",
      "webRoot": "${workspaceFolder}/src"
    }
  ]
}
```

### Useful Debug Tips

| Issue | Solution |
|-------|----------|
| Supabase not connecting | Check `VITE_SUPABASE_URL` format (no trailing slash) |
| Middleware not triggering | Ensure `vercel.json` has `functions` config; test on Vercel preview |
| RTL shadows wrong | Verify `dir` attribute on `<html>` matches `LanguageContext` |
| Cart not persisting | Check `localStorage.cart` in DevTools Application tab |
| HMAC verification fails | Ensure `SESSION_SECRET` matches between dev and deployed env |
---

## 📦 Dependency Management

### Adding Packages

```bash
# Runtime dependency
bun add <package>

# Dev dependency
bun add -D <package>

# Peer dependency (rare)
bun add -P <package>
```

### Updating

```bash
bun update           # Update all to latest compatible
bun update <pkg>     # Update specific package
```

### Lockfile

- **`bun.lockb`** — Binary lockfile (committed)
- **Do not** commit `package-lock.json` or `yarn.lock`
- Run `bun install` to regenerate lockfile
---

## 🚢 Pre-Deploy Checklist

Before pushing to main:

- [ ] `bun run validate` passes (type-check + lint + format)
- [ ] `bun run test:run` passes (all tests green)
- [ ] `bun run build` succeeds (no TypeScript errors)
- [ ] No `console.log` / `debugger` in production code
- [ ] Environment variables configured in Vercel dashboard
- [ ] Supabase RLS policies tested
- [ ] WhatsApp number format validated (`2499XXXXXXXX`)