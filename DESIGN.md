# Design System — Ogenda

## Product Context
- **What this is:** Open source agenda platform for public meetings
- **Who it's for:** HOA boards (initial), expanding to municipal boards, commissions, committees
- **Space/industry:** Civic tech, governance tooling
- **Project type:** static site (Jekyll + Tailwind 4), the open-agenda pattern. The app itself now lives in the Public Registry.

## Aesthetic Direction
- **Direction:** Industrial/Utilitarian with Editorial touches
- **Decoration level:** Intentional. Semantic badges and entity pills ARE the decoration. No gradients, no blobs, no hero illustrations. The data is the visual interest.
- **Mood:** Civic documents that feel authoritative but alive. Not a PDF. Not a Google Doc. A living document with structure you can see and interact with. Clean lines, hierarchy, no decoration for decoration's sake... but warmth.
- **Reference sites:** None needed. The visual language comes from municipal architecture: clean, hierarchical, warm.

## Typography
- **Display/Hero:** Manrope 700/800 — geometric sans with warmth, locked choice. Dense but readable for headings.
- **Body:** IBM Plex Sans 400/500 — open source, excellent at small sizes, professional. The workhorse.
- **UI/Labels:** IBM Plex Sans 500, uppercase with 0.04em tracking for section labels
- **Data/Tables:** IBM Plex Mono 400/500 — tabular-nums for dates, currency, case numbers. Carries the structured data.
- **Code:** IBM Plex Mono
- **Loading:** self-hosted woff2 in `assets/fonts/` (from @fontsource), Manrope 800 preloaded
- **Scale (app, tight line-heights):**
  - Hero: 48px / 1.1 (Manrope 800)
  - H1: 24px / 1.2 (Manrope 700)
  - H2: 20px / 1.3 (Manrope 700)
  - H3: 16px / 1.4 (Manrope 600)
  - Body: 14px / 1.5 (Plex Sans 400)
  - Small: 13px / 1.4 (Plex Sans 400)
  - Caption: 12px / 1.4 (Plex Sans 500)
  - Mono: 12-13px / 1.4 (Plex Mono 400)
- **Scale (public pages, looser):**
  - Body: 16px / 1.6

## Color
- **Approach:** Restrained. One accent + warm neutrals. Color is rare and meaningful.
- **Ink (primary text):** #0D1B2A — navy, authoritative, high contrast
- **Ink Muted:** #3D4F5F — secondary text, descriptions
- **Ink Subtle:** #6B7C8B — tertiary text, timestamps, metadata
- **Logo:** `assets/img/mark.svg` — a page with a folded corner (gradient #4466C2 → #4DA5DA → #62E0E4) over a three-part fan (#3D63D0, #4799C6, #5BBFBC). Pair it with "Ogenda" in Manrope 800, ink #0D1B2A.
- **Accent:** #0097A7 — teal-700, from logo. Actions, links, focus rings. The one color that pops.
- **Accent Hover:** #00838F — teal-800
- **Accent Soft:** #E0F7FA — teal tint for soft backgrounds
- **Surface:** #FAFAF8 — warm off-white, feels like paper (risk: deliberate departure from blue-gray SaaS convention)
- **Surface Raised:** #FFFFFF — cards, modals
- **Border:** #E5E5E0 — warm gray, subtle
- **Border Strong:** #D1D1CC — emphasized borders
- **Semantic:**
  - Success: #059669 / soft: #ECFDF5
  - Warning: #D97706 / soft: #FFFBEB
  - Error: #DC2626 / soft: #FEF2F2
  - Info: #2563EB / soft: #EFF6FF
- **Dark mode:**
  - Surface: #0F172A → #1E293B → #334155
  - Accent brightens to #26C6DA
  - Semantic colors lighten, soft backgrounds darken
  - Reduce saturation 10-20%

## Spacing
- **Base unit:** 4px
- **Density:** Comfortable. Agenda items need breathing room between them, density within.
- **Scale:** 2xs(2) xs(4) sm(8) md(16) lg(24) xl(32) 2xl(48) 3xl(64)

## Layout
- **Approach:** Two-pane hybrid. Document-like main content + functional sidebar.
- **Grid:** Single column mobile, two-pane at lg (main + sidebar)
- **Max content width:** 960px (app), 720px (public agenda)
- **Border radius:** sm: 4px (badges, inputs), md: 6px (buttons, cards), lg: 10px (panels, modals), pill: 9999px (entity badges, status pills)
- **Cards:** Flat with 1px border, no shadows. Background: surface-raised (#FFF).

## Motion
- **Approach:** Minimal-functional
- **Easing:** enter: ease-out, exit: ease-in, move: ease-in-out
- **Duration:** micro: 80ms (button press), short: 120-180ms (hover, badge), medium: 200-250ms (panel slide, modal), long: none (no entrance animations)
- **Drag reorder:** Slight scale(1.02) + shadow on pickup
- **Reduced motion:** Honor prefers-reduced-motion, disable all transitions

## Decisions Log
| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-04-07 | Initial design system | Industrial/utilitarian + editorial, warm surfaces, teal accent from logo |
| 2026-04-07 | Warm off-white surface | Departure from blue-gray SaaS convention. Agendas are documents. Paper warmth. |
| 2026-04-07 | Teal accent not blue | Distinct from navy text. Professional but energetic. Logo-derived. |
| 2026-04-07 | No shadows on cards | Flat + 1px border. Cleaner, more document-like. Shadows are for floating UI. |
| 2026-11-27 | Static site from jekyll-with-tailwind | Ogenda's features moved into the Public Registry; ogenda.app keeps the design and publishes the pattern. Tokens live in `assets/css/tailwind.css` `@theme`. |
| 2026-12-04 | Brand mark redrawn as SVG | The page-and-fan mark (blue to teal) from the Elixir app's `logo-square.png`, redrawn as `assets/img/mark.svg` for nav, favicon and share card. Replaces the orange template mark. |
