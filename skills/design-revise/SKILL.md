---
name: design-revise
description: Revises an existing web design from feedback (too boring, bland header, cluttered mobile, odd color) or runs a full craft pass, fixing causes through the design modules. Use when someone reviews a design and wants changes.
---

# Design revise (master)

This skill turns feedback into fixes that last. Every complaint has a cause in one module, and often a gap in that module's rules. Fix the design, then fix the rule, so the next design doesn't need the same note.

## Inputs
`design-brief.md`, the latest mockup or page, and its screenshots at 1440px and 390px. If there are no screenshots, render them first (see `design-quality-gates`, Gate 5). The feedback itself: a message, a comment pinned to a spot on a screenshot, or "do a craft pass".

## Procedure

### A. Targeted feedback
1. **Look before you answer.** Render or open the screenshot at the width the feedback is about. Crop the area. If the comment has a position, find the element at that spot.
2. **If it's a question, answer it first.** "Why does this line extend so far?" gets the reason and two or three options with a recommendation. Change nothing until the person picks, unless the fix is obvious and reversible.
3. **Name the cause in one sentence.** Example: "The statement band and the tag share a color, so the tag loses its edge."
4. **Find the owner and the gap.** Which module made this choice (use the owner column in the `design-quality-gates` slop table)? Did a rule allow it, or did no rule cover it? Write it down: "Owner: layout-composition. Gap: no rule that overlapping surfaces must differ."
5. **Fix through the owner.** Change the owner's section of the brief, then the mockup. Use only values the brief defines; if a new value is needed (a color role on a dark field, a spacing step), add it to the module's section first. NEVER improvise a value in the mockup.
6. **Re-render both widths.** Look at the changed area and the whole page. A fix at 1440px often breaks 390px.
7. **Re-run the gates that touch the change**, plus the boring test and the mobile test, every time.
8. **Patch the skill.** Add the missing rule to the owner module so the next design avoids it. Keep the rule general: "overlapping surfaces must differ in value", not "don't put the tag on the band".
9. **Keep everything in sync.** Update `design-brief.md`, the handoff and the tokens if they exist, then re-validate the tokens (aliases resolve, every token has a description).

### B. Full craft pass
When asked to "revise the page" or "apply everything", audit area by area against the modules, then fix in pipeline order. Check at least:
- **Typography:** caps tracking 5 to 12%; `text-wrap: balance` and `pretty`; real quotes, apostrophes and arrows; tabular figures in data; optical alignment of large headlines; line limits at both widths.
- **Color:** every field has its full role set; no value outside the tokens; contrast computed for every pair.
- **Layout:** proximity (actions sit next to the text they belong to); no repeated archetype in adjacent sections, and no two sections built the same way without a reason; every gap on the spacing scale; no duplicated information.
- **Signature:** finished and doing its job, not a static picture of it; visible in the first screen on the spectacle route.
- **Annotations:** every callout's leader starts on the target's outer edge (a scallop tip, never inside the shape), shows 20px+ and its bubble sits in clear space, so each number points at exactly one thing.
- **Motion:** the load order is right (check a mid-animation frame, not just the end); stagger by explicit index; reduced motion shows the finished state; only opacity and transform animate.
- **Components:** hover, focus-visible, active and disabled states; skip link; targets at least 24px (44px for primary); keyboard path; Esc closes what it opened.
- **Copy:** read every line against the voice traits, especially the anti-traits (smug, salesy, cute).
- **Mobile:** subtraction rules from `layout-composition`.
- **Tooling sanity:** if the lint flags your own tokens or misses a known bad sample, fix the lint before trusting it. Headless Chrome lays out at 500px minimum outside screenshot mode; check overflow as `scrollWidth` against `clientWidth`.

## Rules
- NEVER answer "it's boring" by adding effects. Look for missing value contrast, missing fields, sparse sections and an unused signature first.
- Make the change that was asked for. NEVER stretch an ask into a redesign; ask before big changes.
- NEVER change what the person praised. If a fix would touch it, say so first.
- One cause per fix. If a single comment has two causes, fix and report them separately.
- Each fix MUST be visible in a re-rendered screenshot before you report it.
- If the feedback is a taste call with two valid readings, pick the one that fits the concept sentence, do it, and say which reading you chose.

## Report
Lead with the result and a screenshot. Then, per fix: what was wrong, why (the cause), what changed, and the skill rule added. Keep it to what the person needs: no replay of the steps. Lead with what changed, in a few short lines. No essays.
