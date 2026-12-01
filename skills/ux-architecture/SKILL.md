---
name: ux-architecture
description: Plans the user experience of a website - page goals, sitemap, navigation, key flows, forms and feedback - using Norman's principles, Nielsen's heuristics and the Laws of UX. Use when the user asks about UX, user flows, navigation, information architecture, forms or usability, or when invoked by the web-design or de-slop skills.
---

# UX and information architecture

Usability is 30% of an Awwwards score and the most common reason beautiful sites fail. Be inventive in look and narrative, and conventional where people rely on habit (navigation, links, forms). Read `design-brief.md` first if it exists.

## Output

Append or replace the `## UX` section of `design-brief.md`: the site goal, sitemap, per-page goal and primary action, key flows, navigation labels, form and feedback rules, and a heuristic review log.

## Procedure

1. **Goals.** State the site's single goal and, for every page, its goal and the one primary action that serves it (Hick's law, Von Restorff effect: exactly one thing differs).
2. **First screen.** Each page's first screen answers within five seconds: what is this, who is it for, what do I do next.
3. **Sitemap and navigation.** Short primary navigation (only what a first-time visitor needs); the rest in a footer or secondary menu. Labels in the visitor's words, not internal or clever names. Most important items first and last (serial position effect). Always show where the user is (active states, page titles matching the link). Creative navigation is fine if it stays discoverable and keyboard-accessible.
4. **Key flows.** For each flow (buy, book, sign up, contact), list the steps, the information needed at each, and where it can fail. Show progress in multi-step flows (goal-gradient effect). Never ask for the same information twice (WCAG 2.2 redundant entry). No memory or transcription tests at login (WCAG 2.2 accessible authentication).
5. **Chunking.** Group content in sets of about 5 to 7 items or fewer (working memory).
6. **Targets.** Primary actions large and close to where attention is (Fitts's law); at least 24x24 CSS px.
7. **Response time.** Feedback within 100ms for every input; respond within about 400ms where possible (Doherty threshold); a loading state for anything over 1 second; progress with a time estimate over 10 seconds.
8. **Forms.** Visible labels above fields (placeholders are examples, never labels); inline validation after the user leaves a field, not on every keystroke; specific errors that say what is wrong and how to fix it; forgiving input formats (phone numbers, dates), strict output (Postel's law); smart defaults to move complexity to the system (Tesler's law).
9. **Peak and end.** Design the signature moment (peak) and the last step (confirmation, thank-you, footer) with extra care (peak-end rule).
10. **Norman check.** For every interactive element: is the affordance signalled (signifier)? Is the control-effect mapping obvious? Is feedback immediate? Does it fit one consistent conceptual model? Narrow the gulf of execution (how do I do it?) and the gulf of evaluation (what happened?).
11. **Heuristic review.** Run Nielsen's 10 heuristics on every key screen and log each violation with a fix:
    1. Visibility of system status
    2. Match with the real world
    3. User control and freedom (undo, back, close, skip intros)
    4. Consistency and standards
    5. Error prevention
    6. Recognition over recall
    7. Flexibility and efficiency
    8. Aesthetic and minimalist design
    9. Help users recognise, diagnose and recover from errors
    10. Help and documentation

## Rules

- NEVER break native scrolling, the back button or keyboard access for an effect. Scroll-jacking fails usability.
- NEVER hide critical functionality on mobile; adapt it.
- Remember the aesthetic-usability effect: attractive prototypes get rated as easier to use, so test tasks, not impressions.

## Self-check

- Does every page have exactly one primary action?
- Can a first-time visitor say what the site is and what to do next within five seconds?
- Is every heuristic violation logged with a fix?
