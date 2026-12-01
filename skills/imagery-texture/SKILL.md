---
name: imagery-texture
description: Art-directs web imagery, illustration, icons and texture from the design brief with written photography or illustration specs, one unifying treatment and responsive delivery. Use when the user asks about images, photos, illustrations, icons, backgrounds or texture, or when invoked by the web-design or de-slop skills.
---

# Imagery and texture

People look at images that carry information (real people, detailed products) and ignore decorative ones. Imagery looks owned when every asset follows a written spec plus one unifying treatment. Read `design-brief.md` first (concept, kit, unifying treatment, color).

## Output

Append or replace the `## Imagery` section of `design-brief.md`: the image inventory (slot, purpose, source), the photography or illustration spec, the unifying treatment, the icon set, textures, and the delivery rules.

## Procedure

1. **Inventory.** List every image slot and the information it carries. Delete any image that only decorates ("jazz-up" images are ignored by users).
2. **Source.** Prefer real people, real places and detailed product imagery. NEVER use generic stock of smiling models, handshakes or laptops.
3. **Write the spec before producing anything.**
   - Photography: lighting (natural or studio, hard or soft, direction), color grade, composition (negative space, where the subject sits relative to text), focal length and distance, subjects and models, backgrounds, editing and retouching level.
   - Illustration: characters (proportions, diversity, how abstract), objects and environments, palette (around the brand colors), line (weight, texture), composition, and tone per context. Give the style an internal logic; illustrations form a system, not standalone scenes.
4. **Slots.** Fix an aspect ratio per slot (for example 4:5 portraits, 16:9 scenes), a subject-placement rule so text can overlap safely, and a crop per breakpoint.
5. **Unifying treatment.** Apply the brief's treatment (grade, grain, duotone, frame) to every asset, real or generated, in CSS or in export. Example:

   ```css
   .duotone { filter: grayscale(1) contrast(1.15); mix-blend-mode: multiply; background: var(--burlap-200); }
   ```

6. **Icons.** One family, one stroke weight matched to the adjacent type weight. Define the grid (for example 24x24, 2px stroke, round caps, at least 2px between elements, matched visual weight). If the stack ships a default set (shadcn ships Lucide), treat it as a default and choose on purpose. Use icons where they speed recognition (navigation, actions, status), not above every heading. NEVER emoji as icons. NEVER mixed icon styles.
7. **Texture.** Take it from the concept's material world: paper grain, halftone, print misregistration, fabric, film grain, scan lines. Grain example:

   ```css
   body::after { content: ""; position: fixed; inset: 0; pointer-events: none; opacity: .07;
     background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='200' height='200'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.8' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E"); }
   ```

8. **Diagrams and annotations.** When a drawing, chart or diagram carries callouts (numbered bubbles, labels, leader lines), every leader must point at one thing only:
   - A leader starts exactly on the target's outer edge, never inside it. For a scalloped cloud, attach at the tip of a scallop (the middle of an arc), not at a cusp and not at the path's base line: the tip sits at base + r − √(r² − (chord/2)²), plus half the stroke width. A leader that starts on the base line shows a stub inside the scallop.
   - At least 20px of leader must be visible between that edge and the bubble.
   - The bubble sits in clear space: at least 12px from every other shape, wire and label. A bubble touching a neighbour reads as pointing at the neighbour.
   - If there is no clear space, move the diagram's parts to make it, rather than shortening the leader.
   - Check by rendering and asking "what does each number point at?" for every callout, at each breakpoint's drawing.
9. **3D.** Only as a signature object with a job (navigation, wayfinding, product). NEVER decorative glossy blobs, glass shapes or gradient orbs.
10. **Generating images with AI.** Prompt from the written spec (lighting, lens, grade, era, material, composition, subject). Name specific non-obvious references. Steer away from the stock clichés AI collapses into (pastoral landscapes, rainy night cities, beaches, fancy interiors). Generate several and reject the most average. Post-process with the unifying treatment. NEVER present generated people as real staff or customers, or generated products as real.
11. **Delivery.** `<picture>` with `<source media>` for different crops per layout; `srcset` and `sizes` for resolution; AVIF or WebP with a JPEG fallback via `<source type>`; explicit `width` and `height` or `aspect-ratio`; lazy-load below the fold only, never the hero. `alt` text describes what the image communicates in context; decorative images get `alt=""`.

## Rules

- NEVER use Corporate Memphis-style figures (flat, elastic limbs, tiny heads, purple or blue skin) unless the brief deliberately parodies or reclaims the style.
- MUST justify every image by the information it carries.
- MUST apply one treatment to all assets.

## Self-check

- Do all images look like they came from one shoot or one illustrator?
- Would any image still make sense on a competitor's site? If yes, replace it.
