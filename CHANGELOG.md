# Changelog

## v1.4.0 · 2026-12-20

Four gaps in DESIGN.md §12 that showed up when the first app adopted it. No token changes.

- **New: Switch** (§12 › Form additions; *spec, Figma pending*): an on/off setting that takes effect at once. The whole List row is the `<label>`, the control is a native checkbox with `role="switch"`. The theme toggle may show a sun / moon icon instead.
- **Chip as a link** (§12 › Chip): allowed for one case, the way back to the default view ("This month" beside the Period stepper). An `<a>` without `aria-pressed`.
- **Segmented control:** three full-width segments on a phone use `px-2 whitespace-nowrap`, so their labels fit at 360px.
- **Summary block:** the secondary cells are `px-2` below `sm` (a six-digit amount fits a third of 360px) and keep their figures on one line when a label wraps.
- **Figma:** the centered Sheet from `sm` is drawn (*Sheet (centered)*, node ID in §11), so *Sheet and Alert dialog* is no longer marked as pending.
- Upgrading from v1.3.0 needs no code changes. Summary blocks and three-part segmented controls can take over the changed class strings.

## v1.3.0 · 2026-12-20

- **New: App UI patterns** (DESIGN.md §12, in Figma as section *App* on the *Components* page; only the centered Sheet from `sm` is still *spec, Figma pending*): principles for product UI and an app type mapping; App header, Tab bar, Rail; Page header; Stat tile, Summary block; List, List row, Group header; Timeline; Sheet, Alert dialog; Segmented control, Period stepper, Chip; Amount input, Select, Inline form status; Meter; Empty state, Skeleton; Data table; rules for money and status color and for buttons in apps. §1–§11 keep their numbers.
- **New tokens and utilities** (`globals.css`), each one because a §12 recipe cannot be written without it:
  - `--overlay` → `bg-overlay` (black 50% light, 70% dark): the scrim behind sheets and dialogs. Until now every project mixed its own from `--shadow-popover`.
  - `--ease-sheet` → `ease-sheet` (`cubic-bezier(0.32, 0.72, 0, 1)`): the curve of a bottom sheet sliding in. §6 documents it as the one transform this system allows (300ms in, 200ms out).
  - `pb-safe` (`env(safe-area-inset-bottom)`) for docked bottom bars and `pb-safe-4` (the inset, at least 1rem) for sheet footers. Both replace arbitrary `[bottom:max(env(…))]` values in projects.
- DESIGN.md §3.1 lists `overlay`; §6 lists the bottom sheet and the motion exception; §10 has five app rows; §11 lists the Figma node IDs of the §12 components and of two 360px example screens.
- **Figma caught up with code:** the drift table in §11 is gone. `overlay` (light and dark) and the WCAG values of v1.1.0 are in the Figma variables (new primitives `red/700`, `green/700`, `amber/700`, `alpha/black-70`, `neutral/450`, `neutral/550`, `neutral/575`); new spacing variables `spacing/9` and `spacing/14`; new text style *Label/XS* (Inter 500, 12/16) for the caption role of §12.
- **Toast fixes** (§7 › Feedback): the warning `!` is `font-medium`, not `font-semibold` (contradicted §4); action and close button grow to 40px on coarse pointers (§9). Projects that copied the reference `sonner.tsx` can take over the two changed class strings when convenient.
- RULES.md: app rules (reuse §12, a row is one tap target, sticky sheet footer, never color alone); `ease: ['sheet']` in the tailwind-merge list.
- Peer dependency `tailwindcss` is now `^4.1.0`: the recipes use the `pointer-coarse:` variant.
- `npm run check` is unchanged (118 checks): `overlay` is neither a text nor an outline color.
- Upgrading from v1.2.0 needs no code changes: nothing was renamed or removed, and every addition is opt-in. A project that merges `ease-sheet` with another `ease-*` class through `cn()` adds `ease: ['sheet']` to its tailwind-merge extension.

## v1.2.0 · 2026-11-27

- **Marketing components are now in Figma:** Feature Card, Pricing Card, Testimonial, Logo Wall, FAQ Item / FAQ Accordion (DESIGN.md §7 no longer marks them as pending).
- **New: Toast** (DESIGN.md §7 › Feedback): sonner, four types, copy rules, CHF format, reference `sonner.tsx`. In Figma as component set *Toast*.
- DESIGN.md §11: Figma node IDs for every component, and a table of known drift between Figma and code.
- `npm run check`: WCAG 2.2 AA contrast check of all token pairs in light and dark (118 checks).
- RULES.md: Figma is a reference only; one shared toaster.
- No token changes. Upgrading from v1.1.0 needs no code changes.

## v1.1.0

- WCAG AA fixes: input outline ≥ 3:1, every text token ≥ 4.5:1 on all surfaces, 16px inputs on mobile.

## v1.0.0

- Initial release: tokens (`globals.css`), DESIGN.md, RULES.md.
