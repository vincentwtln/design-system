# Acme Design System · DESIGN.md

> **For coding agents:** This file is the contract for every UI you build with this design system. Read it before writing markup. If something isn't covered here, choose the quieter, more minimal option and match existing components. Never invent new colors, sizes or radii.

- **Figma source of truth:** https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q (pages: *Cover & Guide*, *Foundations*, *Components*)
- **Tokens in code:** `globals.css` of this package, imported via `@import "@vincentwtln/design-system/globals.css"` (Tailwind v4 + shadcn/ui). Figma variable names = CSS variable names 1:1. Each Figma variable carries its CSS name as *code syntax*.
- **Stack:** Next.js (App Router) · Tailwind CSS v4 · shadcn/ui · lucide-react · `next/font`

---

## 1. Design principles

1. **Clean and airy.** Plenty of whitespace and few elements per section. When in doubt, remove rather than add.
2. **Monochrome first, blue as accent.** The UI is black, white and gray. Blue marks only what matters: links, focus, highlights and small details.
3. **Hairlines over shadows.** Surfaces are separated by 1px borders. Shadows are a hint (`shadow-xs`), not a style.
4. **Code is decoration.** Code blocks and terminals are the main visual elements of the page (dev-tool aesthetic). Avoid stock illustrations and 3D blobs.
5. **Precise typography.** Inter at weight 500 with negative tracking for headlines and 400 for body. Never use 600/700 for headlines.

---

## 2. Setup

```tsx
// app/layout.tsx
import { Inter, JetBrains_Mono } from "next/font/google";
const inter = Inter({ subsets: ["latin"], variable: "--font-inter" });
const mono = JetBrains_Mono({ subsets: ["latin"], variable: "--font-jetbrains-mono" });

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" className={`${inter.variable} ${mono.variable}`} suppressHydrationWarning>
      <body>{children}</body>
    </html>
  );
}
```

- Dark mode: class strategy (`.dark` on `<html>`), e.g. with `next-themes` (`attribute="class"`, `defaultTheme="system"`).
- shadcn/ui: `components.json` → `"cssVariables": true`, `"baseColor": "neutral"`. Then restyle the generated components as described in section 7.
- Icons: `lucide-react`, always `className="size-4" strokeWidth={1.5}` (20px variant: `size-5`).

---

## 3. Color

### 3.1 Semantic tokens (only these may be used in components)

| Token / utility | Light | Dark | Use |
|---|---|---|---|
| `background` | #FFFFFF | #0A0A0A | Page background |
| `foreground` | #0A0A0A | #FAFAFA | Text, icons |
| `card` / `card-foreground` | #FFFFFF | #111111 | Cards |
| `popover` / `popover-foreground` | #FFFFFF | #171717 | Dropdowns, mobile menu |
| `primary` / `primary-foreground` | #0A0A0A / #FAFAFA | #FAFAFA / #0A0A0A | **Primary button** (never blue) |
| `primary-hover` | #262626 | #E5E5E5 | Primary hover |
| `secondary` | #F5F5F5 | #262626 | Neutral surfaces, neutral badge |
| `muted` / `muted-foreground` | #F5F5F5 / #6B6B6B | #171717 / #A3A3A3 | Subtle areas / supporting text |
| `accent` / `accent-foreground` | #F5F5F5 | #262626 | **Hover surface** (shadcn naming!) – not brand |
| `border` · `border-strong` · `input` | #E5E5E5 · #D4D4D4 · #8A8A8A | #262626 · #404040 · #666666 | Hairlines, hover borders, input outlines (≥ 3:1) |
| `ring` | #2563EB | #3B82F6 | Focus ring |
| `brand` / `brand-foreground` / `brand-subtle` | #2563EB / #FFF / #EFF6FF | #60A5FA / #0A0A0A / #172554 | Accents, highlights, badges |
| `link` | #2563EB | #60A5FA | Inline links |
| `success` · `warning` · `destructive` (+ `-subtle`) | green-700 · amber-700 · red-700 | green-400 · amber-400 · red-400 | Status only |
| `grid-line` | #F5F5F5 | #171717 | Background grid (`bg-grid`) |
| `code-background` | #FAFAFA | #111111 | Code blocks, terminal |
| `overlay` | black 50% | black 70% | Scrim behind sheets and dialogs (`backdrop:bg-overlay`), nothing else |

### 3.2 Color rules

- ✅ `bg-primary text-primary-foreground` for the **one** main CTA per viewport.
- ✅ Blue only for: `text-link`, `ring-ring`, `text-brand` (a highlighted word, an icon, a status), `bg-brand-subtle text-brand` (a badge), and strings in code.
- ❌ No blue on large surfaces (sections, hero backgrounds, cards).
- ❌ No `bg-blue-600`, `text-neutral-500`, hex values or `bg-[#…]`. Primitives are for `globals.css` only.
- ❌ No gradients on surfaces. The only decoration allowed is `bg-grid` (faded with a mask) and code blocks.
- ❌ `accent` is **not** the brand color. It is the gray hover surface from shadcn.
- Text on tinted backgrounds always uses the matching role color (`bg-success-subtle text-success`).

---

## 4. Typography

**Fonts:** Inter (`font-sans`, weights 400/500) · JetBrains Mono (`font-mono`, 400/500).

| Figma style | Tailwind | Size/line-height · tracking | Use |
|---|---|---|---|
| Display/XL | `text-display-xl` | 64/68 · −3% · 500 | Hero headline ≥ lg |
| Display/LG | `text-display-lg` | 56/60 · −3% · 500 | Hero headline md |
| Heading/H1 | `text-h1` | 48/52 · −2.5% · 500 | Section headline ≥ md |
| Heading/H2 | `text-h2` | 36/40 · −2% · 500 | Section headline mobile, hero mobile |
| Heading/H3 | `text-h3` | 24/32 · −1.5% · 500 | Subsections, pricing price |
| Heading/H4 | `text-h4` | 20/28 · −1% · 500 | Card titles |
| Body/LG | `text-lg` | 18/28 | Hero subline, lead text |
| Body/MD | `text-base` | 16/24 | Body text |
| Body/SM | `text-sm` | 14/20 | Card text, footer |
| Body/XS | `text-xs` | 12/16 | Legal, captions |
| Label/MD | `text-sm font-medium` | 14/20 · 500 | Buttons md/lg, nav |
| Label/SM | `text-label-sm font-medium` | 13/18 · 500 | Buttons sm, badges, tabs |
| Mono/MD | `font-mono text-code` | 14/22 | Code blocks, terminal |
| Mono/SM | `font-mono text-code-sm` | 13/20 | Inline code, file names |
| Mono/Eyebrow | `font-mono text-eyebrow uppercase` | 12/16 · +4% · 500 | Eyebrow above section headlines (in `text-brand` or `text-muted-foreground`) |

**Rules**
- Responsive hero: `text-h2 md:text-display-lg lg:text-display-xl`. Section headlines: `text-h2 md:text-h1`.
- Headlines `text-balance`, body copy `text-pretty`. Max line length: headlines `max-w-3xl`, body text `max-w-2xl`.
- Hierarchy comes from size and color (`foreground` vs. `muted-foreground`), never from bold (no `font-semibold`/`font-bold`).
- Inline code: `font-mono text-code-sm bg-muted rounded-sm px-1.5 py-0.5`.
- Sentence case for buttons, headlines and labels ("Get started", not "Get Started").

---

## 5. Spacing and layout

- 4px base = Tailwind scale (`p-4` = 16px). Only use scale values. No arbitrary values.
- **Container:** `mx-auto w-full max-w-site px-gutter` (1200px + 24px side padding).
- **Sections:** `py-section-mobile md:py-section` (64px / 96px). Don't stack additional spacing on top.
- **Inside a section:** eyebrow → headline `mt-3`, headline → subline `mt-4`, header → content `mt-12 md:mt-16`.
- **Grids:** Features `grid gap-4 md:grid-cols-2 lg:grid-cols-3`. Pricing `grid gap-6 lg:grid-cols-3`.
- **Card padding:** `p-6` (feature, testimonial), `p-8` (pricing).
- Sections may be separated by a `border-t border-border` hairline (full width or container width), never by colored bands.

## 6. Shape, depth, motion

| Element | Radius | Border | Shadow |
|---|---|---|---|
| Button, Icon Button, Badge | `rounded-full` | Secondary: `border` | – |
| Input | `rounded-sm` (8px) | `border-input` | `shadow-xs` |
| Tab, menu item, copy button | `rounded-md` / `rounded-sm` | – | – |
| Card, code block, terminal | `rounded-lg` (12px) | `border` | `shadow-xs` |
| Large panels (product screenshot) | `rounded-xl` (16px) | `border` | `shadow-sm` |
| Popover, dropdown, mobile sheet | `rounded-lg` | `border` | `shadow-md` |
| Bottom sheet (§12 › Sheet) | `rounded-t-xl` | `border-t` | – (the scrim separates) |

- Dark mode: `--shadow` is transparent, so the borders carry the separation. Don't add dark-specific shadows.
- **Motion:** `transition-colors duration-150 ease-out` for hover (color, background, border). `duration-200 ease-out` for opacity and accordion height. No bounce, no scale on hover, no scroll reveals. `prefers-reduced-motion` is respected globally.
- **The one transform:** a bottom sheet (§12 › Sheet) slides in with `duration-300 ease-sheet` and out with `duration-200 ease-out`; its scrim fades with `duration-200`. `ease-sheet` is used nowhere else, and nothing else moves by transform.
- **Focus:** always `focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 focus-visible:ring-offset-background`.

---

## 7. Components

Figma component names in **bold**. All variants and properties exist in the Figma file unless marked *(spec, Figma pending)*.

### Basics

**Button** – `components/ui/button.tsx` (shadcn, restyled)
- Variants: `default` (= Figma Primary), `outline` (= Secondary), `ghost`. Sizes: `sm` h-8 px-3 `text-label-sm`, `default` h-10 px-4 `text-sm`, `lg` h-12 px-6 `text-sm`. Always `rounded-full font-medium gap-1.5` (sm) / `gap-2`.
- Primary: `bg-primary text-primary-foreground hover:bg-primary-hover`.
- Secondary: `border border-border bg-background hover:bg-accent hover:border-border-strong`.
- Ghost: `hover:bg-accent`.
- Optional trailing icon `ArrowRight` (size-4, strokeWidth 1.5). On hover it may move `translate-x-0.5` (the only motion allowed).
- **Max one primary per viewport.** Pairing in the hero: Primary "Get started" + Secondary "Read the docs".
- Disabled: `disabled:opacity-50 disabled:pointer-events-none` (avoid it where possible).

**Icon Button** – `Button size="icon"`: `size-8` (sm) / `size-10`, `rounded-full`, variants outline/ghost. Always set `aria-label`.

**Link** – Default: `text-link hover:underline underline-offset-4`. Muted (nav, footer): `text-muted-foreground hover:text-foreground transition-colors`. External links with `ArrowUpRight`.

**Badge** – `inline-flex items-center rounded-full px-2 py-0.5 text-label-sm font-medium`. Variants: neutral `bg-secondary text-secondary-foreground`, brand `bg-brand-subtle text-brand`, success/warning/destructive analogous with `-subtle`, outline `border text-foreground`.

**Input** – `h-10 rounded-sm border border-input bg-background px-3 text-base md:text-sm shadow-xs placeholder:text-muted-foreground hover:border-foreground`. 16px below md, or iOS zooms in on focus. Focus: ring (see above). Error: `border-destructive` + helper text `text-sm text-destructive`. Optional leading icon (`Search`, muted-foreground, `pl-9`).

### Navigation

**Announcement Bar** – Full width, `h-10 border-b`, centered: brand badge "New" + message `text-sm` + link with `ArrowRight`. Max one at a time.

**Navbar** – `sticky top-0 z-50 h-16 border-b bg-background/80 backdrop-blur`. Container `max-w-site`. Left: logo (22px) + 4 muted links (`gap-6`, `gap-10` to the logo). Right: Ghost sm "Sign in" + Primary sm "Get started" (no icon). Mobile (< md): logo + Ghost icon button `Menu` → full-width sheet (`bg-popover shadow-md`) with the links stacked and full-width buttons.

**Footer** – `border-t pt-16 pb-8`. Top: logo + tagline (`text-sm text-muted-foreground`, max 2 lines) and 3 columns (heading `text-sm font-medium`, 4 muted links each, `gap-3`, columns `gap-16`). Bottom: `border-t pt-6`, copyright `text-xs text-muted-foreground` left, status badge (success) right. Mobile: columns as a 2-col grid.

**Logo** – Placeholder (22px mark + wordmark). Replace with the real SVG.

### Dev elements

**Code Block** – `rounded-lg border bg-code-background shadow-xs overflow-hidden`. Header `flex items-center justify-between border-b px-4 py-1.5`: file name `font-mono text-code-sm text-muted-foreground` + Copy Button. Body `p-4 font-mono text-code overflow-x-auto`. Syntax theme (shiki, custom): keywords `muted-foreground`, strings `brand`, comments `muted-foreground italic`, everything else `foreground`. No colorful themes.

**Terminal** – Same surface as the Code Block. Header: three neutral dots (`size-2.5 rounded-full bg-border-strong`, `gap-1.5`) + title centered `text-code-sm text-muted-foreground`. Prompt `$` and progress text `muted-foreground`, success `✓` in `success`, URLs in `link`. No macOS traffic-light colors.

**Copy Button** – `size-7 rounded-sm text-muted-foreground hover:bg-accent hover:text-foreground`. Icon `Copy`, after clicking `Check` in `text-success` for 2s. `aria-label="Copy code"`.

**Tabs / Tab** – Line tabs: list `flex gap-4 border-b`, trigger `pb-2 text-label-sm font-medium text-muted-foreground hover:text-foreground`, active `text-foreground` + 2px `foreground` underline (`after:` pseudo element or `border-b-2 -mb-px`). Typical use: npm / pnpm / yarn / bun above a code block.

### Marketing

**Feature Card** – `rounded-lg border bg-card p-6 shadow-xs`. Icon in a `size-9 rounded-md border bg-background` box (icon `size-4`, `text-foreground`; at most one highlighted card uses `text-brand`), title `text-h4 mt-4`, text `text-sm text-muted-foreground mt-2`. Hover: `hover:border-border-strong` only. Optional "Learn more" link at the bottom.

**Pricing Card** – `rounded-lg border bg-card p-8`. Plan name `text-sm font-medium`, price `text-h1` + "/month" `text-sm text-muted-foreground`, description, button (full width; **only the highlighted plan** gets Primary, the rest Secondary), feature list `text-sm` with `Check` icons (`text-muted-foreground`; `text-brand` in the highlighted plan). Highlighted plan: `border-foreground` (not blue!) + badge "Popular" (brand) + `shadow-sm`.

**Testimonial** – `rounded-lg border bg-card p-6`. Quote `text-base text-foreground` (no quotation-mark icons), below it an avatar `size-8 rounded-full` + name `text-sm font-medium` + role `text-sm text-muted-foreground`. Grid of 3 or a masonry layout.

**Logo Wall** – Eyebrow "Trusted by teams at" (`text-eyebrow font-mono text-muted-foreground`, centered), logos in grayscale `opacity-60 hover:opacity-100 transition-opacity`, height 24–28px, grid `grid-cols-3 md:grid-cols-6 gap-8`, optionally separated by `border-y`.

**FAQ Item / FAQ Accordion** – shadcn `Accordion type="single" collapsible`. Item `border-b`, trigger `py-5 text-base font-medium text-left hover:no-underline`, icon `Plus` → rotates 45° (`duration-200`), content `pb-5 text-sm text-muted-foreground max-w-2xl`. Section layout: headline left, list right on lg (`grid lg:grid-cols-[1fr_2fr]`).

### Feedback

**Toast** – [sonner](https://sonner.emilkowal.ski) via shadcn (`npx shadcn@latest add sonner`), `<Toaster />` once in the root layout. Figma: component set *Toast* (`Type` = Default / Success / Error / Warning; booleans *Description*, *Action*, *Close*).
- Surface `rounded-lg border bg-popover text-popover-foreground p-4 shadow-md`, sonner's default width (356px). Icon left, text column, close button top right.
- Icon (not on Default): `size-5 rounded-full bg-{role}-subtle text-{role}` with lucide `Check` (success) / `X` (error) at `size-3`, or a `!` (`text-xs font-medium`) for warning. No `info` type, no `richColors`.
- Title `text-sm font-medium`, description `text-sm text-muted-foreground` (optional). Action: `outline` `sm` button **below** the description (`mt-2`), never beside the title. Close: `X` `size-3.5 text-muted-foreground`.
- Touch: on coarse pointers the action and the close button grow to the 40px minimum of §9 (`pointer-coarse:h-10`, `pointer-coarse:size-10`); the icons keep their size.
- Behaviour: `position="bottom-right"` (sonner goes full width at the bottom on small screens by itself), max. 3 visible, 4s duration, errors 8s.
- Copy: the title states the result ("Payment received", not "Success!"); amounts and details go into the description.
- Money: `CHF 10.–` for whole francs, otherwise `CHF 10.50`. Format with `Intl.NumberFormat('de-CH', { style: 'currency', currency: 'CHF' })` and replace a trailing `.00` with `.–`.
- Not for form validation (inline error on the field) and not for destructive confirmations (use a dialog).

```ts
toast.success('Zahlung erfasst', { description: 'CHF 10.– · Visa •••• 4242' })
toast.error('Zahlung fehlgeschlagen', {
  description: 'Die Karte wurde abgelehnt.',
  duration: 8000,
  action: { label: 'Erneut versuchen', onClick: retry },
})
```

Reference `components/ui/sonner.tsx` (replaces the shadcn default; verify visually in light and dark):

```tsx
'use client'
import { Check, X } from 'lucide-react'
import { useTheme } from 'next-themes'
import { Toaster as Sonner, type ToasterProps } from 'sonner'

const dot = 'flex size-5 items-center justify-center rounded-full'
const icons = {
  success: <span className={`${dot} bg-success-subtle text-success`}><Check className="size-3" strokeWidth={2} /></span>,
  error: <span className={`${dot} bg-destructive-subtle text-destructive`}><X className="size-3" strokeWidth={2} /></span>,
  warning: <span className={`${dot} bg-warning-subtle text-warning text-xs font-medium`}>!</span>,
  close: <X className="size-3.5" />,
}

export function Toaster(props: ToasterProps) {
  const { theme = 'system' } = useTheme()
  return (
    <Sonner
      theme={theme as ToasterProps['theme']}
      position="bottom-right"
      visibleToasts={3}
      duration={4000}
      closeButton
      icons={icons}
      toastOptions={{
        unstyled: true,
        classNames: {
          // grid: icon | text; the action sits in the text column below the description
          toast: 'relative grid w-full grid-cols-[auto_1fr] items-start rounded-lg border bg-popover p-4 pr-10 font-sans text-popover-foreground shadow-md',
          icon: 'row-span-2 mr-3',
          content: 'col-start-2 flex flex-col gap-0.5',
          title: 'text-sm font-medium',
          description: 'text-sm text-muted-foreground',
          actionButton: 'col-start-2 mt-2 inline-flex h-8 items-center justify-self-start rounded-full border bg-background px-3 text-label-sm font-medium hover:border-border-strong hover:bg-accent pointer-coarse:h-10 pointer-coarse:px-4',
          closeButton: 'absolute right-3 top-3 flex size-5 items-center justify-center rounded-sm text-muted-foreground hover:bg-accent hover:text-foreground pointer-coarse:right-0.5 pointer-coarse:top-0.5 pointer-coarse:size-10',
        },
      }}
      {...props}
    />
  )
}
```

---

## 8. Landing page patterns

Recommended order: Announcement Bar → Navbar → Hero → Logo Wall → Features (3–6 cards) → Code/product section (tabs + code block) → Testimonials → Pricing → FAQ → final CTA → Footer.

**Hero:** centered, `pt-24 md:pt-32 pb-section`. Order: badge or announcement pill (`rounded-full border px-3 py-1 text-sm` + link) → headline `text-display-*` → subline `text-lg text-muted-foreground max-w-2xl mt-6` → buttons `mt-10 flex gap-3` (Primary + Secondary) → terminal or product screenshot `mt-16` (`rounded-xl border shadow-sm`). Background: `bg-grid` with `[mask-image:radial-gradient(ellipse_at_top,black,transparent_70%)]`.

**Section header:** eyebrow (mono, brand) → `text-h2 md:text-h1` → `text-lg text-muted-foreground`. Left-aligned or centered, but consistent across the whole page.

**Final CTA:** headline + one Primary button + Secondary, on `bg-grid` or with a `border-t`. No colored band.

---

## 9. Accessibility

- Contrast (WCAG 2.2 AA, both modes): every text token is ≥ 4.5:1 on every surface it sits on (`background`, `card`, `muted`/`secondary`/`accent`, its `-subtle`); input outlines and the focus ring ≥ 3:1. Don't lighten text with `opacity`.
- Every interactive element has a visible focus ring (section 6). Icon-only buttons need `aria-label`.
- Minimum touch target on mobile: 40px (`h-10`); use `sm` buttons only on desktop/in the navbar.
- Use semantic HTML: `<header>`, `<nav>`, `<main>`, `<section aria-labelledby>`, `<footer>`. One `<h1>` per page (the hero).

---

## 10. Do / Don't (quick check before every PR)

| ✅ Do | ❌ Don't |
|---|---|
| `bg-primary` for the main CTA | Blue primary buttons, several primaries side by side |
| `text-muted-foreground` for supporting text | `text-gray-500`, `opacity-70` on text |
| `border` + `shadow-xs` on cards | Large, soft drop shadows, glow, glassmorphism |
| `rounded-full` buttons, `rounded-lg` cards | Mixed radii, `rounded-2xl` on cards |
| `font-medium` + negative tracking for headlines | `font-bold`, all-caps headlines |
| `py-section` between sections | Arbitrary `py-[120px]` |
| Lucide `strokeWidth={1.5}` | Other icon sets, filled icons, emoji |
| `bg-grid`, code blocks as visuals | Gradient blobs, stock 3D illustrations |
| Test light **and** dark | Light-only tokens or `dark:` overrides with hex values |
| App: the whole row is one tap target, its actions live in the Sheet it opens | Pencil and trash icon buttons in every row |
| App: the Primary in a sticky Sheet footer (`pb-safe-4`) | A submit that scrolls away or ends up under the keyboard |
| App: a sign or a word next to every status color ("−", "CHF 120.– over") | Meaning by color alone, a red bar without text |
| App: amounts `tabular-nums`, right-aligned, `text-foreground` | Muted or proportional figures, a currency code on every row |
| App: `backdrop:bg-overlay` and `ease-sheet` for the Sheet only | Custom scrims, slide or scale animation anywhere else |

---

## 11. Notes on the Figma file

- **Plan limits (Figma Starter):** one mode per variable collection, so light values live in *Color / Light* (bound in components) and dark values in *Color / Dark* (same names, reference only). Max 3 pages, so component groups are sections on the *Components* page. After upgrading to Professional, *Color / Dark* can be merged into *Color / Light* as a real "Dark" mode.
- Collections: *Primitives* (hidden from pickers), *Color / Light*, *Color / Dark*, *Spacing* (incl. `layout/*`), *Radius*. Text styles: Display, Heading, Body, Label, Mono. Effect styles: Shadow/XS, SM, MD, Focus/Ring.
- If something differs between Figma and this file, **globals.css + DESIGN.md win in code**. Report the difference so Figma can be updated.

**Node IDs** (for `get_design_context` / `get_screenshot`, one node at a time):

| Component | Node |
|---|---|
| Foundations (page) | [4:2](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=4-2) |
| Button | [6:138](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=6-138) |
| Icon Button | [6:187](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=6-187) |
| Link | [7:100](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=7-100) |
| Badge | [7:113](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=7-113) |
| Input | [7:139](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=7-139) |
| Copy Button | [8:100](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=8-100) |
| Tabs / Tab | [8:108](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=8-108) |
| Code Block | [8:117](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=8-117) |
| Terminal | [8:126](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=8-126) |
| Logo | [9:101](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=9-101) |
| Announcement Bar | [9:104](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=9-104) |
| Navbar | [9:166](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=9-166) |
| Footer | [9:167](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=9-167) |
| Feature Card | [11:183](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=11-183) |
| Pricing Card | [11:250](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=11-250) |
| Testimonial | [11:253](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=11-253) |
| Logo Wall | [11:263](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=11-263) |
| FAQ Item | [11:301](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=11-301) |
| FAQ Accordion | [11:302](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=11-302) |
| Toast | [11:397](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=11-397) |
| App (section, §12) | [17:1684](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-1684) |
| Example: Payments (mobile) | [17:1389](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-1389) |
| Example: Add payment sheet (mobile) | [17:1599](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-1599) |
| App header | [17:853](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-853) |
| Tab bar | [17:835](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-835) |
| Tab bar item | [17:787](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-787) |
| Rail | [17:1084](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-1084) |
| Rail item | [17:1018](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-1018) |
| Page header | [17:1003](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-1003) |
| Stat tile | [17:878](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-878) |
| Summary block | [17:901](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-901) |
| List | [17:495](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-495) |
| List row | [17:426](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-426) |
| Group header | [17:429](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-429) |
| Timeline | [17:629](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-629) |
| Day header (Timeline) | [17:507](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-507) |
| Sheet (bottom sheet) | [17:652](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-652) |
| Sheet (centered) | [18:900](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=18-900) |
| Alert dialog | [17:699](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-699) |
| Segmented control | [17:772](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-772) |
| Segment | [17:765](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-765) |
| Period stepper | [17:717](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-717) |
| Chip | [17:760](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-760) |
| Amount input | [17:926](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-926) |
| Select | [17:967](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-967) |
| Inline form status | [17:974](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-974) |
| Meter | [17:872](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-872) |
| Empty state | [17:941](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-941) |
| Skeleton | [17:944](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-944) |
| Skeleton / Rows | [17:963](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-963) |
| Data table | [17:1166](https://www.figma.com/design/bT57WjgcDOi6f3tm9RcY9Q?node-id=17-1166) |

The components of §12 (App UI patterns) live in the section *App* on the *Components* page, with two composed 360px examples at its top. The Sheet is two components: the bottom sheet (below `sm`) and *Sheet (centered)* (from `sm`, size `md`). The Switch is not drawn yet. The lucide icons the app components use sit in the same section (*Icons (app)*). The caption role of §12 is the text style *Label/XS* (Inter 500, 12/16).

**Known drift:** none as of v1.4.0. The WCAG fixes of v1.1.0 and `overlay` are in the Figma variables now. Three grays have no Tailwind step, so they are their own primitives in Figma: `neutral/450` (#8A8A8A, light `input`), `neutral/550` (#6B6B6B, light `muted-foreground`) and `neutral/575` (#666666, dark `input`). `tabular-nums` is not set in Figma (amounts there use proportional figures).

---

## 12. App UI patterns

Sections 1–11 describe a landing page. This section is the contract for product UI: screens people open every day to enter and read data (reference consumer: a budgeting PWA). §1–§6 and §9 apply unchanged. Where an app needs a different value than §5 or §8, it is stated here. Groups marked *(spec, Figma pending)* are not, or not completely, in the Figma file yet.

### Principles for app UI

1. **Dense, not crowded.** Rows are `min-h-14 px-4`, cards `p-4`, blocks on a page sit `gap-6` apart, the page itself is `px-4 py-6 md:px-8 md:py-8`. `py-section` (§5) is for landing pages only.
2. **Numbers are the content.** Amounts are `tabular-nums text-foreground` and right-aligned in rows and tables. Currency codes, units and labels are `text-muted-foreground`. A label is never louder than the number it labels.
3. **One primary per screen, within thumb reach.** On mobile the main action lives in the Tab bar's center slot or in a Sheet's sticky footer, never in a top corner.
4. **A row is one tap target.** The whole row is the button or link. It opens a Sheet that shows the entry and holds its secondary actions (edit, duplicate, delete). No rows of small icon buttons.
5. **Never color alone.** A status color always comes with a sign or a word: `−`, `+`, "over", "82%".
6. **Fewest taps for the daily task.** The most frequent action opens in one tap from every screen, with defaults filled in (today, the last used account) and recent values offered as Chips.

**App type mapping** – the §4 styles in their app roles. Use no other sizes.

| Role | Utilities |
|---|---|
| Page title (`<h1>`) | `text-h3 text-balance sm:text-h2` |
| Section title (`<h2>`) | `text-h4` |
| Caption: field, tile and column labels | `text-xs font-medium text-muted-foreground` |
| Group header | `font-mono text-eyebrow uppercase text-muted-foreground` |
| Row title · row meta | `text-sm font-medium` · `text-sm text-muted-foreground` |
| Figures: hero · tile · row | `text-h2 sm:text-h1` · `text-h3` · `text-sm`, all `tabular-nums` |

### App shell

Skeleton: `flex min-h-dvh flex-col md:flex-row`. Below `md`: App header, `<main class="min-w-0 flex-1">`, Tab bar. From `md`: Rail, `<main>`. Content column: `mx-auto w-full max-w-3xl` for lists and forms, `max-w-site` for tables and dashboards.

**App header** – Below `md` only. Same surface as the Navbar: `sticky top-0 z-40 flex h-14 items-center justify-between gap-3 border-b border-border bg-background/80 px-4 backdrop-blur md:hidden`.
- Left: the page title as the page's `<h1>`, `truncate text-h4`. On a sub-page a ghost icon button `ChevronLeft` (`aria-label="Back to …"`) comes first.
- Right: the Period stepper, or at most one ghost icon button.
- No logo and no account actions here. The brand lives in the Rail, account and settings on their own destination.

**Tab bar** – Below `md` only. `<nav aria-label="Main">`, the Navbar surface turned upside down: `sticky bottom-0 z-40 flex border-t border-border bg-background/80 pb-safe backdrop-blur md:hidden`. No shadow, no floating capsule, no `backdrop-saturate`.
- At most 5 slots. Slot: `flex h-14 min-w-0 flex-1 basis-0 flex-col items-center justify-center gap-0.5 text-xs text-muted-foreground transition-colors duration-150 ease-out hover:text-foreground`, icon `size-5`, label `max-w-full truncate` (one word).
- Selected: `font-medium text-foreground` plus `aria-current="page"`. No pill, no blue.
- The center slot may hold the screen's primary action instead of a destination: a `size-12 rounded-full bg-primary text-primary-foreground hover:bg-primary-hover` button with `Plus` (`size-5`) and an `aria-label` that names the action ("Add payment"). It sits inside the bar, not raised above it, and opens a Sheet. While it is there, pages show no second primary.
- It reserves its own space (`sticky`, not `fixed`), so content never hides behind it. It hides while the on-screen keyboard is open. Toasts must clear it: offset the `<Toaster />` by the bar height plus the safe area in the project's stylesheet.

**Rail** – From `md`. `sticky top-0 hidden h-dvh w-56 shrink-0 flex-col gap-1 border-r border-border p-3 md:flex`.
- Top: Logo in a `flex h-10 items-center px-3` row, then, if the Tab bar has a center action, the same action as a full-width Primary button with its label ("Add payment").
- Item: `flex h-10 items-center gap-3 rounded-md px-3 text-sm text-muted-foreground transition-colors duration-150 ease-out hover:bg-accent hover:text-foreground`, icon `size-4`. Selected: `bg-secondary font-medium text-foreground` plus `aria-current="page"`.
- Bottom (`mt-auto`): account, settings, theme switch.
- Same destinations in the same order as the Tab bar.

### Page header

**Page header** – `flex flex-wrap items-end justify-between gap-x-4 gap-y-3`.
- Left: optional eyebrow (`font-mono text-eyebrow uppercase text-brand`), then the title `mt-1 text-h3 text-balance sm:text-h2`. This is the title scale for apps. `text-h2 md:text-h1` (§4) is for landing sections.
- Right: trailing controls in `flex flex-wrap items-center gap-2`: Period stepper, Segmented control, at most one `outline` button.
- Inside the app shell below `md` the App header already shows the title and the stepper, so the title block is `hidden md:block` and only the remaining controls render. Exactly one `<h1>` is in the accessibility tree at any width.

### Stat tile and Summary block

**Stat tile** – One figure with its label. `rounded-lg border border-border bg-card p-4 shadow-xs`.
- Label: caption (`text-xs font-medium text-muted-foreground`). Value: `mt-1 text-h3 tabular-nums`, currency code or unit in `text-muted-foreground`.
- Optional delta line: `mt-1 text-sm text-muted-foreground`, always sign plus words ("+CHF 120.– vs. November"). Only the figure may take a money color (see Money and status color).
- Markup: a `<dl>` with one `<div>` per tile (`<dt>` label, `<dd>` value). Grid: `grid grid-cols-2 gap-3 lg:grid-cols-4`. At most four tiles in a row. Not interactive unless the whole tile is one link (`hover:border-border-strong`).

**Summary block** – The answer to the screen's main question, once per screen, above everything else. `rounded-lg border border-border bg-card p-4 shadow-xs sm:p-6`.
- One hero figure: caption label, then `mt-1 flex items-baseline gap-2 text-h2 tabular-nums sm:text-h1` with the currency code as `text-h4 text-muted-foreground`.
- Optional Meter with its value text, `mt-4`.
- Up to three secondary figures in a `<dl>`: `mt-6 grid grid-cols-3 divide-x divide-border border-t border-border pt-4`, each cell `flex flex-col justify-between px-2 first:pl-0 last:pr-0 sm:px-4` with a caption `<dt>` and `mt-1 text-sm font-medium tabular-nums` as `<dd>`. Below `sm` the narrow padding makes room for a six-digit amount in a third of 360px, and `justify-between` keeps the figures on one line when a label wraps.
- Never two hero figures. A fourth secondary figure belongs in Stat tiles below.

### List

**List** – `<ul class="divide-y divide-border overflow-hidden rounded-lg border border-border bg-card shadow-xs">`, one `<li>` per row.

**List row** – The `<li>` contains exactly one `<button type="button">` or `<a>`: `flex min-h-14 w-full items-center gap-3 px-4 py-2 text-left transition-colors duration-150 ease-out hover:bg-accent focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-inset focus-visible:ring-ring` (the ring is inset because the card clips an outer one).
- Leading (optional): icon box `flex size-9 shrink-0 items-center justify-center rounded-md border border-border bg-background` with a `size-4` icon, or an avatar `size-9 rounded-full`.
- Text (`min-w-0 flex-1`): title `truncate text-sm font-medium`, meta `truncate text-sm text-muted-foreground`. One line each, parts of the meta joined with " · ". At most one neutral Badge or one `size-4` status icon (`text-muted-foreground`, with a text alternative) after the title.
- Trailing (`shrink-0`): the amount, `text-sm tabular-nums`, right-aligned. A `ChevronRight` (`size-4 text-muted-foreground`) only if the row navigates to another page. Rows that open a Sheet show none.
- The row's accessible name is its text in reading order (title, meta, amount). Selected row in a master–detail layout: `bg-secondary`.
- Edit, duplicate and delete live in the Sheet the row opens. Swipe actions are not specified.

**Group header** – Sits outside the card on the page surface (`overflow-hidden` on a card would break `sticky`): `sticky top-14 z-10 flex items-baseline justify-between gap-3 bg-background px-4 py-2 font-mono text-eyebrow uppercase text-muted-foreground md:top-0` (`top-14` is the App header's height).
- Trailing group sum: `tracking-normal tabular-nums text-foreground`, prefixed with a `sr-only` word ("Total ").
- Structure: `<section aria-labelledby>` containing an `<h3>` (the group header) and the `<ul>`. Groups sit `gap-6` apart.

### Timeline

**Timeline** – The List variant for dated entries, newest day first. The rail replaces the card, and the day header replaces a date column in every row.

```html
<section aria-labelledby="payments-title">
  <h2 id="payments-title" class="sr-only">Payments in December 2026</h2>
  <ol class="ml-1 border-l border-border">                             <!-- the rail -->
    <li class="pb-6 pl-2 last:pb-0">                                   <!-- one day -->
      <h3 class="sticky top-14 z-10 flex items-baseline justify-between gap-3 bg-background px-3 py-2 font-mono text-eyebrow uppercase text-brand md:top-0">
        <span aria-hidden="true" class="absolute -left-3 top-3 size-2 rounded-full bg-foreground ring-4 ring-background"></span>
        <time datetime="2026-12-15">Today · Tue 15 Dec</time>
        <span class="tracking-normal tabular-nums text-foreground"><span class="sr-only">Net </span>−84.50</span>
      </h3>
      <ul class="divide-y divide-border">
        <li><!-- List row with px-3 --></li>
      </ul>
    </li>
  </ol>
</section>
```

- Rail: the `<ol>`'s 1px `border-l border-border`. Dot: `size-2 rounded-full`, `bg-border-strong` for a past day, `bg-foreground` for today, `ring-4 ring-background` so the line pauses around it. Rail and dot are decoration. The header text carries the meaning.
- Day header: Mono/Eyebrow in `text-muted-foreground`, weekday, day and month ("Tue 15 Dec"). The year is added only when the list spans several years. Today's header is `text-brand` and starts with the word "Today". Trailing: the day's net in mono, `text-foreground`, with its sign, never colored.
- Rows: the List row with `px-3` (aligned with the header) and no date. Dividers between rows of a day, none between days.
- 360px: rail, dot and indent take 13px, so a row keeps room for icon box, truncating text and an amount. Nothing wraps, nothing scrolls sideways.
- Empty day: not rendered. No header without rows, no "No entries" line. The rail simply connects the days that have entries.
- Empty period: the Empty state replaces the whole timeline, without a rail. If a filter caused it, the sentence names the filter and the action is "Clear filter".
- Loading: a Skeleton of two day headers with three rows each.
- Screen readers: headings and lists as in the markup. A labelled `<section>`, an `<ol>` of days, per day an `<h3>` with a `<time datetime>` and a `<ul>` of rows. No `<div>` rows, no `role="row"`.

### Sheet and Alert dialog

**Sheet** – Every create, edit and detail view that does not need its own page. One native `<dialog>` opened with `showModal()` (focus trap, `Escape` and an inert page come for free), `aria-labelledby` its title. Scrim: `backdrop:bg-overlay`.
- Below `sm`, a bottom sheet: full width, `flex-col rounded-t-xl border-t border-border bg-popover text-popover-foreground`, no shadow. It hugs its content up to the visible viewport minus `2.5rem`, so a strip of the page stays visible, and it sits on top of the on-screen keyboard.
- From `sm`, a centered dialog: `sm:rounded-lg sm:border sm:shadow-md`, at least `2rem` away from every viewport edge. Sizes: `sm` = `sm:max-w-sm` (confirmations), `md` = `sm:max-w-lg` (forms, the default), `lg` = `sm:max-w-3xl` (grids).
- Header: `relative flex h-14 shrink-0 touch-none items-center justify-between border-b border-border px-2 select-none`.
  - Grabber, below `sm` only: `absolute inset-x-0 top-1.5 mx-auto h-1 w-9 rounded-full bg-border-strong sm:hidden`, `aria-hidden`.
  - Leading: a ghost text button `h-10 rounded-full px-3 text-sm font-medium text-muted-foreground transition-colors duration-150 ease-out hover:bg-accent hover:text-foreground`. It reads "Cancel" while the sheet holds input that closing would lose, and "Done" when nothing is pending (read-only content, or every change is already saved).
  - Title: an `<h2>`, `pointer-events-none absolute inset-x-20 truncate text-center text-sm font-medium`.
  - Trailing: empty, or one ghost action (for example a destructive "Delete").
- Body: `min-h-0 flex-1 overflow-y-auto overscroll-contain p-4`.
- **Sticky footer:** `shrink-0 border-t border-border px-4 pt-4 pb-safe-4`, outside the scrolling body, holding the sheet's one Primary (`lg`, `w-full`, from `sm` on `sm:ml-auto sm:w-auto`). The submit never scrolls away and stays above the keyboard. Inline form status sits directly above the button. A read-only sheet has no footer.
- Opening: focus goes to the first field, or to the field whose value the user tapped to open the sheet. Focus after the slide-in has finished (a keyboard opening on a moving sheet jitters on iOS). A sheet without fields keeps the native default.
- Closing: the leading button, `Escape`, a tap on the scrim, or below `sm` a drag down on the header (past a third of the height, or a flick). All four run the same **dirty guard**: if input would be lost, an Alert dialog asks "Discard changes?" ("Discard" / "Keep editing"). A clean sheet closes at once.
- Focus returns to the element that opened the sheet. If that element is gone (its row was deleted), focus moves to the next row or the list's heading.
- Sheets do not stack. A deeper step replaces the content in place: the title changes and the leading button becomes "Back". The only layer allowed above a sheet is an Alert dialog.
- No toast over an open sheet (the dialog covers it). Confirm inline, and fire a toast that is still due (Undo after a delete) once the sheet has closed.
- The page behind does not scroll while a sheet is open.
- Motion (the one transform this system allows, §6): slide in `duration-300 ease-sheet`, slide out `duration-200 ease-out`, scrim fade `duration-200 ease-out`. From `sm` the dialog only fades, `duration-200 ease-out`.

Reference for the project's stylesheet (`@starting-style` and the exit transition of a `<dialog>` need real CSS). The surface classes above go on the element, without a `flex` class: `display` comes from `[open]`. Keep it in `@layer components`, so the size utilities win:

```css
@layer components {
dialog.sheet {
  position: fixed;
  inset: auto 0 0;                    /* lift `bottom` by the keyboard height from window.visualViewport */
  margin: 0;
  padding: 0;
  width: 100%;
  max-width: 100%;
  max-height: calc(100dvh - 2.5rem);
  translate: 0 100%;
  transition:                         /* closing: 200ms ease-out */
    translate 200ms var(--ease-out),
    opacity 200ms var(--ease-out),
    overlay 200ms allow-discrete,
    display 200ms allow-discrete;
}
dialog.sheet[open] {
  display: flex;
  translate: 0 0;
  transition-duration: 300ms;         /* opening: 300ms ease-sheet */
  transition-timing-function: var(--ease-sheet);
}
dialog.sheet::backdrop {
  background: var(--overlay);
  opacity: 0;
  transition: opacity 200ms var(--ease-out), overlay 200ms allow-discrete, display 200ms allow-discrete;
}
dialog.sheet[open]::backdrop { opacity: 1; }
@starting-style {
  dialog.sheet[open] { translate: 0 100%; }
  dialog.sheet[open]::backdrop { opacity: 0; }
}
html:has(dialog.sheet[open]) { overflow: hidden; }

@media (width >= 40rem) {             /* sm: centered, fades, no slide */
  dialog.sheet {
    inset: 0;
    margin: auto;
    max-height: calc(100dvh - 4rem);
    translate: none;
    opacity: 0;
  }
  dialog.sheet[open] {
    translate: none;
    opacity: 1;
    transition-duration: 200ms;
    transition-timing-function: var(--ease-out);
  }
  @starting-style {
    dialog.sheet[open] { translate: none; opacity: 0; }
  }
}
}
```

**Alert dialog** – Confirms what cannot be undone. A Sheet of size `sm` with `role="alertdialog"`, `aria-labelledby` and `aria-describedby`. No header bar, no grabber, no drag.
- Body `p-6`: the title `text-h4 text-balance`, a question that names the object ("Delete payment?"), then one sentence `mt-2 text-sm text-pretty text-muted-foreground` that states the consequence and identifies the object ("CHF 12.50 · Groceries will be removed for good.").
- Actions: `mt-6 flex flex-col-reverse gap-2 sm:flex-row sm:justify-end`, DOM order Cancel, then the action. Below `sm` both are `w-full` and stacked, the action on top and Cancel nearest the thumb. From `sm` they are right-aligned.
- Cancel: `ghost`, always present, receives the initial focus. `Escape` and a tap on the scrim mean Cancel.
- The action is named by its verb and object ("Delete payment", never "OK" or "Yes"). Destructive: `outline` with the destructive text style (see Buttons in apps). Anything else: Primary. While it runs, the label changes ("Deleting…") and both buttons are disabled.
- Where an Undo toast is possible, prefer it to asking. Ask only when there is no undo, or no place for a toast (inside a Sheet).

### Segmented control, Period stepper, Chip

**Segmented control** – Two to four views of the same content. Container: `inline-flex gap-0.5 rounded-full border border-border bg-background p-0.5` (full width below `sm` if needed: `flex w-full`, segments `flex-1`).
- Segment: `inline-flex h-8 items-center justify-center rounded-full px-3 text-label-sm font-medium text-muted-foreground transition-colors duration-150 ease-out hover:text-foreground pointer-coarse:h-10 pointer-coarse:px-4`. Selected: `bg-secondary text-foreground`. All segments keep `font-medium`, so widths do not jump.
- Three segments across the full width of a phone: `px-2 whitespace-nowrap` instead of `px-3 pointer-coarse:px-4`. `flex-1` sets the width there, the padding is only the minimum around the label. The touch height (`pointer-coarse:h-10`) stays.
- Semantics follow what it does. If the choice is in the URL: a `<nav aria-label>` of links, the selected one with `aria-current="page"`. If it switches state in place: `role="radiogroup"` with an `aria-label`, segments `role="radio"` with `aria-checked`, a roving `tabindex`, arrow keys move and select.
- Two states of one thing (on/off) are a Switch (see Form additions), not a segmented control.

**Period stepper** – `<nav aria-label="Month" class="inline-flex items-center gap-1">`: previous, label, next.
- Arrows: ghost icon buttons `inline-flex size-10 items-center justify-center rounded-full text-muted-foreground transition-colors duration-150 ease-out hover:bg-accent hover:text-foreground` with `ChevronLeft` / `ChevronRight`. The `aria-label` names the unit ("Previous month"). Links when the period is in the URL.
- Label: `min-w-20 text-center text-sm font-medium tabular-nums` ("Dec 2026"). The fixed minimum keeps the arrows in place between "May" and "Sept". Add `aria-live="polite"` if it changes without a navigation.
- Away from the current period, offer the way back as a Chip ("This month") among the page's controls, not as a hidden tap on the label.

**Chip** – A one-tap choice: shortcuts that fill a field (Today, Yesterday, the three most recent categories) and quick filters. `inline-flex h-8 items-center gap-1.5 rounded-full border border-border bg-background px-3 text-label-sm font-medium text-muted-foreground transition-colors duration-150 ease-out hover:border-border-strong hover:text-foreground pointer-coarse:h-10 pointer-coarse:px-4`.
- Selected: `border-foreground text-foreground`. The dark hairline is the cue, as on the highlighted Pricing Card. No fill, no blue.
- Row: `flex flex-wrap gap-2`, at most five chips, labels of one or two words, optional leading icon `size-4`.
- Semantics: a `<button type="button">` with `aria-pressed` that reflects whether the field currently holds that value. A single-choice filter set uses the radio semantics of the Segmented control.
- **As a link**, for one case only: the way back to the default view when the state is in the URL ("This month" beside the Period stepper). An `<a>` with the unselected recipe, without `aria-pressed` and never selected: it is not rendered while the default view is showing.
- A Chip is not a Badge (status, not interactive) and, apart from that link, not navigation.

### Form additions

**Amount input** – The hero field of an entry Sheet, first in the body.
- Wrapper: `flex flex-col items-center gap-1 py-4`. Label: caption, or `sr-only` if the sheet title already says it.
- Field row: `flex w-full items-baseline justify-center gap-2`. Currency prefix: `text-h4 text-muted-foreground`, `aria-hidden` (the label names the currency).
- Input: `field-sizing-content max-w-full min-w-16 rounded-sm bg-transparent text-center text-h2 tabular-nums text-foreground caret-brand placeholder:text-muted-foreground` plus the focus ring of §6, with `inputmode="decimal"`, `autocomplete="off"`, placeholder `0.00`. No border and no shadow: it is the one field without an outline. Where `field-sizing` is unsupported the input fills the row.
- Result line: `min-h-5 text-sm tabular-nums text-muted-foreground`, `aria-live="polite"`, referenced by the input's `aria-describedby`. It shows the total while the value is an expression (`69.90+12+5` gives "= CHF 86.90") and is empty otherwise. It keeps its height so the sheet does not jump.
- Invalid: the result line turns `text-destructive` and says what to type ("Enter an amount, for example 12.50"), the input gets `aria-invalid="true"`.
- The decimal keypad has no operators. If expressions are supported, put a ghost icon button `Plus` (`aria-label="Add another amount"`) at the end of the field row that appends `+`.

**Select** – The native `<select>` with the Input recipe (§7) plus `appearance-none pr-9`, in a `relative` wrapper with a trailing `ChevronDown`: `pointer-events-none absolute inset-y-0 right-3 my-auto size-4 text-muted-foreground`, `aria-hidden`. Always the chevron: without it a select looks like a text field. Up to four options are better as a Segmented control or Chips.

**Switch** *(spec, Figma pending)* – One setting that is on or off and takes effect at once, without a submit. A yes/no value that a form saves later is a checkbox.
- Row: in a List, the `<li>` holds one `<label>`, so the whole row is the tap target: `flex min-h-14 cursor-pointer items-center gap-3 px-4 py-2 text-sm font-medium transition-colors duration-150 ease-out hover:bg-accent`. The text (`min-w-0 flex-1`) names the setting, not the action, and stays the same in both states ("Dark mode", not "Turn on dark mode").
- Control, trailing: `<input type="checkbox" role="switch">` with `relative h-6 w-10 shrink-0 cursor-pointer appearance-none rounded-full bg-input transition-colors duration-150 ease-out before:absolute before:top-0.5 before:left-0.5 before:size-5 before:rounded-full before:bg-background checked:bg-primary checked:before:left-4.5` plus the focus ring of §6 and `disabled:pointer-events-none disabled:opacity-50`. The position of the thumb carries the state, so no "On"/"Off" text and no blue or green. The thumb changes sides without sliding (§6: no transform).
- Theme toggle: the one switch that may show its state as an icon instead (sun / moon), because the whole page shows it too. A `<button type="button" aria-pressed>` with `aria-label="Dark mode"`, in the row's leading icon box (`size-9 rounded-md border border-border bg-background`), inside the same `<label>` row. In the Rail it stands alone as a ghost icon button.

**Inline form status** – The result of a submit, shown where the user is looking: beside the submit button on a page, directly above it in a Sheet footer.
- Pending: the button is disabled, carries `aria-busy="true"` and a label in progress ("Saving…"). No spinner.
- Error: `<p role="alert" class="text-sm text-destructive">`, one sentence that says what to do. The form keeps its values. Errors of a single field stay on the field (§7 › Input) and focus moves to the first invalid one.
- Success in a Sheet: the sheet closes and the changed row is the confirmation. Success on a page: `<p role="status" class="flex items-center gap-1.5 text-sm text-muted-foreground">` with a `Check` (`size-4 text-success`) and a word ("Saved"), removed after 2s.
- Never a toast for any of these (§7 › Feedback).

### Meter

**Meter** – Progress toward a limit (spent of budget). No chart library.
- Track: `h-1.5 w-full overflow-hidden rounded-full bg-secondary` (`bg-border` when it sits on a `secondary` or `muted` surface). Fill: `h-full rounded-full bg-foreground`, its width set inline as a percentage, the only inline style allowed. A width change may ease with `duration-200 ease-out`. Nothing else moves.
- `bg-brand` is for the one Meter in a Summary block. A list of meters stays monochrome.
- Always paired with a value text beside or below it: `text-sm tabular-nums text-muted-foreground` ("82%", "CHF 380.– left"). The bar alone states nothing, which is also why its low-contrast track is acceptable.
- Over 100%: the fill is full width and `bg-destructive`, and the value text says it in words in `text-destructive` ("CHF 120.– over"). Never the red bar alone.
- A11y: `role="meter"` with `aria-label` (what is measured), `aria-valuemin="0"`, `aria-valuemax="100"`, `aria-valuenow` capped at 100 and the real statement in `aria-valuetext` ("82% of budget used", "CHF 120.– over budget").

### Empty state and Skeleton

**Empty state** – Where a list, timeline or table would be. `flex flex-col items-center gap-3 rounded-lg border border-dashed border-border-strong bg-card px-6 py-10 text-center`.
- Icon box: `flex size-9 items-center justify-center rounded-md border border-border bg-background`, icon `size-4 text-muted-foreground`.
- One sentence: `max-w-xs text-sm text-pretty text-muted-foreground`, saying what will appear here ("No payments in December yet.").
- One action that fills it: an `outline` button, never a second Primary. No illustration, no headline.
- An error is not an empty state: say what failed in `text-sm text-destructive` and offer "Try again".

**Skeleton** – `rounded-sm bg-secondary motion-safe:animate-pulse` (a line of text `h-4`, a figure `h-8 w-32`). With reduced motion the bars stand still.
- Shapes mirror the final layout: same container, same row heights, three to five rows. Nothing shifts when the data arrives.
- The loading region gets `aria-busy="true"` and a `sr-only` "Loading…". The bars are `aria-hidden`.
- Only for content. The App header, Tab bar and Rail render at once. No spinner for page content.

### Data table

**Data table** – For a matrix (category × month). With three columns or fewer, use a List.
- Container: `overflow-x-auto rounded-lg border border-border bg-card shadow-xs`, its own scroll area with `role="region"`, an `aria-label` and `tabindex="0"`. The page never scrolls sideways.
- Table: `w-full border-separate border-spacing-0 text-sm` (collapsed borders do not travel with sticky cells) and a `<caption class="sr-only">`.
- Header cell (`<th scope="col">`): `h-10 border-b border-border px-3 text-left text-xs font-medium whitespace-nowrap text-muted-foreground`. Number columns: `text-right`.
- Body cell: `h-10 border-b border-border px-3 text-sm whitespace-nowrap text-foreground`. Numbers: `text-right tabular-nums`, column width at least `min-w-24`. Data is never the faintest thing on the page. Only a missing value is muted: `–` in `text-muted-foreground`. The last row has no bottom border.
- Sticky first column (`<th scope="row">`): `sticky left-0 z-10 max-w-40 truncate border-r border-border bg-card text-left font-medium`.
- Group row: the first row of a `<tbody>`, one `<th scope="rowgroup">` spanning all columns, `bg-muted px-3 py-1.5 text-left font-mono text-eyebrow uppercase text-muted-foreground`. The label inside it is a `sticky left-3 inline-block` span, so it stays in view while the table scrolls sideways.
- Total row: in `<tfoot>`, cells `border-t border-border-strong bg-card font-medium`, labelled "Total".
- Current period: `bg-secondary` on that column's header and cells. The header is also `text-foreground` and ends with a `sr-only` "(current)".
- A row that can be edited is one tap target: the row header holds the button and opens a Sheet. Then, and only then, rows get `hover:bg-accent`.

### Money and status color

- **Format.** The CHF rule of §7 › Toast (`CHF 10.–` for whole francs, otherwise `CHF 10.50`, formatted with `de-CH`) applies to every amount in running text: toasts, sentences, deltas, the hero figure. In a column (rows, tables, tiles side by side) every amount has two decimals so the decimal points line up, and the currency code appears once (caption, column header or group header), not on every row.
- **Sign.** Negative amounts use the minus sign `−` (U+2212), not a hyphen. Positive amounts get a `+` only where direction is the point (transactions, deltas). Do not rely on the glyph being read aloud: add a `sr-only` word where the sign matters.
- **Color.** `text-success` and `text-destructive` (with their `-subtle` surfaces) are for exactly three things: the sign of money, errors, and over budget. Always together with the sign or a word.
- Where money going out is the norm (a payment log), outflows stay `text-foreground` with their `−`. Only the exception takes a color: `text-success` for money in. `text-destructive` on an amount is for a negative result (balance, net, over budget). Neutral movements (savings, transfers) are never colored.
- **Domain statuses** (inactive, ended, reserve, computed, recurring) are not system statuses: use the neutral Badge (`bg-secondary text-secondary-foreground`) or the outline Badge, never `success`, `warning`, `destructive` or `brand`. At most one Badge per row.

### Buttons in apps

The variants are those of §7 › Button. This is when to use which in product UI.

- **Primary:** the one main action of the screen or of the open Sheet.
- **`outline`** (Figma Secondary): a secondary action that stands alone on a surface. Export, the Empty state's action, the destructive confirmation in an Alert dialog.
- **`ghost`** (no border): an action inside chrome that already has an edge. Sheet header (Cancel, Done), App header, Period stepper arrows, Cancel in an Alert dialog, "Show more" under a List.
- **Destructive text style:** add `text-destructive hover:bg-destructive-subtle` to `ghost` or `outline` (`outline` keeps `border-border`). No red border, no filled red button. The label is verb plus object ("Delete payment"). In a Sheet it sits in the header's trailing slot or at the end of the body, never beside the Primary in the footer.
- **Sizes:** default (`h-10`) in app content, `lg` (`h-12`) for the full-width Primary of a Sheet footer, `sm` (`h-8`) only together with `pointer-coarse:h-10`. Full-width buttons only in Sheet footers and in Alert dialogs below `sm`.
- **Icon buttons in rows are the exception.** Allowed only where the row itself is not a target (a line of an editable list inside a form): one, trailing, ghost, `size-10`, with an `aria-label` that names the object ("Remove Groceries").

### Not yet specified

Mini charts and sparklines, popover, combobox and calendar internals, checkbox, swipe actions on rows, and the top safe area under a translucent status bar. If a screen needs one of these, keep the project's existing implementation on the documented tokens and ask before adding a new pattern (RULES.md).
