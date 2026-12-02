# VoltEdge Electrical — concept website

A production-quality concept site for a fictional electrical contractor in Calder Bay. The
design direction is **“Engineered calm”**: bone paper, graphite ink, a single copper accent,
an editorial serif for display type, and hairline grids that borrow from technical drawings.

VoltEdge Electrical is not a real business. Every name, review, project, coverage area,
credential, phone number and email address is a placeholder. Read
[Limitations and placeholders](#limitations-and-placeholders) before treating anything here
as factual.

---

## Quick start

Requirements: Node.js 20.9+ (developed on Node 26) and npm.

```bash
npm install
npm run dev
```

Open <http://localhost:3000>.

> On Windows PowerShell, if `npm` is blocked by the execution policy, use `npm.cmd`:
> `npm.cmd install`, `npm.cmd run dev`.

### Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create an optimised production build |
| `npm run start` | Serve the production build (after `build`) |
| `npm run typecheck` | Run TypeScript with no emit |

---

## Environment variables

All variables are optional. Copy `.env.example` to `.env.local` and edit as needed.

| Variable | Default | Purpose |
| --- | --- | --- |
| `NEXT_PUBLIC_SITE_URL` | `http://localhost:3000` | Canonical URL used in metadata, Open Graph, `robots.txt` and `sitemap.xml`. Set this to the real domain on deploy. |
| `NEXT_PUBLIC_ALLOW_INDEXING` | unset (`noindex`) | Set to `true` only when the site is no longer a concept. Keeps search engines out by default. |
| `NEXT_PUBLIC_WHATSAPP_NUMBER` | unset | Digits only, including country code (e.g. `15555550142`). When unset, no WhatsApp link is rendered anywhere. |
| `QUOTE_WEBHOOK_URL` | unset | Server-side endpoint that receives validated quote enquiries as JSON. When unset, the form runs in clearly labelled demo mode. |

`QUOTE_WEBHOOK_URL` is read on the server only, so it is never exposed to the browser.

### Quote form behaviour

- **No `QUOTE_WEBHOOK_URL`:** the server action validates the submission, deliberately pauses
  ~650 ms so the loading state is visible, then returns a success state marked **demo**. Nothing
  is sent, stored or emailed. The drawer and the confirmation copy both say so.
- **With `QUOTE_WEBHOOK_URL`:** validated enquiries are `POST`ed as JSON to that URL. A non-2xx
  response surfaces a recoverable error state with a phone fallback. Authentication, spam
  control, retention and delivery guarantees belong to the receiving service.

A hidden honeypot field (`website`) silently discards obvious bots. There is no rate limiting:
add it at the edge or in the receiving endpoint before launch.

---

## Stack

- **Next.js 16** (App Router, server components, server actions) and **React 19**
- **TypeScript** in strict mode
- **Tailwind CSS 4** with design tokens in `src/app/globals.css`
- **Motion** (`motion/react`) for the drawer, menu, filters and reveal choreography
- **Lucide** for interface icons
- **next/font** for Spectral, Geist and Geist Mono

No component library, no CSS-in-JS runtime, no animation framework beyond Motion.

---

## Structure

```
src/
  app/
    page.tsx            Homepage assembly (section order lives here)
    layout.tsx          Fonts, metadata, providers, header/footer/CTA chrome
    globals.css         Tokens, type scale, buttons, fields, animation, a11y base
    credits/page.tsx    Photography licences and credits
    not-found.tsx       404 page
    robots.ts           Indexing policy (noindex by default)
    sitemap.ts          Single-page sitemap
  components/
    layout/             Header, mobile menu, footer, mobile CTA bar, back to top
    sections/           Hero, trust, services, emergency, why, process, work,
                        testimonials, coverage, FAQ
    quote/              Provider, trigger, drawer, form, validation, server action
    ui/                 Logo and small shared primitives
  data/site.ts          All copy, services, projects, testimonials, areas, FAQs, credits
  lib/use-focus-trap.ts Focus trap, Escape handling, scroll lock, focus restore
public/images/          Licensed stock photography used as stand-in imagery
```

Section order on the homepage: hero → trust strip → services → emergency → why → process →
work → testimonials → coverage → FAQ → footer contact.

### Design system

`DESIGN.md` records the direction, type scale, palette, spacing logic and motion rules.
`PRODUCT.md` records positioning, audience, conversion goals and content rules.
`ASSETS.md` lists every photograph, its Pexels source, photographer and intended replacement.

Tokens are CSS custom properties consumed through Tailwind 4's `@theme`, including `paper`,
`paper-deep`, `ink`, `ink-soft`, `muted`, `line`, `copper`, `night` and their night variants.

---

## Interactions

- **Hero:** one authored entrance timeline — headline lines rise, the image clip-reveals, the
  circuit path draws. Everything runs once on load and is skipped under reduced motion.
- **Services:** a hairline index. Hover or keyboard focus previews the matching photograph;
  activating a row opens the quote drawer with that service preselected.
- **Work:** client-side filters for All / Residential / Commercial / EV. Filter changes animate
  layout and announce the visible count. Every item is tagged **Concept** and
  **Illustrative image**.
- **Quote drawer:** focus is moved in and trapped, background scroll is locked, `Escape` closes,
  focus returns to the trigger. It is full-screen on mobile, a 600 px panel on desktop. Fields
  validate on submit, errors are announced and the first invalid field is focused.
- **Mobile menu:** full-height panel with the same trap, Escape and focus-restore behaviour.
- **Mobile CTA bar:** fixed Call / Quote bar below 1024 px, respecting
  `env(safe-area-inset-bottom)`.
- **Back to top:** appears after scrolling, uses a smooth scroll that respects reduced motion.
- **FAQ:** accessible accordion with `aria-expanded` and `aria-controls`; one panel open at a
  time.
- **Header:** section-aware active link updated on scroll via a rAF-throttled listener.

All animation is disabled or reduced under `prefers-reduced-motion: reduce`, and only opacity and
transform are animated on the critical path.

---

## Accessibility

- Semantic landmarks: `header`, `nav`, `main`, `section` with labelled headings, `footer`.
- Exactly one `<h1>`; no heading levels skipped.
- Visible copper `:focus-visible` outline on every interactive element.
- Skip link to `#main`.
- Labelled form fields, inline error text tied with `aria-describedby`, `role="alert"` summary,
  `aria-live` status for submission results.
- Dialogs use `role="dialog"`, `aria-modal`, labelled titles and a focus trap.
- Decorative SVGs and icons are `aria-hidden`; photographs have authored alt text.
- Touch targets are at least 44 px on primary actions; 40 px minimum on quiet links.
- Colour contrast checked against the paper and night surfaces.

---

## Photography

All images are licensed stock photographs from [Pexels](https://www.pexels.com/license/), used
as art direction stand-ins. They do not depict VoltEdge work. Credits are visible on the site at
`/credits`, stored in `src/data/site.ts`, and documented in `ASSETS.md` with replacement notes.

The site never presents a stock photograph as a completed VoltEdge installation: project cards
carry a **Concept** tag and an **Illustrative image** line, and the why-us band states
“Illustrative photograph — not VoltEdge project work.”

---

## Limitations and placeholders

This is a concept, not a live business site.

- **Identity:** VoltEdge Electrical, its address, phone (`(555) 555-0142`), email
  (`hello@voltedge.example`) and hours are fictional placeholders.
- **Proof:** testimonials are written samples, labelled “Sample” and “Demonstration content”.
  There are no real reviews, ratings, awards, certifications, insurance details, guarantees or
  years in business. The why-us section says so explicitly.
- **Work:** all six projects are concept cases. Names, locations, years and scopes are
  illustrative.
- **Coverage:** service areas and response times are illustrative; the footer notes that
  emergency availability is to be confirmed.
- **Form:** without `QUOTE_WEBHOOK_URL` nothing is transmitted or stored. Success copy says
  “Demo submission complete.”
- **Indexing:** `noindex` and a disallow-all `robots.txt` are the default.
- **Integrations:** no CRM, email automation, analytics, cookie banner, map or booking system is
  connected.
- **Legal:** no privacy policy, terms or cookie policy exist. A real launch needs them plus the
  business's verified credentials.

### Before a real launch

1. Replace all copy and contact data in `src/data/site.ts` with verified business details.
2. Swap the stock photography for real project images and update credits.
3. Connect `QUOTE_WEBHOOK_URL` to a CRM or email automation endpoint, add rate limiting and a
   retention policy.
4. Add privacy, cookie and terms pages, plus consent for any analytics.
5. Set `NEXT_PUBLIC_SITE_URL` and only then set `NEXT_PUBLIC_ALLOW_INDEXING=true`.
6. Re-run the accessibility and responsive checks with real content lengths.

---

## QA performed

- TypeScript: `npm run typecheck` passes.
- Production build: `npm run build` passes.
- Responsive checks at **320, 375, 390, 768, 1024, 1280 and 1440 px**: no horizontal overflow,
  one `<h1>`, no missing `alt` attributes, no console errors.
- Interaction checks: quote drawer validation, loading and demo success; Escape and focus
  restore; Tab cycling stays inside the drawer; service preselection; project filters; FAQ
  accordion; mobile menu; back to top; sticky mobile CTA bar; reduced-motion rendering.
- Routes checked: `/`, `/credits` (200) and an unknown path (styled 404, status 404).

---

## Deployment

The app is a standard Next.js App Router project and deploys to Vercel, or any Node host that
supports Next.js 16.

```bash
npm install
npm run build
npm run start
```

Set the environment variables above in the hosting dashboard. `next/font` fetches the three
Google fonts at build time, so the build machine needs network access (or self-host the fonts).
