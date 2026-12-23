# ramp-design

A design-direction skill for AI coding agents (Claude Code and others that read `SKILL.md`). It makes landing pages in a style modeled on **Ramp**'s marketing site (white and warm-grey pages, very large regular-weight headlines, one loud accent on flat buttons, grainy paper-like art, calm product cards, an ink footer) for **any brand and product**. It does not copy Ramp's content or brand.

Marketing pages only. There is no dashboard mode yet.

## Examples
Built by fresh agents that had only this skill and a one-paragraph brief, for three unrelated, invented brands:

| Dental clinic | Language app | Pump maker |
|---|---|---|
| ![Dental clinic](examples/dental-clinic.jpg) | ![Language app](examples/language-app.jpg) | ![Pump maker](examples/pump-maker.jpg) |

The HTML of each example is in [`examples/`](examples/).

## How well does it match?
Blind visual judges compared pages built with this skill against Ramp's real pages, ignoring brand and wording. Final round: **91.7 / 100 raw, 97.2 calibrated** (two of the site's own product pages score 94.4 against each other; the target is 90 raw or 95 calibrated). Method, controls, every round and what changed after the last one: [VERIFICATION.md](VERIFICATION.md).

## Install
```bash
git clone https://github.com/mathofdynamic/ramp-design ~/.claude/skills/ramp-design
```
Then ask for a page, for example: "Build a landing page for a dental clinic called Brightsmile, teal accent, using ramp-design."

## What adapts and what stays
| Changes per brand | Stays (the direction) |
|---|---|
| Accent colour, and every paper-art tone derived from it | White, warm-grey and ink surfaces; the accent is kept for actions |
| Logo, copy, navigation, plans, icons | One type weight; hierarchy by size and 60% ink |
| What the product pictures show | Flat 6 to 8px-radius buttons; email field joined to its button |
| Section order (four homepage arrangements) | 64px gutters, 24px gaps, 128 or 192px between sections |
| Paper motifs and scenes | Quiet closing line, rounded page edge, ink footer |

## Contents
- `SKILL.md`: brand brief, workflow, page recipes, rules, checklist
- `assets/`: `paper.css`, `paper.js` (icons, generated art, mock fitting) and three page templates
- `references/`: measured design rules, section patterns
- `scripts/build.py`: inlines the assets into a page

Pages load two free fonts from public CDNs: Switzer (Fontshare) and IBM Plex Mono (Google Fonts).

## Disclaimer
Not affiliated with or endorsed by Ramp. This skill describes a visual direction in original code; it contains no Ramp logos, copy, images or proprietary fonts. Use it to make your own brand look great, not to imitate Ramp.

License: MIT.
