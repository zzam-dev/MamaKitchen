# Design System

> MamaKitchen's centralized warm-culinary tokens, omnidirectional neumorphism, dark mode rules, and RTL layout architecture.

**Single Source of Truth:** [`src/styles/neumorphic.ts`](../src/styles/neumorphic.ts) (re-exported via [`src/theme.ts`](../src/theme.ts)).

---

## 🎨 Brand Identity & Color Tokens

MamaKitchen pairs traditional Sudanese culinary warmth with high-contrast maroon actions:

| Token | Hex | Role |
|-------|-----|------|
| `brandTokens.cream` | `#F9EDD8` | Light-mode storefront canvas & header surface |
| `brandTokens.red` | `#8C1C13` | Primary brand maroon (CTAs, active states, headings, badges) |
| `brandTokens.gold` | `#A67C52` | Warm caramel gold accent & dividers |
| `brandTokens.creamDark` | `#2a1f14` | Dark warm cocoa reference tone |

**Mantine Theme Scales (`src/theme.ts`):**
- `primaryColor: 'brand'`, `defaultRadius: 'md'`
- `colors.brand` — 10-shade maroon tuple (`#FDF2F0` to `#4A0F0B`, primary at index `7`: `#8C1C13`)
- `colors.gold` — 10-shade caramel tuple (`#FDF8F0` to `#362314`, primary at index `4`: `#C49A6C`)

**Layout Canvas Colors (`src/Router.tsx`):**

| Layout | Surface | Light Mode | Dark Mode |
|--------|---------|------------|-----------|
| **Storefront** | Header | `#F9EDD8` (`brandTokens.cream`) | `#231812` |
| **Storefront** | Main Canvas | `#F9EDD8` (`brandTokens.cream`) | `rgba(20, 20, 20, 1)` |
| **Admin** | Header | `#ffffff` | `var(--mantine-color-dark-7)` |
| **Admin** | Main Canvas | `#f8f9fa` | `var(--mantine-color-dark-9)` |

---

## 🧭 Core Design Rules

```mermaid
flowchart LR
    Design["MamaKitchen UI Element"] --> Check{"Is it a Primary Order CTA?"}
    Check -- "Yes (Add to Order, View Order, Sign In)" --> Solid["Solid / Gradient Maroon\nNO Neumorphism"]
    Check -- "No (Card, Modal, Pill, Toggle, Badge)" --> Mode{"Color Scheme?"}
    Mode -- "Light Mode" --> Light["Symmetrical Shadow (0 0 X)\n+ Subtle 1px Hairline Border"]
    Mode -- "Dark Mode" --> Dark["Symmetrical Shadow (0 0 X)\n+ border: none"]
```

1. **Omnidirectional Symmetrical Shadows (`0 0 ...`):**
   Every neumorphic shadow uses zero X/Y offset (`0 0 blur ...`) instead of diagonal `4px 4px` shadows. Elements look evenly extruded in both **LTR (English)** and **RTL (Arabic)** without flipping light sources.
2. **Dark Mode Borderless Rule:**
   In dark mode, all neumorphic borders resolve to `'none'`. Hairline strokes around dark surfaces break the clay-like extrusion illusion.
3. **Primary CTA Exemption Rule:**
   Order action buttons (`Add to Order`, `View Order` floating bar, `Checkout via WhatsApp`, `Sign In`) are **intentionally excluded from neumorphism** so they keep maximum contrast and tactile visual priority.

---

## 🧱 Neumorphic Tokens (`neumorphicTokens`)

### 1. Shadows (`neumorphicTokens.shadows`) — 8 Token Groups

| Group | Purpose | Light Mode | Dark Mode |
|-------|---------|------------|-----------|
| `card` (`resting` / `hover`) | Storefront dish cards & list items | Warm brown ambient + white highlight (`resting`) / wide lift (`hover`) | Deep espresso base (`resting`) / soft warm lift (`hover`) |
| `modal` | Dish detail dialog | `0 0 35px rgba(130, 85, 55, 0.18), 0 0 70px rgba(130, 85, 55, 0.08)` | `0 0 50px rgba(0, 0, 0, 0.9), 0 0 100px rgba(0, 0, 0, 0.6)` |
| `control` (`resting` / `active`) | TopBar icons, Grid/List toggles, Steppers | Soft raised brown/white (`resting`) / maroon glow (`active`) | Subtle black (`resting`) / crimson radiance (`active`) |
| `chip` (`resting` / `selected`) | Portion size & per-piece pills | Cream lift (`resting`) / maroon radiance (`selected`) | Deep shadow (`resting`) / soft crimson (`selected`) |
| `priceTag` | Price capsule on cards & list items | `0 0 8px rgba(130, 85, 55, 0.08), 0 0 4px rgba(255, 255, 255, 0.9)` | `0 0 2px rgba(0, 0, 0, 0.33)` |
| `image` | Circular/rounded food photography halo | `0 0 18px rgba(130, 85, 55, 0.12), 0 0 8px rgba(255, 255, 255, 0.8)` | `0 0 20px rgba(0, 0, 0, 0.7)` |
| `stepper` | Quantity adjustment tray (`- 1 +`) | `0 0 8px rgba(82, 54, 35, 1), 0 0 4px rgba(255, 255, 255, 0.8)` | `inset 0 0 10px rgba(0, 0, 0, 0.5)` |
| `badge` (`sale` / `dark`) | `SaleBadge` ribbon & "Unavailable" tag | Crimson glow (`sale`) / dark occlusion (`dark`) | Deep crimson (`sale`) / deep occlusion (`dark`) |

### 2. Surfaces (`neumorphicTokens.surfaces`)

| Surface | Light Mode | Dark Mode |
|---------|------------|-----------|
| `card` | `#ffffff` | `#231812` |
| `control` | `#ffffff` | `#2e2019` |
| `chip.normal` | `#FFF9F0` | `#2c1e17` |
| `chip.selected` | `#8C1C13` | `#8C1C13` |
| `chip.sale` | `#FFF0F0` | `rgba(232, 60, 60, 0.22)` |
| `stepper` | `rgba(140, 27, 19, 1)` | `rgba(0, 0, 0, 0.35)` |

### 3. Borders (`neumorphicTokens.borders`)

| Token | Light Mode | Dark Mode |
|-------|------------|-----------|
| `subtle` | `1px solid rgba(0, 0, 0, 0.03)` | `none` |
| `control` | `1px solid rgba(0, 0, 0, 0.08)` | `none` |
| `selected` | `1px solid #8C1C13` | `none` |
| `sale` | `1px solid #8C1C13` | `none` |
| `none` | `none` | `none` |

### 4. Corner Radii (`neumorphicTokens.radii`)

| Token | Value (`px`) | Applied To |
|-------|--------------|------------|
| `card` | `16` | `DishCard`, `DishListItem` |
| `modal` | `20` | `DishDetailModal`, `AdminLoginPage` card |
| `control` | `8` | `TopBar` controls, View toggles, Stepper container |
| `chip` | `8` | Portion chips, `PriceTagCapsule` |
| `badge` | `8` | `SaleBadge`, status pills |

---

## 🛠 Style Generator Helpers

`src/styles/neumorphic.ts` exports 6 helper functions consumed directly via React `style` / `styles` props:

1. `getNeumorphicCardStyle(isDark, hovered = false, available = true)` — Card surface, hover lift (`translateY(-6px)`), grayscale/opacity dimming (`0.85` / `0.65`) when unavailable.
2. `getNeumorphicPriceTagStyle(isDark, isOnSale = false, available = true)` — Inline-flex price capsule; highlights sale items and mutes unavailable tags.
3. `getNeumorphicChipStyle(isDark, isSelected = false)` — Portion size (`S`/`M`/`L`) and "By Piece" pill buttons.
4. `getNeumorphicControlStyle(isDark, isActive = false)` — Utility buttons (`TopBar`, Grid/List switcher, `+`/`-` icons). Active state swaps to `brandTokens.red` with white text.
5. `getNeumorphicStepperContainerStyle(isDark)` — Container around the quantity stepper (raised in light mode, inset carved tray in dark mode).
6. `getNeumorphicModalStyles(isDark)` — Returns `{ content, header, body }` configuration for Mantine `<Modal styles={...} />`.

---

## 🌍 Bilingual & RTL Rules

Managed by [`src/context/LanguageContext.tsx`](../src/context/LanguageContext.tsx) with dictionaries in `src/locales/`:

- **Default Language:** Arabic (`'ar'`), stored in `localStorage` under `mama-kitchen-lang`.
- **Document Sync:** Updating language automatically sets `document.documentElement.dir` (`'rtl'` or `'ltr'`) and `document.documentElement.lang`.
- **Drawer & Directional UI:**
  - `CartDrawer` opens on `left` when `isArabic` is true, and `right` in English.
  - Bilingual dish fields (`title` / `title_ar`, `description` / `description_ar`) select dynamically from `isArabic`.
  - Inputs in `AdminLoginPage` and `CartCustomerForm` explicitly bind `dir={isArabic ? 'rtl' : 'ltr'}`.
- **Discount Display Standard:** Whenever `sale` is `true` and a `discountedPrice` exists, `PriceTagCapsule` and `DishListItem` display the original price with `textDecoration: 'line-through'` alongside the discounted price.
