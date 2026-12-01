---
name: layout-composition
description: Composes web pages using Gestalt grouping, three-level hierarchy, deliberate grids, spacing rhythm, a menu of section archetypes and explicit mobile layouts. Use when the user asks about page layout, wireframes, grids, spacing or section structure, or when invoked by the web-design or de-slop skills.
---

# Layout and composition

Layout shows what matters: grouping, order of attention, structure and rhythm. AI layouts fail because every section has the same structure and the same weight. Read `design-brief.md` first (concept, route, typography and UX sections if present).

## Output

Append or replace the `## Layout` section of `design-brief.md`: grid, spacing scale, a section-by-section plan (rank, archetype, dominant element, spacing above), grid breaks, and the mobile plan.

## Procedure

1. **Content first.** Get or write the real content, then rank each section: 1 (why the page exists), 2 (supporting), 3 (housekeeping).
2. **Grid.** Choose a grid type from the concept (single-column, multi-column, modular, baseline-aligned). Prefer asymmetric splits (5/7, 4/8, 3/9); 6/6 and 4/4/4 look like defaults. Use CSS grid with named lines:

   ```css
   .page { --gutter: clamp(1rem, 4vw, 3rem); display: grid;
     grid-template-columns: [full-start] minmax(var(--gutter), 1fr)
       [content-start] min(100% - 2 * var(--gutter), 75rem)
       [content-end] minmax(var(--gutter), 1fr) [full-end]; }
   .page > * { grid-column: content; }
   .bleed-right { grid-column: content-start / full-end; }
   ```

3. **Archetypes.** Give each section one archetype. Never repeat one in adjacent sections. At most one grid of equal items per page.
   - Asymmetric split (5/7 or 4/8)
   - Full-bleed statement (one sentence, huge type)
   - Editorial column with margin notes
   - Numbered index (rows with large numerals)
   - Unequal bento (one large cell, two or three small)
   - Alternating media rows
   - Sticky pairing (pinned image, scrolling text)
   - Comparison table
4. **Hero.** On the spectacle route, part of the signature element MUST be visible in the first 1440x900 screen; if the headline pushes it below, shorten or shrink the headline. Replace the centered hero with one of: an oversized left-aligned headline beside the product; a type-only statement; a full-bleed photo with a caption; a working demo. One primary action; secondary actions are visibly lesser.
5. **Feature sets.** If there are 3 features, make one large and two small, or a numbered list, or a table. NEVER three identical cards.
6. **Hierarchy.** Per screen: exactly one dominant element, a few sub-dominant focal points, everything else subordinate. At most three content sizes per section. NEVER two elements competing for first place.
7. **Grouping.** Use proximity first (space inside a group smaller than space between groups), then common region (a background band or a rule). Use a card only for a discrete, interactive object. NEVER nest cards.
8. **Balance.** Choose symmetrical (stable), asymmetrical (dynamic) or radial (focus on a centre) on purpose; default to asymmetric for marketing and editorial pages. Visual weight comes from size, value and color, not element count.
9. **Spacing.** Use a 4 or 8px-based scale, and every gap in the mockup and the brief MUST be a step on it (no 14, 18, 28 or 136). With full-bleed fields, padding sits inside each field on both sides, so use the same value top and bottom and scale it down (about 112 for rank 1 and 2, 88 after a full-bleed image, 64 for rank 3); two stacked paddings of 160 read as empty. If an element hangs into a field, add its overhang to that field's top padding. Space sections by rank (desktop: rank 1 about 160px above, rank 2 about 112px, rank 3 about 64px; roughly halve on mobile). NEVER identical padding on every section. Any tinted area (a highlighted table column, a card, a field) is a surface: content inside it needs an inset on every side, including the top of table header cells. Text that touches the edge of a tint reads as a mistake.
10. **Density rhythm.** Alternate dense and open sections. NEVER two open sections in a row (an open section has one short text block and mostly empty space). Every section has something at full width or full height of its track: a field, a bleed image, a big numeral set, a table. Empty space must frame something; space with nothing next to it is leftover, not white space.
11. **Grid breaks.** Break the grid once or twice per page, on purpose (an element that crosses gutters or runs to the viewport edge). Random breaks are noise. For each break, write down what it overlaps, by how much (a spacing token), which element stacks on top, and the clear space kept around it. The two overlapping surfaces MUST differ in color or value, or the break disappears. Say whether the break survives at 390px; usually it shouldn't.
12. **Scanning.** Format for the layer-cake scan: informative headings that tell the story on their own, the point in the first two paragraphs, lists for steps, bold key phrases, descriptive link text.
13. **Mobile.** Compose a 390px layout explicitly: what reorders, what collapses into disclosure, what disappears. NEVER just stack the desktop columns. NEVER full-viewport `h-screen` heroes on phones. Subtract on phones, don't just shrink: the header keeps at most two items (wordmark and menu, or wordmark and the one primary action); tables with more than two columns become stacked rows; inline metadata that wraps becomes a stack; never two tall images in a row (re-crop one landscape); decorative or map blocks drop to 16:9; padding that holds an ornament on desktop (a twine line, a margin note) goes when the ornament goes. Use container queries so components respond to the space they get.

## Rules

- NEVER default to centered hero + three equal cards.
- NEVER left-align nothing: body text is left-aligned; center only short standalone statements.
- MUST record each section's rank, archetype and dominant element in the brief.

## Self-check

- Squint test: blur the screenshot. Is one element per screen clearly dominant?
- Are any two adjacent sections built the same way?
- Does the mobile layout look designed rather than stacked?
