---
name: copy-voice
description: Defines a brand voice and writes concise, scannable, objective web copy - headlines, page structure and microcopy - free of AI-writing tells. Use when the user asks for website copy, headlines, CTAs, microcopy, tone of voice or to make copy sound less AI-written, or when invoked by the web-design or de-slop skills.
---

# Copy and voice

Copy is what people came for and the fastest AI tell. Concise, scannable and objective writing is also measurably more usable: in Nielsen and Morkes's study the three combined improved usability by 124% over promotional copy. Read `design-brief.md` first (concept, adjectives, anti-adjective).

## Output

Append or replace the `## Copy` section of `design-brief.md`: voice traits, tone positions and words, the specifics bank, and real copy for every slot in the layout (or marked slots for facts only the client can supply).

## Procedure

1. **Voice.** Write 3 to 4 traits as "we are X, but not Y" (for example "warm but not cute, exact but not cold").
2. **Tone dimensions.** Place the voice on NN/g's four scales: formal to casual, serious to funny, respectful to irreverent, matter-of-fact to enthusiastic. Add 3 tone words and 3 anti-tone words.
3. **Tone by context.** Keep the voice constant but adjust tone to the reader's state: errors, billing and support more serious; success, careers and celebration more playful. Clarity always beats wit; when unsure about a joke, cut it.
4. **Specifics bank.** Collect at least 5 real specifics before writing: numbers, names, places, process steps, customer quotes. Example: "roasted Tuesdays in Leith, shipped within 48 hours".
5. **Headlines.** Each makes a specific claim followed by its proof (a number, a name, a mechanism). Front-load the most informative words. Swap test: put a competitor's name in; if the sentence is still true, rewrite it. Prefer concrete nouns and verbs to adjectives.
6. **Structure.** Inverted pyramid: the point in the first two paragraphs, then support, then background. Every heading informative on its own, so scanning headings alone tells the story. One idea per paragraph; lists for steps and parallel items; descriptive link text.
7. **Concise, scannable, objective.** Cut word count hard; use headings, lists and bolded key phrases; remove promotional adjectives.
8. **Microcopy.**
   - Buttons say what will happen ("Continue to review", "Book a tasting"), never "Submit", "Learn more" or "Get started" alone.
   - Reassure at commitment points (whether payment is final or there is a review step).
   - Disabled buttons explain why.
   - Errors: what happened + how to fix it, plain language, no blame.
   - Empty states: what will appear here + the first action.
9. **Cut useless text.** Run the delete test on every sentence, label and paragraph: delete it in your head; if the reader loses no fact, no decision and no action, delete it for real. Then hold each slot to its word budget (below). Useless text is the second AI tell after vocabulary: it pads the page so it looks finished.
10. **Lint.** Search the copy for the banned words, phrases and structures below. Replace each with the concrete thing it was standing in for; if there is no concrete thing, the sentence was useless, so delete it.

## Useless text

Delete on sight:
- **Echoes.** An eyebrow, headline and subhead that say the same thing three ways. Keep the one with a fact.
- **Announcers.** Section intros that announce what comes next: "Here's how it works", "Let's take a look", "Why choose us?", "Everything you need".
- **Recaps.** A closing paragraph or final CTA box that repeats the hero. A final section must add something new: price, a guarantee, a fact, an answer.
- **Title restated.** Feature or card text that repeats its title in longer words ("Smart reminders: get reminded smartly").
- **Reassurance padding.** "No credit card required. Cancel anytime. Setup in minutes." as a triad under every button. Keep it once, where commitment happens, and only if true.
- **Explaining the obvious.** Microcopy that describes what the UI already shows ("Click the button below to get started").
- **Helper and hint lines.** Intro text, hint text, "Optional" tags, bylines ("Designed by X", "Your character" on the owner's own page) and headings that restate what sits below them. Only required fields get marked, and often only the one that is.
- **Filler social proof.** Logo walls without permission, "Trusted by thousands", invented quotes and stats.
- **Mission fog.** "We believe…", "Our mission is to…", "At [brand], we…" paragraphs with no fact in them.

Word budgets (hard maximums, not targets):

| Slot | Max |
|---|---|
| Headline | 12 words |
| Hero subhead | 25 words, one or two sentences |
| Eyebrow / label | 4 words, only if it says something the headline does not |
| Section heading | 10 words |
| Card or feature body | 30 words |
| Button | 5 words |
| Section intro paragraph | Usually none. Max 40 words if it carries a fact |

## Show, don't tell (interface text)

In app screens, editors and profiles, text that explains the interface is a sign the design isn't showing enough. For every piece of non-content text, ask whether it explains something the design could show. If yes, replace it with the visual cue (owned by `component-craft`), or cut it.

| Telling (cut it) | Showing (do this) |
|---|---|
| "Scroll for more" on a scroll box | Content cut mid-line plus a bottom fade that disappears at the end |
| "Newest first" under a list | The order is visible in the timestamps |
| "How it looks on the board" heading over a preview | The preview itself, in place |
| Labelled chips: GENDER Woman · SPECIES Human | One plain line: Woman · Human · 30s (labels kept for screen readers only) |
| "Optional" tag on a tab or field | Nothing; mark only what is required |
| Eyebrow + explaining subtitle over a page title | The title alone |
| "Designed by X" on the owner's own page | The Edit button already shows it's theirs |
| "Unknown" pre-filled in every empty dropdown | An empty-looking field (muted dash or placeholder) |
| "Nothing written here yet" on empty profile fields and tabs | Hide them; drop the tab row if only one tab has content |
| "Click to edit" next to a name or picture | An editability cue on the element itself (see `component-craft`) |

- Fill and progress counts ("24/33", fill bars) make optional content look unfinished. Use them only when completion matters.
- Empty states may use one short sentence; everything else earns its text.
- A visually removed label stays as an `aria-label`, `title` or visually hidden text, never nothing.

A page with fewer, fuller sections beats a page with many thin ones. If a section only exists to have a section there, cut it.

## Banned words, phrases and structures

Sources: Wikipedia "Signs of AI writing" (WikiProject AI Cleanup), Juzek & Ward 2025 "Why does ChatGPT 'delve' so much?" (COLING; 21 focal words overused in LLM text), plus landing-page filler seen in generator output.

**AI vocabulary** (overused by language models in any genre): delve, tapestry, testament, underscore, showcase, boast(s), intricate, intricacies, meticulous(ly), pivotal, crucial, vibrant, realm, landscape (abstract), interplay, garner, bolster, foster, enhance, enduring, align(s) with, resonate(s) with, embark, navigate (abstract), nestled, in the heart of, groundbreaking, advancements, surpass, valuable insights, additionally, moreover, furthermore, notably.

**Marketing filler** (says nothing a competitor could not say): empower, leverage, unlock, elevate, seamless(ly), revolutionize, reimagine, redefine, transform(ative), cutting-edge, state-of-the-art, next-level, game-changer, game-changing, supercharge, streamline, harness, robust, effortless(ly), hassle-free, unparalleled, world-class, best-in-class, innovative, solution(s), ecosystem, synergy, holistic, curated, all-in-one, one-stop, peace of mind, designed with you in mind, take it to the next level, the power of, AI-powered (unless the AI is the point and is explained).

**Phrases**: "In today's fast-paced world", "Whether you're a X or a Y", "Say goodbye to", "Imagine a world", "Look no further", "Join thousands of…", "Ready to…?", "It's time to…", "Your journey", "Dive in", "Get started today", "…and so much more", "Stands as / serves as" (use "is").

**Structures**:
- Negative parallelism: "Not just X, it's Y", "It's not X. It's Y.", "More than just X".
- Rule of three by reflex: "Fast, simple, and secure." Use a list only when there really are three things, and vary its shape.
- Trailing -ing clauses that add fake depth: "…, ensuring peace of mind", "…, highlighting our commitment to".
- Inflated significance: "a pivotal moment", "a testament to", "plays a crucial role".
- Vague attribution: "Experts say", "Studies show" with no source.
- Rhetorical question headings: "Why Fernly?", "Ready to transform your X?".
- Elegant variation: calling one thing by three names to avoid repetition. Repeat the plain name.
- Em-dash chains and colon reveals ("The result: …") used as rhythm. One per page at most.
- Title Case Everywhere, emoji as bullets or before headings, bold on every line.

Also banned: round invented statistics ("10x faster", "99% satisfaction"), invented testimonials, "Jane Doe", lorem ipsum.

## Rules

- MUST write real copy before layout is finalised; layouts built around lorem ipsum break when real copy arrives.
- NEVER add text to fill space. An empty-looking area is a layout problem (layout-composition), not a copy problem.
- NEVER invent facts, statistics, quotes or customer names. Leave a visible slot instead, such as `[CLIENT: average delivery time]`.
- NEVER fill a gap with invented content, labels, hint text or padding. If you don't know what goes there, ask.
- MUST keep copy consistent with the visual tone; visual and interaction design carry tone too.

## Self-check

- Could a competitor publish this page with only the logo changed?
- Does scanning the headings alone tell the story?
- Did the lint find zero banned words, phrases and structures?
- Did every sentence survive the delete test, and every slot stay under its word budget?
- Cover all helper text with your hand: is the screen still usable? If yes, the text was telling; cut it.
- Count every non-content word left on the screen. Could any go?
- Read the page aloud: does any line sound like it could be on any other site? Rewrite or delete it.
