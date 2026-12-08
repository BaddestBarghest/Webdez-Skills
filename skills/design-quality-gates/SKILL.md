---
name: design-quality-gates
description: Audits a web design, screenshot or front-end code for AI-slop tells, accessibility (WCAG 2.2 AA and APCA), performance budget and visual hierarchy, scores it, and routes each failure to the design module that owns it. Use when the user asks to review, audit, critique or check a design for looking AI-generated, or when invoked by the web-design or de-slop skills.
---

# Quality gates

Judges and users forgive a plain section; they don't forgive a site with no point of view, or one that breaks. This module finds problems and sends each to the module that owns it. It does not redesign anything itself.

## Inputs

Any of: `design-brief.md`, a screenshot or URL, front-end code. Use everything available; say which checks could not run.

## Output

A report (and the `## QA log` section of `design-brief.md` if it exists): pass or fail per gate, each finding with evidence, its owning module, and a specific fix.

## Gate 1: Slop tells

Count the tells present. 3 or more fails the design.

| Tell | Owner |
|---|---|
| Indigo/violet/purple accent or purple-to-blue gradient without a reason | color-system |
| Pure #000/#fff, untinted grays, gray text on colored backgrounds | color-system |
| Gradient text on headlines; neon or glow on dark by default | color-system |
| Inter/Roboto/Open Sans/Lato/Arial/Space Grotesk as display face | typography-system |
| Timid scale (display under 3x body), uniform weights, Title Case everywhere | typography-system |
| Centered hero with eyebrow pill and two equal CTAs | layout-composition |
| Three (or more) identical feature cards; cards nested in cards | layout-composition |
| Identical padding on every section; everything centered | layout-composition |
| Same radius on everything, generic soft shadows, glassmorphism, thick colored left border on cards | component-craft |
| Missing hover/focus/active/disabled/loading/empty/error states | component-craft |
| Emoji icons, mixed icon sets, an icon tile above every heading | imagery-texture |
| Generic stock photos, Corporate Memphis figures, decorative 3D blobs | imagery-texture |
| Fade-up on every element, `ease`/linear easing, bounce on layout, multiple parallax effects | motion-choreography |
| Filler verbs (empower, leverage, unlock, seamless, elevate), round invented stats, placeholder testimonials, lorem ipsum | copy-voice |
| No concept: the swap test fails | art-direction |
| Sleek but boring: one pale background, sparse sections, no fields | layout-composition, color-system |
| Default header: wordmark plus links in the body face, nothing from the kit | component-craft |
| Useless text: echo headline/subhead, section announcers, recap CTA box, card text restating its title, slots over word budget | copy-voice |
| Telling text: helper or hint lines, "Optional" tags, eyebrow + subtitle over a title, bylines on the owner's own page, "Unknown" defaults, fill counts on optional content | copy-voice |
| "Click to edit" or other instructions where a visual cue belongs; editable items with no cue | component-craft |
| AI vocabulary or stock phrases (delve, testament, seamless, "Whether you're…", "Not just X, it's Y") | copy-voice |

## Gate 2: Code lint (when code is available)

```bash
#!/usr/bin/env bash
# slop-lint: run from the project root; each hit must be justified in the brief
SRC="${1:-src}"
INC=(--include=*.css --include=*.scss --include=*.html --include=*.jsx --include=*.tsx --include=*.vue --include=*.svelte --include=*.astro)
chk() { echo "== $1"; grep -rEnI "${INC[@]}" "$2" "$SRC" | head -20; }
chk "Default fonts"        'font-family[^;]*(Inter|Roboto|Open Sans|Lato|Arial|Space Grotesk)|font-(inter|roboto)'
chk "Indigo/violet/purple" '(indigo|violet|purple)-[0-9]{2,3}|#(6366f1|4f46e5|8b5cf6|7c3aed|a855f7)'
chk "Gradient text"        'bg-clip-text|background-clip:\s*text'
chk "Layout animation"     'transition[^;]*(width|height|margin|padding|grid-template|top|left|all)|transition-all'
chk "Pure black/white"     '#(000|fff)(000)?\b|bg-white|bg-black|text-black'
chk "Default ease"         'transition:[^;]*[ :,]ease([ ,;}]|$)|animation:[^;]*[ :,]ease([ ,;}]|$)'
chki() { echo "== $1"; grep -rEniI "${INC[@]}" "$2" "$SRC" | head -20; }   # case-insensitive
chki "AI vocabulary"       '\b(delv(e|es|ed|ing)|tapestry|testament|underscor(e|es|ing)|showcas(e|es|ing)|boasts?|intricac(y|ies)|intricate|meticulous(ly)?|pivotal|crucial|vibrant|realm|landscape|interplay|garner(ed|s)?|bolster(ed|s)?|foster(s|ing)?|enhanc(e|es|ing)|enduring|align(s)? with|resonat(e|es) with|embark|nestled|in the heart of|groundbreaking|advancements|surpass(es|ing)?|valuable insights|additionally|moreover|furthermore)\b'
chki "Marketing filler"    '\b(empower|leverag(e|es|ing)|unlock|elevat(e|es|ing)|seamless(ly)?|revolutioni[sz](e|ing)|reimagin|redefin|transform(ed|ative)|transform (your|the|how)|cutting-edge|state-of-the-art|next-level|game-?chang(er|ing)|supercharg|streamlin|harness|robust|effortless(ly)?|hassle-free|unparalleled|world-class|best-in-class|innovative|solutions?|ecosystem|synergy|holistic|curated|all-in-one|one-stop|peace of mind|ai-powered)\b'
chki "Stock phrases"       "(in today.s|whether you.re|say goodbye to|imagine a world|look no further|join thousands|ready to [a-z]+|it.s time to|your journey|dive in|and so much more|(serves|stands) as|not just|more than just|it.s not [^.<]{1,40}\. it.s|here.s how|let.s take a look|everything you need|why choose|we believe|our mission)"
echo "== Em dashes in copy (more than 1 per page needs a reason): $(grep -rho "${INC[@]}" '—\|&mdash;' "$SRC" | wc -l)"
echo "== Centered text count (each hit needs a reason): $(grep -rEo "${INC[@]}" 'text-center|text-align:\s*center' "$SRC" | wc -l)"
chk "Global centering"     '(^|[},]\s*)(html|body|main|section|header|\.container|\.wrapper)\s*\{[^}]*text-align:\s*center'
echo "== Title Case headings (3+ capitalised words in a row)"
grep -rEnoI "${INC[@]}" '<h[1-3][^>]*>[^<]*' "$SRC" | grep -E '>[^<]*\b[A-Z][a-z]+ [A-Z][a-z]+ [A-Z][a-z]+' | head
echo "== Emoji in markup"; LC_ALL=C.UTF-8 grep -rPnI "${INC[@]}" '[\x{1F300}-\x{1FAFF}\x{2600}-\x{27BF}]' "$SRC" | head
```

## Gate 3: Accessibility (WCAG 2.2 AA floor)

- Contrast: WCAG 2 AA (4.5:1 body, 3:1 large text and UI) AND APCA (Lc 75 body minimum) in every theme; dark themes always checked with APCA.
- Targets at least 24x24 CSS px; visible focus never hidden by sticky elements; a non-drag alternative for drags; full keyboard path; semantic HTML; alt text with purpose.
- Motion: reduced-motion equivalents exist; auto motion over 5 seconds can be paused; no flashing over 3 per second.
- Run axe (or equivalent) when code runs; fail on any AA violation.

## Gate 4: Performance

Budget: LCP under 1.5s, CLS under 0.05, INP under 100ms, page weight under about 3MB, 60fps animation on a mid-range phone. Run Lighthouse when code runs; otherwise flag likely risks (unoptimised hero media, heavy WebGL without a mobile fallback, unsubset fonts).

## Gate 5: Visual tests (screenshots at 1440px and 390px)

If there are no screenshots and no running site, render a throwaway mockup first:
1. Write ONE static file, `mockup/index.html`, from `design-brief.md` only. Use only values the brief defines. If you need a value it doesn't have (a color for a role on a dark field, a gap size), stop and add it through the owning module first; an improvised value in a mockup becomes an unexplained value in the handoff. Then write it with inline CSS, the brief's tokens as custom properties, real copy, placeholder boxes for images that don't exist yet, at the right ratio, in a mid value of the palette with the slot ID and subject written inside (flat gray boxes make every mockup look dull and hide whether the page has enough image weight), the hero and every section in order. No JavaScript, no framework, no build step.
2. Screenshot it with a headless browser at 1440x900 and 390x844, full page:
   `google-chrome --headless=new --hide-scrollbars --window-size=1440,900 --screenshot=desk.png file://$PWD/mockup/index.html` (repeat at 390,844; for full-page height, raise the window height to the page height).
   Headless Chrome lays out at 500px minimum when it isn't taking a screenshot (`--dump-dom`), so check horizontal overflow at 390px by comparing `scrollWidth` with `clientWidth`, not with 390.
3. Make the grayscale and blurred copies (for example `PIL.ImageOps.grayscale` and `ImageFilter.GaussianBlur(8)`) and look at all of them.
4. Run the tests below on the images. Route findings to the owning module and fix them in the brief, then re-render.
5. The mockup is evidence, not a deliverable. NEVER hand it off, export it or treat it as the build. Delete or ignore `mockup/` after the gates pass.


- **Grayscale:** hierarchy still clear without color.
- **Squint:** blurred, exactly one element per screen dominates.
- **Swap:** with a competitor's logo, does the page still work? If yes, art direction failed.
- **Hand:** cover all helper text. If the screen is still usable, that text was telling; cut it. Then check editable and clickable items still show it. Owner: copy-voice and component-craft.
- **Five-second:** from the first screen alone, can you say what it is, who it's for and what to do next?
- **Mobile:** designed, not stacked.
- **Boring:** shrink the full-page screenshot to 300px wide. Fail if any of these hold: the whole page sits on one background value; no section uses a full-bleed color or image field; two open sections sit next to each other; more than half of the first screen is empty. The squint test rewards one dominant element, which an empty page passes too, so always run this test with it. Owner: layout-composition and color-system.

## Gate 6: Usability

Run Nielsen's 10 heuristics on key screens (see ux-architecture). Beware the aesthetic-usability effect: polish makes people rate a design as easier to use, so judge task completion, not impressions.

## Rules

- MUST give evidence for every finding (a selector, a screenshot region, a quote).
- MUST route every finding to its owning module with a specific fix.
- MUST state which gates could not run and why.
- Final question: "Would a designer immediately guess an AI made this?" If yes, name the causes.
