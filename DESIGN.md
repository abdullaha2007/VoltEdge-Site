# VoltEdge Electrical — Design direction

## Idea
**Engineered calm.** An electrical contractor presented like an architecture practice: warm paper, precise rules, editorial serif headlines, technical monospace metadata. The work is treated as infrastructure, not emergency theatre.

The page should feel considered rather than loud. One warm accent (copper) marks action and live current. Nothing glows, pulses or gradient-shifts.

## Visual world
- Warm bone paper as the dominant surface, near-black ink for type, copper for action and accents.
- Hairline rules and a visible 12-column logic. Sections are separated by rules, not floating cards.
- Photography is documentary and human: hands, boards, light, finished rooms. Full-bleed or plate-like, never inside decorative rounded frames.
- A single drawn circuit overlay in the hero acts as the page's authored motion moment. It is labelled as schematic and illustrative.
- Dark surfaces are reserved for urgency (emergency) and the closing contact block, so they carry weight.

## Palette
| Token | Value | Use |
|---|---|---|
| paper | `#F4F1EA` | Page background |
| paper-deep | `#EAE5DA` | Quiet banding, hover rows |
| ink | `#17181A` | Primary text, dark CTA |
| ink-soft | `#3C3A35` | Secondary text on paper |
| muted | `#6B675E` | Captions, metadata (≥4.5:1 on paper) |
| line | `#D5CFC1` | Hairlines |
| copper | `#A8491F` | Text accent on paper, focus, links |
| copper-bright | `#E0703A` | Accent on dark, hover states |
| night | `#111214` | Emergency + footer |
| night-soft | `#1B1C1F` | Panels on night |
| paper-on-night | `#F1EDE4` | Text on night |
| muted-on-night | `#A8A399` | Secondary on night |

No gradient text, glass decoration, neon glows or hard offset shadows.

## Typography
- **Display — Spectral (300/400, normal + italic).** Headlines, pull quotes, large numerals. Tight tracking (`-0.02em`), line-height `0.98`, max 5.15rem.
- **Text/UI — Geist (variable).** Body, navigation, buttons, forms. Body 16–18px, line-height 1.6, measure 62–70ch.
- **Technical — Geist Mono (variable).** Real metadata only: dimensions, project type, area, circuit labels, photo credits, legal notes. 10–12px, uppercase, `0.08em` tracking.

No decorative eyebrow labels above headings. The heading does the work.

## Layout
- Max width 1480px. Gutters: 20px (mobile), 32px (tablet), 48px (desktop).
- 12-column grid on desktop; 6 on tablet; single column on mobile.
- Section rhythm: 88–112px mobile, 128–176px desktop. Tight groups, generous separation.
- Asymmetric compositions: 7/5 hero, 7/5 services index, 5/7 why-us, 7/5 FAQ.
- Sharp 0–2px radii. Borders are full hairlines; no one-sided accent bars.

## Components
- **Header:** 76px paper bar with hairline, condensing to 64px on scroll. Wordmark: breaker-switch glyph + VOLTEDGE / ELECTRICAL.
- **Buttons:** 48px minimum height, square, 1px border. Primary ink→copper on hover; secondary outline→ink. Arrow translates 2px on hover; press scales to 0.985.
- **Service index:** interactive hairline rows. Hover/focus swaps a sticky image plate and opens the quote dialog with the service preselected.
- **Project plates:** editorial image grid with paper captions, no card boxes; filter chips use `aria-pressed` and Motion layout transitions.
- **Accordion:** native buttons, rotating plus icon, grid-row height animation, `aria-expanded`/`aria-controls`.
- **Quote dialog:** right-hand 600px drawer (full-screen under 768px), paper surface, spring entry, focus trap, Escape to close, labelled fields, inline errors, loading/success/error states. Clearly marked as a concept form.
- **Mobile bar:** fixed Call + Quote pair, 48px targets, safe-area padding, hidden when the dialog is open.
- **Back to top:** circular hairline button above the mobile bar.

## Motion
- One entrance timeline in the hero: clip-path/translate headline lines, then image reveal, then circuit path draw (1.5s total).
- Springs for the quote drawer (`stiffness 380, damping 38`); 220–320ms ease-out for menus and accordions.
- Hover transitions 160–220ms; images scale 1.03, never bounce.
- Respect `prefers-reduced-motion`: no path draw, no entrance transforms, no smooth scroll.

## Voice
Plain, specific, quietly confident. Short sentences. Name the action, the inclusion and the next step. No "solutions", "peace of mind", "cutting-edge", "your trusted partner". Never invent proof.

## Accessibility
- Semantic landmarks, one H1, logical heading order.
- Skip link; visible 2px copper focus ring with 3px offset.
- Dialog and mobile menu trap focus, restore it, close on Escape, lock scroll.
- 44px+ targets; form labels always visible; errors tied with `aria-describedby`; status announced.
- Contrast: body ≥4.5:1, large text ≥3:1. Placeholder and muted text checked on paper.
- No information conveyed by colour alone.

## Placeholder policy
The footer and relevant sections state that VoltEdge is fictional and that projects, feedback, coverage and credentials are demonstration content. Photography credits live in `ASSETS.md` and `/credits`.
