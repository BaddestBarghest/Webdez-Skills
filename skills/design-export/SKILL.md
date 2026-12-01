---
name: design-export
description: Packages a finished web design into a self-contained handoff (spec plus DTCG design tokens) another session can build from without guessing. Use to export, hand off or transfer a design to another session or team.
---

# Design export (master)

This skill turns `design-brief.md` into a handoff that a separate session can build from exactly. It writes no site code. Building happens elsewhere.

## Inputs
`design-brief.md` with every module section filled in, and the latest `design-quality-gates` result. If a section is missing, stop and run that module (or the `web-design` skill) first. If a gate is open, export anyway but list it under "Open issues".

## Output
Write two files into a `handoff/` folder:
- `design-handoff.md`: the spec, readable on its own.
- `design.tokens.json`: every value, in DTCG 2025.10 format.
Optionally, a third file `theme.css` with a Tailwind v4 `@theme` block, only if the brief names Tailwind as the stack.

## Procedure
1. **Freeze the values.** Pull every concrete value from the brief: colors, font families and weights, type sizes, spacing steps, radii, shadows, borders, durations, easing curves, breakpoints, z-index layers. If a value is described but not given a number, set the number now and note it.
2. **Write the tokens in three tiers.**
   - Primitive: raw values. `color.clay.500`, `space.6`, `duration.300`.
   - Semantic: roles that point at primitives. `color.surface.base: "{color.clay.50}"`, `color.text.muted`, `motion.ease.enter`.
   - Component: only where a component differs from the semantic layer. `button.primary.bg`.
   Use `$value`, `$type` and `$description` on every token. Colors in OKLCH (`"colorSpace": "oklch"`). Easing as `cubicBezier` arrays of four numbers. Durations as `{ "value": 200, "unit": "ms" }`. Put each token's usage rule in `$description` ("Body text on surface.base only. Never on accent.").
   Fluid values have no DTCG type (there is no `clamp()`). Store the minimum as the `$value` and put `minSize`, `maxSize`, `minViewport` and `maxViewport` under `$extensions` in a reverse-domain key, and explain how to rebuild the `clamp()` in the handoff.
   Themes: keep primitives and the light theme in `design.tokens.json`. Put the dark theme in `design.dark.tokens.json`, which overrides only the semantic tier and points at the same primitives.
3. **Validate the file.** Parse it as JSON. Check that every alias `{group.token}` resolves, including aliases nested inside composite values (typography, shadow, border) and in the theme files, that there are no cycles, and that every color pair the brief lists as text-on-background still meets its contrast target.
4. **Write `design-handoff.md`** with these sections, in this order:
   1. **Concept**: the concept sentence, route, signature element and what it does, motion motif, unifying treatment.
   2. **Refusals**: the full refusal list from art-direction, plus the slop tells the gates checked. Write each as "NEVER ...".
   3. **Foundations**: a short table per area (color roles, type styles, spacing, radius, elevation, motion) naming the token for each role. No raw values here; point at tokens.
   4. **Pages**: for each page, sections top to bottom. Per section: purpose, archetype, grid placement (named grid lines), content (real copy, not lorem), images by slot ID, responsive change at each breakpoint, motion cue from the motion script.
   5. **Components**: per component: anatomy, variants, the full state matrix (default, hover, focus-visible, active, disabled, loading, error, empty where relevant), token per part, radius with concentric rule (inner = max(0, outer − padding)), sizes and hit targets, keyboard and screen reader behavior, content limits.
   6. **Motion script**: each animation with trigger, property, from and to, duration token, easing token, delay or stagger, and its reduced-motion replacement.
   7. **Assets**: every image slot with ID, aspect ratio, subject, treatment, alt text, source or generation prompt, format and sizes. Icon set and stroke rules.
   8. **Copy**: voice traits, all headlines and microcopy as final strings, banned words.
   9. **Acceptance checks**: the gates the builder must re-run (contrast pairs, LCP < 1.5 s, CLS < 0.05, INP < 100 ms, keyboard path, 390px screenshot, slop lint).
   10. **Open issues**: anything unresolved, with the owning module.
5. **Write the builder instructions** at the top of `design-handoff.md`, word for word:
   - "Build from this file and design.tokens.json only. Do not invent values."
   - "NEVER type a raw color, size, radius, duration or curve that a token covers. Reference the token."
   - "If something is not specified, ask or mark it as a gap. Do not fill it with a framework default."
   - "Obey every line under Refusals."
   - "Run the Acceptance checks before calling the build done."
6. **Self-test the handoff.** Read `design-handoff.md` as if you had no other context. For each page section and each component, ask: could a builder make this without asking a question? Fix every "no". Search the file for "TBD", "etc.", "similar to", "as needed" and replace each with a real value or move it to Open issues.

## Rules
- NEVER include the throwaway mockup from the quality gates in the handoff. Its screenshots may go in Acceptance checks as the reference look.
- The handoff MUST stand alone. No references to this chat, to earlier messages, or to files that are not in `handoff/`.
- Use final copy and real content. Placeholder text is a gap, and gaps go in Open issues.
- One source of truth per value. If a value appears in prose, it must name its token.
- Do not write components, pages or framework code. A Tailwind `@theme` block is the only code allowed, and it MUST start with `--color-*: initial;` so framework default colors cannot leak in.

## Finish
Tell the user where the files are and how to use them: start the new session, attach the `handoff/` folder, and tell it to follow the builder instructions at the top of `design-handoff.md`.
