---
name: color-system
description: Builds a web color system from the design brief: value plan, OKLCH scales, color fields with full role sets, computed WCAG and APCA contrast, and separate dark themes. Use for palettes, dark mode or color fixes.
---

# Color system

Color is a relationship, not a swatch. Control lightness (value) first, then chroma, then hue, and judge colors in place. Read `design-brief.md` first; if it doesn't exist, run the art-direction skill (or ask for the concept) before continuing.

## Output

Append or replace the `## Color` section of `design-brief.md` with: the value plan, the contrasts used, every token in OKLCH with its source and allowed uses, the field sequence and each field's role set, area shares, light and dark themes, and the contrast results.

## Procedure

1. **Value plan first.** Decide 3 to 5 clearly separated lightness levels for the key screen and which element sits at each. Confirm the hierarchy works in grayscale before choosing hues: the primary action and the headline must be the strongest values.
2. **Choose the contrasts.** Name which one or two of Itten's seven contrasts carry the palette, and why the concept calls for them: hue, light-dark, cold-warm, complementary, analogous, saturation, extension.
3. **Source the colors.** Take 2 to 4 colors from the brief's kit. Name each by its source ("burlap", "stencil red"), not its role.
4. **Convert to OKLCH** and note each hue angle (H).
5. **Neutrals.** Build them from the dominant hue: page background L 0.95 to 0.98, C 0.01 to 0.03; text L 0.18 to 0.25 at the same hue. NEVER use #000, #fff or untinted grays. Tint shadows with the background hue, never black.
6. **Scales.** Hold H fixed and step L down this ladder; keep C highest in the middle steps and lowest at the ends:

   | Step | 50 | 100 | 200 | 300 | 400 | 500 | 600 | 700 | 800 | 900 | 950 |
   |---|---|---|---|---|---|---|---|---|---|---|---|
   | L | 0.97 | 0.93 | 0.87 | 0.79 | 0.70 | 0.61 | 0.52 | 0.44 | 0.36 | 0.27 | 0.20 |

7. **Hue shifting.** Where a scale goes muddy, shift hue at the dark end toward the nearest of red, green or blue, and at the light end toward yellow, cyan or magenta. ALWAYS shift dark yellows toward orange (about H 95 toward H 70) to avoid olive.
8. **Fields across the scroll.** Plan the page as a sequence of color fields, not one background. For every field, define the full role set: text, muted, accent, data, rules and lines. A role used on light (such as a cool data color) often has no legal value on dark; say what replaces it. At least one in every three sections sits on a different field: a full-bleed dark value, or a full-bleed brand color (the accent used as a surface, with text on it). A page that stays on one light background top to bottom fails, whatever the route.
9. **Areas (extension).** Write each color's share of the surface. One color dominates; the accent stays at 10% or less as a *signal* (buttons, links, marks) and gets an explicit list of allowed uses (for example: primary button, active nav item, one highlighted word). A full-bleed field in the accent is planned separately in the fields step and does not count against this budget. Saturated or light accents get the smallest areas.
10. **Perception corrections.** Saturated reds, pinks and blues look brighter and heavier than their numbers (Helmholtz-Kohlrausch): lower their C or L when they sit beside neutrals. Separate complementary colors of similar value with a value step or a neutral line, or the edge will vibrate. Build tints in OKLCH at fixed H, not by mixing with white or lowering opacity (that shifts hue, the Abney effect).
11. **Indigo check.** If any accent hue falls between 260 and 310 (Tailwind indigo-500 is about oklch(0.585 0.233 277)), re-pick unless the brief names a reason.
12. **Contrast.** Check every text/background pair by computing it, never by eye: WCAG 2 AA (4.5:1 body, 3:1 large text and UI parts) AND APCA (Lc 75 minimum for body text and links inside body text, Lc 90 preferred; Lc 60 for other content text such as captions and button labels at 16px semibold or larger; Lc 45 over 36px; Lc 30 for non-text). Fix failures by changing L only, so hue survives. On dark themes a pair can pass WCAG at 7:1 and still fail APCA; trust APCA there.
13. **Dark theme.** Build it separately, never by inversion: a tinted near-black base (around L 0.15 to 0.20), elevation shown by lighter surfaces instead of shadows, accents moved to lighter, lower-chroma steps, text off-white (not #fff). Accent-colored text that reaches Lc 75 on dark becomes a pale tint; accept that for links, and keep the saturated accent for fills and marks rather than text. Check the theme with APCA, because WCAG 2 is least reliable on dark themes.
14. **Gradients.** Only where they describe light or material from the concept. Interpolate in OKLCH: `linear-gradient(in oklch, var(--a), var(--b))`. Add slight noise to large gradients to prevent banding. NEVER use the 135-degree purple-to-blue sweep.
15. **Judge in place.** Apply the palette to a real layout at real sizes before approving. Never approve swatches alone; surrounding colors change how every color looks (Albers, Bezold).

## Token template

```css
:root {
  --burlap-50:  oklch(0.97 0.02 80);   /* page; source: burlap sacks */
  --roast-900:  oklch(0.22 0.02 50);   /* text; source: roasted beans */
  --stencil-500: oklch(0.56 0.19 30);  /* accent: CTA + active only, max 10% */
  --stencil-hover: oklch(from var(--stencil-500) calc(l - 0.06) c h);
}
```

## Rules

- MUST justify every color by the concept or by the category convention it deliberately follows or breaks. NEVER justify a color with generic psychology ("blue means trust").
- NEVER use an indigo/violet primary or a purple-to-blue gradient without a written reason in the brief.
- NEVER put gray text on a colored background; use a darker or lighter step of that background's hue.
- NEVER use color alone to carry meaning; pair it with text, an icon or a pattern.
- MUST provide sRGB-safe values, with wider P3 values inside `@media (color-gamut: p3)` only if used.

## Self-check

- Does the grayscale version still show a clear hierarchy?
- Is exactly one color dominant, and is the accent within its area budget?
- Does every field have its full role set?
- Do all pairs pass both WCAG 2 AA and APCA in both themes?
