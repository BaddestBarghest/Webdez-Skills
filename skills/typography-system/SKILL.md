---
name: typography-system
description: Chooses, pairs and sets web typefaces from the design brief, builds a fluid modular type scale, and specifies typographic detail and font loading. Use when the user asks about fonts, font pairing, type scale or typography, or when invoked by the web-design or de-slop skills.
---

# Typography system

Type carries most of a site's voice and almost all of its content. Choose faces for a reason, pair them by structure, build the scale from proportion, then get the details right. Read `design-brief.md` first; if it doesn't exist, run art-direction first.

## Output

Append or replace the `## Typography` section of `design-brief.md`: the faces and why, the pairing method, the scale (ratio, base, every named style with size, line height, tracking, weight), the detail settings and the loading plan.

## Procedure

1. **Voice to genre.** From the concept's adjectives, era and medium, choose a classification that carries the voice, and say why:

   | Class | Typical voice |
   |---|---|
   | Venetian / humanist serif | warm, handmade, literary |
   | Garalde (old-style) | classic, bookish, trustworthy |
   | Transitional | institutional, rational |
   | Didone | fashion, luxury, editorial (large sizes only) |
   | Slab serif | sturdy, industrial, vintage |
   | Grotesque | raw, Swiss, poster-like |
   | Neo-grotesque | corporate neutral (where AI defaults cluster) |
   | Geometric sans | modernist, optimistic (also a default cluster) |
   | Humanist sans | friendly, legible |
   | Glyphic | monumental, ceremonial |
   | Script, blackletter, graphic | strong period or craft signal; display only |

2. **Shortlist.** 3 candidates per role from at least two sources (Google Fonts plus a foundry catalogue such as Fontshare, Velvetyne, or a commercial foundry the user licenses). Check each license allows web use.
3. **Strike defaults.** Remove Inter, Roboto, Open Sans, Lato, Arial and system fonts as display faces, and the common "alternative" defaults (Space Grotesk, Satoshi, Instrument Serif) unless the brief names a reason. Remove any face used in the last 3 projects in `design-log.md`.
4. **Roles.** The text face needs a generous x-height, open apertures, sturdy strokes at 16 to 20px, true italics, regular and bold, and good figures. The display face needs character at large sizes and may be unreadable small, because it will never be small.
5. **Pairing.** Choose and name the method: concord (similar proportions, clearly different), contrast (differ in a few traits: serif vs sans, width, weight), shared skeleton (a superfamily), or shared backstory (same era, tool or goal). Run the side-by-side test: set "Gaboscegqtf" in both faces and compare anatomy. If they look like siblings, swap one.
6. **Count.** At most two families, plus a monospace only where real code or data appears.
7. **Scale.** Pick the body size first (18px or larger for reading-heavy pages, 16px minimum anywhere). Pick a ratio by density: 1.125 to 1.2 for dense UI, 1.25 to 1.333 for marketing and editorial, 1.5 to 1.618 for expressive pages. Use a smaller ratio on phones and a larger one on desktop. The display-to-body jump MUST be at least 3x at desktop widths and at least 2.5x at 390px (a smaller phone ratio cannot reach 3x without overflowing). Wide display faces (monospaced, extended) can't meet the ratio on phones: use line limits instead. The longest headline word must fit 358px (estimate 0.6em per character for mono), the headline must stay within 5 lines at 390px and 3 lines at 1440px, and if it doesn't, rewrite the headline with shorter words before shrinking the type.
8. **Fluid sizes.** Interpolate between a 360px and 1440px viewport:

   `slope = (max - min) / 1080`; `size = clamp(min, min - 360 * slope + slope * 100vw, max)`

   Example, 48px to 120px: `font-size: clamp(3rem, 1.5rem + 6.67vw, 7.5rem);`
9. **Named styles.** Define display, h1 to h4, body, small, caption, label and data. Type is NEVER set outside these styles.
10. **Leading and measure.** Body line height 1.4 to 1.6 (more for longer lines); display 0.9 to 1.1. Measure 60 to 70ch (`max-width: 65ch`).
11. **Detail.**
    - Tighten display tracking (about -0.01 to -0.04em). Add 5 to 12% tracking to all caps and small caps. NEVER letterspace lowercase body text.
    - `font-variant-numeric: tabular-nums` in tables, prices and counters.
    - Real quotes, apostrophes, en and em dashes, ellipsis character.
    - Real small caps only; `font-synthesis: none`.
    - `text-wrap: balance` on headings, `text-wrap: pretty` on paragraphs, `hyphens: auto` with a correct `lang` in narrow columns.
    - Bold or italic, never both; never underline except links. All caps only for less than one line.
    - Enable `font-optical-sizing: auto` when the face has an opsz axis. Prefer standard properties over `font-variation-settings`.
12. **Hierarchy.** Change one or two signals at a time (size, weight, color or value, case, spacing, position).
13. **Expressive type.** Oversized, cropped, mixed-weight or kinetic headlines are allowed on one or two moments per page. They MUST still read as words at a glance. If letters are split into spans for animation, put the full string in `aria-label` on the parent and `aria-hidden` on the fragments.
14. **Loading.** WOFF2 only; subset with `unicode-range` (license permitting); `preconnect` to font origins; preload at most the 1 or 2 critical files; `font-display: swap` for display and brand text, `optional` for body when performance matters; a `size-adjust` fallback to prevent layout shift; SVG instead of icon fonts.

## Rules

- MUST give a one-line reason for each face tied to the brief.
- NEVER use a neo-grotesque or geometric sans as the display face without a written reason.
- MUST keep body text at 16px minimum and 18px or more for long reading.
- MUST define named styles and never set type outside them.

## Self-check

- Could you tell the brand apart from a competitor by its headline type alone?
- Is the display-to-body jump at least 3x at desktop and 2.5x at 390px?
- Do the faces pass the side-by-side test?
