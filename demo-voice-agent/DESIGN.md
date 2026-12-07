# Voice Agent Demo — Design

## Visual Theme & Atmosphere
Operator console for a cold-call desk: near-black workstation, one warm amber accent, technical mono type for controls, plain humanist sans for prose. Feels like a tool on a night shift, not a marketing page.

## Color Palette & Roles
- bg `#111211` — surface
- panel `#171917` — panel
- line `#262826` — hairlines
- ink `#e8e6e1` — text
- ink-dim `#8f8c85`, ink-faint `#5d5b56` — secondary/tertiary text
- amber `#e0a24a` — primary action, accents, links
- live `#c8543f` — live call state only

## Typography
Sans stack (system) for body at 15px/1.55. Monospace (SF Mono/Menlo/Consolas) for labels, transcript, controls, uppercase micro-headings with 0.14em tracking. No display type, no fluid hero.

## Spacing & Layout
12px base gap rhythm; two-column split (prompt editor | call panel) separated by a 1px hairline grid rather than cards; 3-up flat row of short factual notes below. Max content width 900px for the steps section. Padding 20–22px inside panels.

## Components & Patterns
Plain buttons (2px radius), 1px borders, amber primary, red-dimmed stop. Live state = single dot + label, no pulsing. Transcript rows are a 64px role column + text column. No nested containers beyond one level.

## Imagery & Iconography
No imagery. One emoji favicon (🎙️) only. Icons avoided entirely; a single inline SVG favicon.

## Motion & Interaction
State changes only: dot fills red when the call runs, buttons disable. No transitions, no decorative motion.

## Voice & Tone
Russian, plain, operational. States facts, names limits ("без CRM и работы с базой"). No exclamation marks, no marketing adjectives.

## Anti-patterns
Avoided: gradient hero, centered stacks, three-column icon grid, uniform bubble cards, purple/teal accent, emoji as icons, decorative badges.

Ship Report: Refs read: register.md, anti-slop.md. Default kit → shipped: operator-console (technical manual lane), accent band ~35°, achromatic bg. Counterfactual: a generic SaaS landing with gradient hero and 3 feature cards · differs by: axes = console register, no imagery, mono labels. Memorable detail: hotkey-driven start/stop bar with a live dot, plus a real recorded voice sample next to it. Audit: 30/32, lowest dimension = imagery (n/a, deliberately none) · fingerprints: 0 · accents in first viewport: 2. Viewports: 375/768/1440 browser screenshots · Ship: yes.
