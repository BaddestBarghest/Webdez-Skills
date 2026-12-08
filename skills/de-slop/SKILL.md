---
name: de-slop
description: Finds and removes the tells that make an existing website or design look generic or AI-generated, then fixes them through the right design modules. Use when a site looks generic, templated or AI-made and should be fixed.
---

# De-slop (master)

This skill takes an existing design and makes it look intentional. It diagnoses first, then repairs through the modules that own each problem. It does not rebuild from zero unless the diagnosis says the concept itself is missing.

## Inputs
Any of: screenshots (1440px and 390px wide if possible), a URL, source code, an existing `design-brief.md`. If you only have a URL and cannot load it, ask for screenshots.

## Procedure
1. **Diagnose.** Run `design-quality-gates` on what you have. Record every slop tell, every failed check, and its owning module. Run the code lint when code is available.
2. **Recover the brief.** If there is no `design-brief.md`, write one from the existing design: what the site is, who it is for, the main action, and the current palette, fonts, layout and motion as they are. Mark this section "As found".
3. **Find what is worth keeping.** List the two or three things in the current design that are specific to this brand (a real photo, a strong product fact, a logo shape, a color the brand owns). These survive every change.
4. **Decide the depth.**
   - Five or fewer tells and a clear concept: repair in place (step 5).
   - More tells, or no idea anyone could name in one sentence: run `art-direction` first to set a concept, keeping the items from step 3, then repair.
5. **Repair through owners.** Group the findings by owning module. Run each owning module only for its findings, in pipeline order: art-direction, then color, typography, imagery, copy, then UX and layout, then components and motion. Each module writes its section of the brief as "Revised".
6. **Subtract.** Make one pass that only removes: decorative gradients, glows and blobs with no job, extra cards, duplicate CTAs, icon rows that repeat the headline, entrance animations on every block, filler words, helper and hint text the design could show instead. When in doubt, delete it and see whether the page gets worse.
7. **Re-check.** Run `design-quality-gates` again. Fix any new failure through its owner. Stop after two loops and report what is still open.

## Rules
- NEVER swap one default for the next default (Inter for Space Grotesk, indigo for teal, fade-up for slide-in). Each replacement MUST come from the module's procedure and the concept, not from a list of "less common" choices.
- NEVER add a new effect to cover a weak section. Fix the content or the hierarchy first.
- Keep the user's real content. Rewrite copy only where `copy-voice` flags it.
- Each change MUST name the tell it removes. A change with no tell attached gets reverted.

## Report
Give the user a short before/after table: tell found, owner module, what changed. Then name what was kept and why, and any open gate. Offer `design-revise` for further feedback rounds, and `design-export` if they want the revised design handed to another session.
