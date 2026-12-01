---
name: web-design
description: Designs a website, landing page or page from scratch so it looks hand-made, not AI-generated, by running the design modules in order. Use whenever someone asks to design a site, page, landing page, portfolio or web UI.
---

# Web design (master)

This skill runs the design modules in a fixed order. It writes no code. Each module appends its own section to `design-brief.md`. The final output is a complete brief that `design-export` can package.

## Before you start
1. Look for `design-brief.md` in the working folder. If it exists, read it and resume at the first module whose section is missing. Do not redo finished sections unless the user asks.
2. Look for `design-log.md`. If it exists, read the last five entries. The new direction MUST differ from each of them in at least two of: route, primary typeface, dominant hue, layout archetype, signature element. The accent hue MUST sit at least 60 degrees from the last two projects' accents (see art-direction).
3. Collect the facts: what the thing is, who it is for, the one action a visitor should take, real content (names, numbers, product facts), constraints (brand assets, stack, deadline). If a fact is missing, ask once, in one message. If the user is away, write a labelled assumption into the brief and continue.

## Pipeline
Run the modules in this order. Do not skip a stage. Do not run a later stage before an earlier one is written.

| Stage | Module | Writes |
|---|---|---|
| 1 | `art-direction` | Concept, route, signature, motif, treatment, refusals |
| 2 | `color-system` | OKLCH palette, roles, contrast results |
| 2 | `typography-system` | Families, scale, named styles |
| 2 | `imagery-texture` | Image inventory, treatment, icon rules |
| 2 | `copy-voice` | Voice, headlines, microcopy |
| 3 | `ux-architecture` | Goals, navigation, flows, forms |
| 3 | `layout-composition` | Grid, section order and archetypes, spacing |
| 4 | `component-craft` | Component inventory, radii, states |
| 4 | `motion-choreography` | Easing tokens, durations, motion script |
| 5 | `design-quality-gates` | Pass/fail per gate, routed fixes |

Stage 5 renders a throwaway mockup for the visual tests (see `design-quality-gates`, Gate 5). It is evidence for the checks, never part of the output.

Stage 2 modules can run in any order among themselves, but each one MUST read the art-direction section first and obey its refusals.

## Rules
- Use the concept sentence from art-direction as the tie-breaker for every later decision. When two options both pass, pick the one that serves the concept.
- NEVER let a later module silently change an earlier decision. If a module needs a change upstream, note it as "Change request: <module>: <what and why>", go back, make the change in that module's section, and re-run the modules that depend on it.
- When `design-quality-gates` fails a check, send the failure to the module that owns it (the gates table names the owner). Fix it there. Re-run only the gates that failed.
- Stop after two full gate loops. If a gate still fails, report it to the user with the reason instead of looping.
- Keep everything in `design-brief.md`. Do not scatter decisions across chat messages.

## Finish
1. Append one line to `design-log.md`: date, project, route, primary typeface, dominant hue (OKLCH H), layout archetype of the hero, signature element.
2. Tell the user in a few sentences: the concept sentence, the signature element, and any gate that is still open.
3. Offer `design-revise` for feedback rounds and `design-export` to package the design for another session. Do not build the site here.
