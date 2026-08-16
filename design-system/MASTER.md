# LifeHub — Design System (MASTER)

This MASTER design system is the single source of truth for LifeHub. It was created using the UI UX Pro Max guidance (nextlevelbuilder/ui-ux-pro-max-skill) and tailored for a utility-first, highly accessible, and lightweight productivity product.

Purpose
- Provide consistent visual language, spacing, and interaction patterns across the app.
- Prioritize accessibility, clarity, and fast scanning for everyday utility tasks.
- Be implementation-friendly for Tailwind CSS + shadcn/ui + Next.js.

Principles
- Utility & Clarity: prioritize legibility and quick task completion.
- Trust & Calm: restrained palette with clear emphasis for primary actions.
- Performance-first: avoid heavy visuals, minimal animations, prefer CSS-only micro-interactions.
- Accessibility-first: semantic HTML, visible focus, high contrast, keyboard support.

Tokens
- Use semantic tokens in code (CSS variables / Tailwind theme) and keep a one-to-one mapping between tokens and Tailwind values.

Colors (light mode)
- primary: #0B66FF (Blue 600) — primary interactive color
- primary-600: #0B66FF
- primary-700: #084CD6
- accent: #06D6A0 (Mint) — success/secondary accent sparingly
- neutral-100: #FFFFFF
- neutral-200: #F5F7FA
- neutral-300: #E6E9EE
- neutral-400: #C8CFDB
- neutral-600: #5B6773
- neutral-800: #1F2933
- surface: #FFFFFF
- elevated-surface: #FAFBFC
- border: #E6E9EE
- success: #059669
- warning: #F59E0B
- error: #EF4444
- overlay: rgba(15, 23, 42, 0.6)

Colors (dark mode)
- background: #0B1220
- surface: #0F1724
- neutral-300: #1F2A37
- neutral-400: #293544
- neutral-600: #AAB4BF
- text-primary: #E6EEF8
- primary: #4EA6FF
- accent: #2DD4BF
- border: #232E3B

Typography
- System font stack for performance + a single web font for headings.
- Heading font (display): Inter / system fallback (use a variable font if available)
- UI text: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial

Scale (recommended Tailwind mapping)
- xs: 12px (text-xs)
- sm: 14px (text-sm)
- base: 16px (text-base)
- lg: 18px (text-lg)
- xl: 20px
- 2xl: 24px
- 3xl: 30px

Weights
- Regular: 400
- Medium: 500 (UI controls)
- SemiBold: 600 (primary headings)
- Bold: 700 (emphasis)

Line height
- Body: 1.5
- Headings: 1.2–1.35 depending on level

Spacing & Layout
- Use an 4px baseline grid combined into an 8px primary rhythm for larger spacing.
- Scale: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64
- Content widths: center content with max-widths: 740px for content, 1120px for wide content, full-bleed sections when necessary.
- Container padding: mobile: 16px; tablet+: 24px; desktop: 32px

Border radius & elevation
- radius-sm: 6px
- radius-md: 10px (default card radius)
- radius-lg: 14px
- subtle shadow: 0 1px 2px rgba(16,24,40,0.04)
- card shadow: 0 6px 18px rgba(16,24,40,0.06)

Icons
- Use Lucide icons (SVG) with accessible labels (aria-hidden only when accompanied by a visible accessible label).
- Keep icon stroke consistent (1.5–2px) and size options: 16px, 20px, 24px.

Motion
- Prefer micro-interactions only: hover elevation, focus ring, 120ms ease-in-out for small transitions.
- Respect prefers-reduced-motion: reduce/disable nonessential transitions.

Accessibility rules (WCAG focus)
- Color contrast: text >= 4.5:1 for body; large text >= 3:1; UI controls meet 3:1.
- Focus: all interactive elements show a visible focus ring with 3:1 contrast against background.
- Keyboard: full keyboard navigation for primary flows; search must be focusable via `/` shortcut.
- Forms: label every input; use aria-live for dynamic results; provide helpful error messages inline.
- Semantics: use native elements where possible (button, nav, header, main, footer, form, fieldset/legend).

Components & Patterns
- Header
  - Compact top navigation with logo (left), primary pages (center/left), utilities (search, theme, profile) on right.
  - On mobile collapse into a hamburger; keep search visible (small icon) and prioritized.

- Universal Search
  - Prominent in hero on homepage.
  - Debounced input (300ms), keyboard navigation (↑/↓), Enter to open the selected result, Esc to clear.
  - Accessible listbox with role=listbox/option and aria-activedescendant.
  - Fuzzy matching + category-first results; show small category chip and source hint.

- Tool Card
  - Horizontal card with small icon, name (H3), one-line description, category chip, action chevron.
  - Responsive: two-column grid > single column on small screens.
  - Keyboard focusable, accessible label for icon-only buttons.

- Tool Page (ToolShell)
  - Breadcrumbs
  - Title + one-line description
  - Primary tool UI pinned top-left; supplementary docs, examples, and API info below/right.
  - Prominent copy/share buttons with aria-labels.

- Lists & Empty states
  - Provide friendly copy, suggested searches, and buttons to explore categories.
  - Avoid blank screens; always provide at least 3 suggestions.

- Forms & Controls
  - Use labeled inputs, helper text, and inline validation messages.
  - Use React Hook Form + Zod for structured validation.

Dark mode
- Provide deliberate dark-mode palette (tokens above) instead of inverted colors.
- Persist theme choice in localStorage and prefer-system default when no choice.

Responsive breakpoints (Tailwind style)
- sm: 640px
- md: 768px
- lg: 1024px
- xl: 1280px
- 2xl: 1536px

Performance & Implementation notes
- Use Next.js App Router with Server Components where possible (pages, content). Move interactive parts (search input, converters, timers) into client components.
- Lazy-load heavy modules and third-party scripts.
- Prefer static export or ISR for tool metadata pages where possible.
- Optimize images (next/image) and use SVG icons.

Design tokens file mapping (examples)
- tailwind.config.js should map semantic tokens:
  - colors: primary, accent, bg, surface, border, text-primary
  - spacing: space-1..space-10
  - radii: rounded-sm, rounded-md

Pre-delivery checklist (from UI UX Pro Max)
- [ ] No emoji icons (use Lucide SVG)
- [ ] Visible focus state for keyboard navigation
- [ ] prefers-reduced-motion supported
- [ ] Text contrast meets WCAG thresholds
- [ ] Search accessible with role=listbox and keyboard navigation
- [ ] No horizontal overflow at 375px width

Files generated from MASTER
- design-system/MASTER.md (this file)
- design-system/pages/*.md (page-specific overrides as needed)

Notes on usage
- Always read design-system/MASTER.md first when working on a page. Page files under design-system/pages/ may override tokens for specific screens.
- Map tokens consistently into Tailwind configuration and into CSS variables for runtime theme switching.

Contact
- Design decisions are documented here. If you want a shorter color-only or typography-only export for developers, I can produce a tokens JSON and a Tailwind config fragment next.
