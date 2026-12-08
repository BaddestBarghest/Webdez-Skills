---
name: component-craft
description: Specifies custom web components with full state matrices, signifiers, button hierarchy, concentric corner radii, focus rings, skeletons and microinteractions, and restyles library defaults to the design tokens. Use when the user asks to design a button, form, card, nav, modal, table or other component, or when invoked by the web-design or de-slop skills.
---

# Component craft

Slop ships the happy path with library defaults. Crafted components have every state designed, clear signifiers, consistent geometry and feedback within 100ms. Read `design-brief.md` first (kit shape language, color, typography, motion).

## Output

Append or replace the `## Components` section of `design-brief.md`: the radius scale, and one spec per component (anatomy with tokens, variants, state matrix, microinteractions, content rules, accessibility).

## Procedure

1. **Inventory.** List every component the pages need, always including the header and the footer. The header is the first thing seen on every page: give it at least one element from the brief's kit (the shape language, the motif, a texture or a type treatment), not just a wordmark in the text face and links in the body font. For each library component (select, dialog, toast, tooltip, chart, date picker), plan a restyle to the tokens. NEVER ship a library default.
2. **Radius scale.** Take the radius personality from the brief's shape language (0 to 2px for editorial, technical or brutalist; larger for soft or friendly brands). Define a small scale (none, sm, md, lg, full) and assign each step to a kind of element. Reserve `full` (pill) for a few element types (buttons, tags, toggles). Mix sharp and round only on purpose (for example square images, rounded controls). NEVER one radius on every element.
3. **Concentric corners.** For any element nested inside a rounded parent:

   `r_inner = max(0, r_outer - d)`, where d is the padding, border or inset between the edges.

   - A 24px card with 8px padding holds a 16px child; a 12px card with 16px padding holds a square child.
   - For anything drawn OUTSIDE an element (a ring made with box-shadow or a pseudo-element), add instead: r + offset. Native `outline` with `outline-offset` follows the radius in current browsers.
   - With different horizontal and vertical padding, use an elliptical radius: `border-radius: calc(R - px) / calc(R - py)`.
   - For 45-degree chamfered (clipped) corners the inset shrinks the cut by less: `c_inner = max(0, c_outer - 0.586 * d)` (0.586 = 2 - sqrt 2). A 14px chamfer with 20px padding holds a 2px chamfer.
   - The rule only binds a child that sits in the parent's corner. A child in the middle of an edge takes its own radius from the scale.
   - NEVER give a parent and its child the same radius.
   - `corner-shape: squircle` is allowed as an enhancement, with a normal radius fallback; check browser support at build time.
4. **State matrix.** Before styling, fill a matrix for each component. Every cell gets a spec or an explicit "n/a":

   | Component | Default | Hover | Focus-visible | Active | Disabled | Loading | Empty | Error |
   |---|---|---|---|---|---|---|---|---|

   Data views always need empty (explain what goes here and offer the first action), loading and error states.
5. **Signifiers.** Every interactive element must look interactive without hovering (touch devices have no hover). An unusual interaction must be understandable within two seconds without instructions.
   - Show state and affordance instead of explaining them: a fade, highlight, filled icon or disabled look beats a sentence describing it.
   - Editable text gets a dashed underline and a pencil; an editable picture gets a camera badge; both get a hover color. NEVER a "Click to edit" label.
   - After cutting helper text, check the user can still tell what's editable or clickable. If not, add a visual cue, not the text back.
   - An action that lives in a footer bar on its own moves to an icon in the corner (envelope, bookmark, ⋯) with an accessible label. One primary action per item, the rest behind ⋯.
   - Don't build a mini version of another page inside a component (an inline message form in a card); link to the page that owns the job.
   - Open an editor directly with the first field focused. NEVER an intro screen ("Who are they?") in front of it.
6. **Hierarchy.** One primary action per view. Secondary, ghost and text-link styles for the rest. NEVER make every button primary. NEVER two equal-weight CTAs side by side. If the hero holds the primary action, the header's copy of it is styled secondary, so the first screen has one primary.
7. **Focus.** Visible `:focus-visible` on everything interactive, at least 2px, in a color that passes 3:1 against its surroundings, never hidden by sticky headers.

   ```css
   .btn:focus-visible { outline: 2px solid var(--color-action); outline-offset: 3px; }
   ```

8. **Targets.** At least 24x24 CSS px (WCAG 2.2); primary actions larger and within easy reach.
9. **Loading.** Skeletons with the exact size of the real content (no layout shift), not spinners alone. Show a loading state for anything over 1 second, and progress with a time estimate beyond 10 seconds.
10. **Microinteractions.** Spec each as trigger (user or system), rules (what happens), feedback (what the user sees, hears or feels, within 100ms), and loops and modes (behaviour over time and changed conditions). Ask: will this still feel good the thousandth time?
11. **Overlays.** Prefer inline expansion, drawers or page transitions over modals. Destructive actions get undo (better) or confirmation.
12. **Disabled buttons** explain why (tooltip or helper text).
13. **Content rules.** Character limits, truncation, long names, missing images, zero and huge numbers. Empty optional fields and tabs are hidden, not shown as "Nothing here yet"; empty dropdowns look empty, not "Unknown".
14. **Accessibility.** Semantic HTML first (button, a, input, label, headings, landmarks); ARIA only for gaps; full keyboard path; a non-drag alternative for any drag interaction.

## Rules

- NEVER nest cards; NEVER a thick colored left border on rounded cards; NEVER generic `0 4px 6px rgba(0,0,0,.1)` shadows (tint shadows with the background hue).
- NEVER glassmorphism or glow as a default surface.
- NEVER hover-only interactions.

## Self-check

- Is every cell of every state matrix filled?
- Do nested corners look concentric?
- Is there exactly one primary action per view?
- With every hint and label covered, can you still tell what's editable and clickable?
- Does a strip, footer or header hold only one small thing? Fold it into what's already there.
