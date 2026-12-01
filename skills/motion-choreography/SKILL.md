---
name: motion-choreography
description: Designs web motion from the design brief - purpose, easing curves (cubic-bezier and springs), durations, choreography, scroll and page transitions, performance and reduced motion - and writes a motion script. Use when the user asks about animation, easing, transitions, scroll effects or micro-interaction motion, or when invoked by the web-design or de-slop skills.
---

# Motion choreography

Motion should carry information (what changed, where it came from, what to look at). Its character comes from two choices: the easing curve and the duration. Slop uses `ease` and fade-up everywhere. Read `design-brief.md` first (route, motion verb, signature moment, motion motif).

## Output

Append or replace the `## Motion` section of `design-brief.md`: easing and duration tokens, the motion script (one line per moment), the signature moment and motif specs, and the reduced-motion version of each line.

## Background: reading a cubic bezier

`cubic-bezier(x1, y1, x2, y2)` runs from (0,0) to (1,1); x is time, y is progress. x1 and x2 MUST stay within 0 to 1 or the declaration is dropped. y may go outside 0 to 1: above 1 overshoots, below 0 anticipates. Steep means fast, flat means slow. Ease-out is steep then flat (arrives fast, settles); ease-in is the opposite.

## Procedure

1. **Purpose.** For every motion, state its purpose: feedback, orientation and continuity, attention, or personality. Delete any motion without one.
2. **Easing family.** Pick one family for the brand from the concept, and define it as tokens:

   | Feel | Family | ease-out (enter) | ease-in (exit) | ease-in-out (move) |
   |---|---|---|---|---|
   | Calm, precise | Cubic | .215,.61,.355,1 | .55,.055,.675,.19 | .645,.045,.355,1 |
   | Confident, premium | Quart | .165,.84,.44,1 | .895,.03,.685,.22 | .77,0,.175,1 |
   | Confident, premium | Quint | .23,1,.32,1 | .755,.05,.855,.06 | .86,0,.07,1 |
   | Dramatic, cinematic | Expo | .19,1,.22,1 | .95,.05,.795,.035 | 1,0,0,1 |
   | Playful | Back (overshoot) | .34,1.56,.64,1 | small elements only | |

   Material's tested references: standard .4,0,.2,1; decelerate .0,0,.2,1; accelerate .4,0,1,1; M3 emphasized decelerate .05,.7,.1,1.
3. **Direction.** Ease-out for entrances, ease-in for exits, ease-in-out for on-screen moves. Exception: an impact (a stamp, a drop, a slam) is an entrance that accelerates into contact, so it uses ease-in, followed by a short settle on the parent (follow-through). NEVER the CSS keyword `ease`; `linear` only for constant motion (spinners, marquees, progress).
4. **Springs.** Use springs (mass, stiffness, damping) for drag, gestures and anything the user can interrupt; use bezier curves for choreographed sequences. In CSS, approximate springs with `linear()` (Chrome/Edge 113+, Firefox 112+, Safari 17.2+), generated with a linear easing generator.
5. **Durations.** Scale with distance and size. Web UI transitions 150 to 200ms; hover and press feedback 100 to 200ms; exits about 70% of entrances; anything over 400ms feels slow for UI and must be justified as a watched brand moment (page-load sequence, signature reveal).
6. **Signature moment.** Build it around the brief's motion verb. Spend the motion budget there.
7. **Stagger by explicit index.** Give each staggered element its own delay (an inline `--i` or a class per position). NEVER stagger with `:nth-of-type` or `:nth-child` inside SVG or mixed content: they count every element of that tag, so the order silently breaks.
8. **Page load.** One sequence, at most 5 elements, 60 to 80ms stagger, finished within about 900ms.
9. **Choreography.** One focal motion at a time (staging). The lead element moves first, supporting elements follow (follow-through). Consistent spatial model: what enters from the right leaves to the right. Morph shared elements (thumbnail to detail) instead of fading one out and another in.
10. **Motion motif.** Implement the brief's motif and reuse it across the site.
11. **Scroll and page transitions.** Scroll-driven animations with `animation-timeline: scroll()` or `view()` and `animation-range` (declare `animation` before `animation-timeline`); end ranges early so elements settle. Cross-document view transitions as progressive enhancement (Chrome/Edge 126+, Safari 18.2+, partial Firefox). GSAP ScrollTrigger for complex narratives.
12. **Write the motion script.** One line per moment: trigger, element, property, from, to, duration token, easing token, reduced-motion fallback.
13. **Performance.** Animate only `transform` and `opacity`. Use FLIP or view transitions for layout changes. `will-change` only just before animating. Target 60fps on a mid-range phone.
14. **Accessibility.** Every animation has a reduced-motion equivalent (a fade or instant change, not lost feedback). Wrap scroll-driven, parallax, zoom and other wide-field motion in `@media not (prefers-reduced-motion)`. Anything moving automatically for more than 5 seconds needs pause, stop or hide (WCAG 2.2.2). Never flash more than 3 times per second.

## Token template

```css
:root {
  --ease-enter: cubic-bezier(0.23, 1, 0.32, 1);
  --ease-move:  cubic-bezier(0.86, 0, 0.07, 1);
  --ease-exit:  cubic-bezier(0.755, 0.05, 0.855, 0.06);
  --dur-fast: 160ms; --dur-base: 240ms; --dur-slow: 520ms;
}
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: 1ms !important; animation-delay: 0ms !important; transition-duration: 1ms !important; }
}
```

## Rules

- NEVER fade-up every element on scroll.
- NEVER animate width, height, max-height, `grid-template-rows`/`-columns`, top, left, margin, padding or `all`. To reveal a panel, show it at full size and animate opacity and transform, or draw its contents on.
- NEVER more than one parallax effect per page.
- NEVER bounce or elastic on layout or text.

## Self-check

- Does every line in the script have a purpose?
- Is the motion budget concentrated on the signature moment?
- Does the reduced-motion version still give feedback?
