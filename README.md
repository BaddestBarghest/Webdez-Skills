# Webdez-Skills

My personally tailored set of AI skills for front end design.

These are skills for an AI coding agent.
Each skill does one job. The bigger ones (masters) call the smaller ones (modules) in order, and they all write to one shared file, `design-brief.md`, so the decisions stay in one place.

They only cover design. Building the actual site is up to you.

## Commands

Type these as slash commands, or just describe what you want and the agent picks the right skill.

### Masters

| Command | What it does |
|---|---|
| `/web-design` | Designs a site or page from scratch. Runs every module in order, renders a throwaway mockup to check it, and logs the result so the next project looks different. |
| `/de-slop` | Takes an existing site that looks generic or AI-made, lists what gives it away, keeps the parts that are really about the brand and fixes the rest. |
| `/design-revise` | Changes a finished design based on feedback ("the header is bland", "mobile feels cluttered"), or does a full detail pass. It works out why something feels off before changing anything. |
| `/design-export` | Packs a finished design into a handoff folder: a written spec plus design tokens in the DTCG format. Another session or developer can build from it without guessing. |

### Modules

You can call these on their own too, for example `/color-system` if you only need a palette.

| Command | Covers |
|---|---|
| `/art-direction` | The concept, references, what to avoid, and the one memorable thing on the page. Starts the brief. |
| `/ux-architecture` | Page goals, sitemap, navigation, user flows and forms. |
| `/copy-voice` | Voice, headlines, buttons and microcopy. Bans the usual AI words and cuts text that says nothing. |
| `/color-system` | OKLCH palettes, coloured sections, contrast checked with both WCAG and APCA, dark mode. |
| `/typography-system` | Font choice and pairing, a fluid type scale, font loading. |
| `/layout-composition` | Grid, spacing, section rhythm, and a mobile layout planned on purpose. |
| `/imagery-texture` | Photo and illustration specs, icons, texture, diagrams with callouts. |
| `/motion-choreography` | Easing, timing, scroll effects and reduced motion. |
| `/component-craft` | Buttons, inputs, cards, header and footer, with every state written down. |
| `/show-dont-tell-ui` | Lets a screen show its state and actions instead of explaining them with labels, hints or extra chrome. Cuts non-content words. |
| `/design-quality-gates` | Checks a design or its code for AI tells, accessibility, performance and hierarchy. Includes a small lint script. |

