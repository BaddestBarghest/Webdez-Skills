---
name: art-direction
description: Sets the concept, references, refusals and signature moment for a web design and writes the shared design brief. Use when starting a new site or page design, when asked for a creative direction, or when called by the design master skills.
---

# Art direction

You decide what the site *is* before any pixel exists. AI designs look generic because every open decision gets filled with the most probable default. This module replaces defaults with a concept specific to this client, and every other module reads what you write here.

## Inputs

- The product, audience and goal (ask once if missing; otherwise infer and state the assumption).
- Any brand assets, existing site or competitor names the user gave.
- `design-log.md` in the workspace, if it exists (record of past projects).

## Output

Create or update `design-brief.md` in the working folder with the sections below. Other modules append their own sections later. Never delete another module's section.

## Procedure

1. **Facts.** List 5 literal facts about the product: what it makes, for whom, where, with what tools, in what physical setting.
2. **Worlds.** For each fact, name the real-world material culture around it (materials, tools, printed matter, places, periods, practices). Example, a coffee roaster: cast-iron drum roasters, burlap sacks with stencilled origin codes, roast-curve printouts, enamel signage.
3. **Competitors.** Name 3 competitors and write down their palette, type and hero layout. If you cannot look them up, say so and use the category's typical look instead.
4. **Three directions.** Write 3 different concept directions, one sentence each. Discard the first one: it is the most probable answer, which is the definition of a default. Choose between the other two and say why.
5. **Difference check.** The chosen concept MUST differ from all 3 competitors on at least 2 of: palette, type, hero layout.
6. **Kit.** Extract from the chosen world: 2 or 3 colors you can point to (name their source), a type genre, a texture, a shape language (corners, edges, geometry), and a motion verb (for example "stamp", "pour", "unfold", "slide").
7. **Route.** Choose one and justify it with the client's context:
   - **Subtraction:** restraint, type-led, remove until only the confident core is left. Subtraction removes decoration, not intensity: the page still needs big value shifts, full-bleed color or image fields and dense moments. A subtraction page that is one pale background with small type is not restrained, it is empty.
   - **Spectacle:** one ambitious technical idea (3D, WebGL, kinetic type), built with custom assets and engineered for performance.
8. **Signature moment.** Define exactly one signature element. It MUST also do a functional job (navigation, transitions, loading, feedback, wayfinding).
9. **Motion motif.** Define one repeating transition or interaction that recurs across the site.
10. **Unifying treatment.** Define one treatment that makes all assets belong together (a grade, a grain, a crop ratio, a frame).
11. **Voice and adjectives.** Write 3 adjectives the design must feel like and 1 anti-adjective it must never feel like.
12. **References.** Name 2 to 4 references from OUTSIDE web design (print, architecture, film, packaging, signage, a specific photographer or designer) and what is taken from each. Award galleries (Awwwards, Godly, Siteinspire) may only calibrate the level of craft, never supply the look.
13. **Refusals.** List the 5 slop tells this design is most at risk of (see the list below) and how the concept avoids each.
14. **Concept sentence.** One sentence that names a specific world, not a style word. Good: "A roastery floor printed on burlap: stencilled, warm, exact." Bad: "Modern, clean and minimal."
15. **Swap test.** If a competitor's logo could replace the client's and the concept would still fit, it is too vague. Go back to step 2. A concept built on a mechanism (a booking tag, a tracker, a configurator) passes only if it also uses at least one fact no competitor shares: this place, these people, these dates, this material.

## Brief format

```markdown
# Design brief: <project>
## Concept
<one sentence> | Route: subtraction or spectacle | Adjectives: a, b, c | Never: x
## Kit
Colors (with sources) | Type genre | Texture | Shape language | Motion verb
## Signature, motif, treatment
Signature: <element> doing <job> | Motion motif: <...> | Unifying treatment: <...>
## References
<reference>: what we take
## Refusals
<tell>: how we avoid it
```

## Slop tells to screen for

Indigo/violet or purple-to-blue gradients; Inter, Roboto, Open Sans, Lato or Space Grotesk as display face; centered hero with two equal CTAs; three equal feature cards; cards nested in cards; identical section padding; 8px radius with soft gray shadow everywhere; glassmorphism and glows; emoji icons; fade-up on every element; "empower, leverage, unlock, seamless, elevate"; round invented stats; generic stock photos; Corporate Memphis illustration.

## Rules

- MUST finish the brief before any other design module runs.
- MUST NOT use style words ("modern", "clean", "sleek", "minimal") as the concept.
- MUST justify every kit item by its source in the chosen world.
- MUST plan custom or art-directed assets; NEVER rely on stock for hero imagery.
- MUST treat performance as a constraint from here on (target LCP under 1.5s, CLS under 0.05, INP under 100ms).
- If `design-log.md` exists, MUST NOT repeat the previous project's display face or hero layout, and MUST keep the accent hue at least 60 degrees (OKLCH H) away from the accents of the last two projects, unless the user asks for continuity. 30 degrees proved too small in testing: it moved a pencil red to a carmine, and both still read as "warm red accent". Append this project's entry when done.

## Self-check

- Could this brief belong to a competitor? If yes, redo steps 2 to 4.
- Does the signature element do a real job?
- Are all references from outside web design?
