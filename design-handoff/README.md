# GERAX OS: UI design handoff

This is the UI design for **GERAX OS**, a business management system for GERAX LIMITED. GERAX is a hardware and building-materials business with 3 branches in Dar es Salaam (Kariakoo, Mbezi Beach, Tegeta). Branches are dynamic, so more can be added at any time.

The package has 43 screens across four apps, plus the design system they share. Build the screens to match these designs.

| App | Stack | Target device |
|---|---|---|
| Till / POS | Flutter (Android) | 1366×768 touchscreen |
| Storekeeper tablet | Flutter (Android) | 1194×834 tablet |
| Owner app | Flutter (Android / iOS) | 390×844 phone |
| Back office | React + Tailwind + shadcn/ui | 1440 desktop, keyboard-first |

## What's in this folder

```
README.md          this brief
tokens/
  gerax-tokens.css  the design tokens as CSS variables (.gx = light, .gx.dark = dark)
  tokens.json       the same tokens plus type, spacing, radius and icons, machine-readable
screens/<app>/*.png  each screen at 2× resolution (the visual truth)
html/<app>/*.html    each screen as static HTML/CSS (exact sizes, colours, spacing)
fonts/             Inter and JetBrains Mono (OFL), used by the HTML files
```

- **Treat the PNGs as the target look.** Open the HTML file with the same name in a browser and inspect it for exact measurements.
- **The HTML is a reference, not production code.** It is a static snapshot: scripts are removed, and the EN/SW and light/dark switches don't work there. Rebuild each screen with real components in the stack above. Don't copy the generated class names.

## Brand and visual rules

- **Logo:** black "GER" and red "AX", with a red swoosh over it. The tagline is "Essence of Innovation". The logo in the designs is set in type as a stand-in; swap in the real SVG when you have it.
- **Use red sparingly.** Red is for the brand mark, the Pay button, the focus ring and the current nav item only. Never use it as a fill for large areas.
- **Ink does the work.** Primary buttons are near-black (`--ink`), not red. The only exception is the till's Pay button.
- **Status is always dot + word, never colour alone.** For example: Paid, Partly paid, Overdue, On credit, Synced, Offline.
- **Charts use series colours `--c1`…`--c7`,** not the telcos' brand colours.

## Tokens

The full set is in `tokens/gerax-tokens.css` and `tokens/tokens.json`. Main values:

| Token | Light | Dark |
|---|---|---|
| bg | #F6F6F7 | #09090B |
| surface | #FFFFFF | #121215 |
| border | #E4E4E7 | #26262B |
| text | #0C0C0F | #F4F4F5 |
| text-3 (muted) | #676772 | #90909A |
| brand | #D7141A | #E01B22 |
| success / warning / danger / info | #067647 / #9A5800 / #B42318 / #1D4ED8 | #4CD18F / #F5B544 / #FF7B72 / #7AAEFF |

- **Fonts:** Inter for UI text, with tabular figures on all numbers (`font-variant-numeric: tabular-nums`, plus features cv11 and ss01). JetBrains Mono for SKUs and barcodes.
- **Type scale** (size/line-height · weight):

  | Style | Value |
  |---|---|
  | till-total | 72/76 · 800 |
  | display | 40/48 · 800 |
  | h1 | 28/36 · 750 |
  | h2 | 20/28 · 700 |
  | h3 | 16/24 · 650 |
  | body | 15/22 · 400 |
  | small | 13/18 · 500 |
  | label | 12/16 · 600, uppercase |
  | mono | 13 · 500 |

- **Spacing:** 4px base. Table cell padding-x 16, card padding 24, page gutter 32.
- **Radius:** sm 6 (cards), md 10 (menus), lg 14 (modals), xl 20.
- **Icons:** Lucide at 1.75 stroke, 20 or 24px. Use `lucide-react` on web and `lucide_icons` in Flutter. Icon-only buttons need a tooltip and an aria-label.
- **Density: every screen renders at 95%.** The token and type values above are the 100% values.
  - Web: `.gx-root { zoom: .95 }` on the app root, or scale the Tailwind theme by 0.95.
  - Flutter: `textScaler` 0.95 plus a compact `VisualDensity`.
  - The PNGs already show the 95% result.

### Mapping

- **shadcn/ui:** map `--bg` to `--background`, `--surface` to `--card`/`--popover`, `--text` to `--foreground`, `--ink` to `--primary` (with `--on-ink` as `--primary-foreground`), `--surface-2` to `--muted`/`--secondary`, `--text-3` to `--muted-foreground`, `--border` to `--border`/`--input`, `--brand` to `--ring`, and `--danger` to `--destructive`. Keep `--brand` as an extra accent colour.
- **Flutter:** put the same values in a `ThemeExtension<GeraxColors>` with light and dark instances, and build `ThemeData` from it.

## Behaviour rules

- **Money:** `TZS 1,250,000`, with no decimals. Negative amounts are written `−TZS 45,000` (with a true minus sign).
- **Dates:** `19 Dec 2026` in English and `19 Des 2026` in Kiswahili. Times are 24h (`14:05`).
- **Two languages, English and Kiswahili, on every screen.**
  - Size labels for the Kiswahili text, which runs up to about 30% longer and sometimes much more.
  - Buttons grow rather than truncate, and table headers may wrap to two lines.
  - Every app has an EN/SW switch.
  - Examples: Pay → Lipa, Hold sale → Hifadhi mauzo, Change due → Chenji ya kurudisha, Close shift → Funga zamu, Overdue → Imechelewa.
- **Light and dark mode** on every app.
- **Till:**
  - Touch-first: targets at least 48px, rows 56px, primary actions 64px.
  - The scan field always has focus.
  - No screen is more than two taps from Sell.
  - It must keep working offline and sync later (see screen 04, the offline view).
  - A discount above the cashier's limit asks for a manager PIN.
- **Back office:**
  - Keyboard-first, with Ctrl K for search/jump and shortcut hints on primary actions (e.g. "Approve PO Ctrl ↵").
  - Every page uses the shared Sidebar and Topbar (`00-design-system/04-sidebar`, `05-topbar`).
- **Units and price tiers:** products sell in several units, e.g. bag / pallet ×40, piece / bundle ×10, metre / roll 100m. Each unit has its own price tier.
- **TRA:** fiscal receipts go through a VFD and carry a QR code. Z reports run nightly, and offline receipts queue until the connection is back.
- **Mobile money:** M-Pesa, Mixx by Yas, Airtel Money and HaloPesa statements are matched to sales in reconciliation.

## Screens

### 00 · Design system
| File | Shows |
|---|---|
| 01-main | Foundations: colour, type, spacing, radius, icons, EN↔SW length budget |
| 02-components | Buttons, status badges (EN/SW), inputs with validation, tabs/toggles, command palette, KPI cards (loading/error), toasts, modal, empty state, drawer, till keypad |
| 03-data-table | Data table plus empty, loading, error and offline states |
| 04-sidebar | Shared back-office sidebar |
| 05-topbar | Shared back-office top bar (branch picker, breadcrumbs, search, EN/SW, theme, notifications) |

### 01 · Till / POS (Flutter, 1366×768)
| File | Shows |
|---|---|
| 01-till-sign-in | PIN sign-in, choose the cashier |
| 02-till-open-shift | Count the opening float |
| 03-till-sell | Selling screen: categories, product grid, cart, customer with credit limit (EN, light, online) |
| 04-till-sell-offline | The same screen in SW, dark, offline |
| 05-till-payment | Split payment: cash, M-Pesa, bank and credit, with change due |
| 06-till-receipt | Sale complete and the 80mm receipt with TRA QR |
| 07-till-manager-pin | Discount above the cashier's limit needs a manager PIN |
| 08-till-close-shift | Blind close: count the drawer before the system total is shown |

### 02 · Owner app (Flutter, 390×844)
| File | Shows |
|---|---|
| 01-mobile-home | Today's sales, cash, receivables, payables, variances, low stock |
| 02-mobile-approvals | Approvals inbox: discounts, POs, write-offs, credit limits |
| 03-mobile-home-dark | Summary in SW and dark |

### 03 · Storekeeper tablet (Flutter, 1194×834)
| File | Shows |
|---|---|
| 01-tablet-receive / 02-tablet-receive-sw | Receive goods against a PO; damaged bags become a supplier claim |
| 03-tablet-count / 04-tablet-count-en / 05-tablet-count-dark | Blind stock count by shelf, with keypad |

### 04 · Back office (React + Tailwind + shadcn/ui, 1440)
| File | Shows |
|---|---|
| 01-dashboard / 02-dashboard-dark | Owner dashboard: KPIs, sales trend, payment mix, cash by account, top products, low stock, cash variances |
| 03-catalog-product | Product detail: units and price tiers, stock by branch |
| 04-inventory-transfers | Stock transfers between branches |
| 05-purchase-order | PO detail with owner approval (POs above TZS 5,000,000 need the owner) |
| 06-supplier-profile / 07-…-dark | Supplier profile: balance, bills, delivery performance |
| 08-sales-quotation | Quotation with discount and validity, convert to invoice |
| 09-sales-invoices / 10-…-dark | Invoices list: outstanding, overdue, paid |
| 11-sales-return | Return and credit note |
| 12-customer-profile | Customer profile, credit limit, statement |
| 13-finance-expenses | Expenses with the new-expense drawer (receipt photo, VAT split, approval) |
| 14-finance-recon | Mobile money reconciliation (statement lines matched to sales) |
| 15-finance-cash-bank / 16-…-dark | Cash and bank: tills, safes, banks, wallets, in-transit |
| 17-finance-journal | Journal entry (depreciation and accruals) |
| 18-reports-pl | Profit and loss, month against previous month |
| 19-settings-roles | Users, roles and approval limits |
| 20-settings-branches | Branches: managers, hours and rules (dynamic: add or remove branches) |
| 21-settings-tra | Tax and TRA VFD settings |
| 22-settings-devices | Devices, receipt layout and printers |

The sample data (customers, products, amounts) is consistent across screens. Use it as seed data. Note: the TIN/VRN numbers in the screens are sample values, not real registrations.

## Suggested prompt for Claude Code

> Read `design-handoff/README.md`, then build the GERAX OS UI to match the designs in `design-handoff/screens` (use `design-handoff/html` for exact measurements and `design-handoff/tokens` for theming).
>
> 1. Start with the theme: tokens, light/dark, EN/SW strings and 95% density. Then build the shared shell (Sidebar and Topbar). Then build the screens app by app.
> 2. The back office uses React + Tailwind + shadcn/ui. The till, storekeeper tablet and owner app use Flutter.
> 3. Use mock data that matches the screens.
> 4. After each screen, compare a screenshot with the PNG and fix the differences.
