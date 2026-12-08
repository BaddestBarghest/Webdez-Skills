---
name: show-dont-tell-ui
description: "Use when designing or revising any UI screen, component or prototype: let the interface show its state and affordances instead of explaining them with labels, hints or extra chrome."
---

# Show, don't tell (UI)

The interface should make its state and its actions obvious by how it looks and behaves, not by text that explains it. Every explanatory label, hint line or extra bar is a sign the design isn't showing enough. This is the key to intuitive, compact, functional screens.

## Before shipping any screen, run this pass

For every piece of text or chrome that isn't content, ask: does this *explain* something the design could *show*? If yes, replace it with the visual cue, or cut it.

| Telling (cut it) | Showing (do this) |
|---|---|
| "Scroll for more" tag on a scroll box | Content cut mid-line plus a bottom fade that disappears at the end |
| A footer bar holding one action button | An icon in the corner (envelope, bookmark, ⋯), with an accessible label |
| "No character attached. Bring any of yours." | A distinct avatar/mark for the empty case and a plain name ("Open plot") |
| "Newest first" under a list | The order is visible in the timestamps |
| "The board shows it exactly as written" hint under an editor | A live Preview that renders the real component |
| "How it looks on the board" heading over a preview | The preview itself, in place |
| Labelled chips: GENDER Woman · SPECIES Human | One plain line: Woman · Human · 30s (keep labels for screen readers only) |
| An inline form that expands inside a card to send a message | A link to the real place that does it (the chat), opened in a new tab |
| "Optional" tag on a tab or field | Nothing. Only required fields get marked, and often only the one that is required |
| Eyebrow + explaining subtitle over a page title ("The guest list", "Plots offered, partners wanted") | The title alone |
| "Designed by X" / "Your character" on the owner's own page | The Edit button already shows it's yours |
| "Unknown" pre-filled in every empty dropdown | An empty-looking field (muted dash or placeholder) |
| Empty profile fields and tabs rendered as "Nothing written here yet" | Hide them; drop the tab row if only one tab has content |
| "Click to edit" next to a name or picture | Dashed underline + pencil on the name, camera badge on the picture, a hover color |
| An intro screen asking "Who are they?" before the editor | Open the editor directly with the first field focused |

## Cut words

Default to fewer words everywhere: in the UI and in your replies about it.

- No helper lines, intro text, hint text, eyebrows, "optional" tags, bylines or headings that restate what's below them.
- No filler or invented content to fill a gap. If you don't know what goes there, ask.
- Fill and progress counts ("24/33", fill bars) make optional content look unfinished; use them only when completion matters.
- When reporting changes, lead with what changed, in a few short lines. No essays.
- Make the change that was asked for. Don't stretch an ask into a redesign; ask before big changes.

## Rules

- Prefer a state the user can see (fade, highlight, filled icon, disabled look) over a sentence describing that state.
- Prefer an icon in place over a row of buttons that adds height; one primary action per item, the rest behind ⋯.
- Don't build a mini version of another page inside this one; send the user to the page that owns the job.
- Keep accessible names: a visually removed label becomes an `aria-label`, `title` or `.vh` text, never nothing.
- Empty states may use one short sentence; everything else earns its text.
- Negative space and repeated chrome count as cost: if a strip, footer or header holds only one small thing, fold that thing into what's already there.

## Self-check

- Cover all helper text with your hand: is the screen still usable? If yes, the text was telling; cut it.
- Now that the text is gone, can the user still tell what's editable or clickable? If not, add a visual cue, not the text back.
- Count every non-content word left on the screen. Could any go?
- Is each label doing a job a visual cue already does? Remove the duplicate.
- Does the item still read correctly in a screenshot with no captions?