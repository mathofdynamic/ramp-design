---
name: ramp-design
description: A landing-page design direction modeled on Ramp's 2026 marketing site and adapted to ANY brand. White pages with warm-grey fills, very large headlines in one regular-weight grotesk (hierarchy from size and 60% ink, never bold), one saturated accent used almost only on flat 6-8px-radius buttons beside ink-black ones, an email field joined to its button, a hero with five fanned paper panels, grainy soft-light "paper art" with fine dashed drafting lines, calm white product-UI cards, an ink band, and an ink footer under a rounded page edge. Use when building a landing page, homepage, product or feature page, audience page, pricing page, customer story or partner page and no other design system is specified, when the user wants Ramp-like design, or when this skill is named. It produces the user's own brand and content in this style, never a copy of Ramp. Marketing pages only; it has no dashboard mode yet.
---

# Paper-and-ink design direction (modeled on Ramp)

This skill gives any product a proven, high-quality direction. It borrows **how Ramp designs**: structure, rhythm, components, type, colour discipline, restraint. It does not borrow **what Ramp says**. A visitor should feel "this is as polished as Ramp", never "this is Ramp".

## Step 0: pick the mode
| The user wants | Do this |
|---|---|
| A page that **sells or explains** | Marketing mode, below. |
| A screen **inside a logged-in product** | Not covered: no dashboard was studied. Say so, and use another system. The small UI mocks here are illustrations, not app components. |

## Step 1: brand brief (write it down before building)
- **Brand:** name, simple mark placed before the wordmark, normal capitalisation, **one accent colour** in the BRAND block (`--accent`). Button text turns black or white by itself. Prefer a saturated accent; the page is otherwise neutral, so it carries all the energy.
- **Companion hue** (`--ui-h`): a calm hue used only inside product mocks. Default 250 (blue). If the accent is blue, use 200 or 160.
- **Product, domain, audience:** what it does, for whom.
- **Voice:** headlines of 3 to 8 words, plain verbs, concrete nouns from this trade, dry humour, a full stop. Vary the construction: at most two headlines per page may use the "X. Then Y." pattern. Supporting copy is one or two sentences, 18 to 28 words. Buttons say the outcome ("Start for free", "See a demo").
- **Information architecture:** real nav items (4 or 5), plans, footer groups.

## Step 2: build
1. Copy the closest template to your output file: `assets/template-home.html` (homepage), `assets/template-product.html` (product, feature, audience, use-case page) or `assets/template-pricing.html`. Keep the PASTE comments untouched.
2. Set the BRAND block. Pick a recipe; keep, drop, reorder or add sections by their **ROLE** comment. More patterns: `references/sections.md`.
3. **Rewrite every word** and every name, number and icon. Nothing from the template or from Ramp's site may survive.
4. Redraw the product mocks so they show **this** product (see Imagery). Keep the mock kit classes. Make them dense: 5 or more rows or 3 or more columns, 11 to 13px text, one list per chapter fading out at the bottom (`.pp-fade`).
5. Run `python3 <skill-dir>/scripts/build.py your-page.html`.
6. Go through the checklist. Screenshot at 1440 and 390 if you can.

`assets/paper.css` and `assets/paper.js` hold every measured value. Use their classes; do not restate or override sizes, radii or colours. Exact numbers: `references/design-rules.md`.

## Page recipes (top to bottom, by role)
- **Homepage** (`<body class="pp-sharp">`, square corners). Always open with: announcement bar, grey hero with live number, headline, joined field and five-panel fan, then a one-row ticker of true facts. Always end with the quiet close and footer. **In between, choose the arrangement that fits the brand**, not the template's order by default:
  - *Software platform:* claim + proof grid → 3 chapters → two-tone statement rows → self-serve form → banner → integrations → drifting quotes.
  - *Local service (clinic, café, studio):* claim + stat band → photo quote → 2 chapters (what happens on a visit; opening times and prices as a mock) → fill cards → self-serve form (booking) → statement rows (people, place) → FAQ.
  - *Consumer app:* claim + phone statement row → step list → 2 chapters → drifting quotes → stat band → self-serve form → FAQ.
  - *Maker / industrial / non-profit:* claim + stat band → chapter (the product, drawn) → alternating rows → chapter (service) → photo quote → self-serve form (calculator, enquiry) → banner → FAQ.
  A chapter = mono label, 40px headline, side quote or side note, one wide or 2/3 + 1/3 art panel, 2 or 3 tiles.
- **Product / feature** (rounded 12px): split hero with a 684px picture → three hard numbers → before/after panel → one centred quote → ink band with alternating rows → three captioned squares → two large captioned pictures → wide grey panel → steps → FAQ → quiet close → footer.
- **Audience / use case:** split hero (photo + floating rows) → logo row → four icon features → three fill cards → story card (`.pp-fill.half` with a quote) → alternating rows → comparison table → FAQ → close.
- **Pricing:** centred headline + lead → three plans → logo strip → comparison table → FAQ → close.
- **Customer story:** full-bleed dark photo hero with logo, 48px headline and three results → centred quote → article with facts rail → related stories → close.
- **Index / hub** (products, partners, releases): grey or split hero → filter chips → grid of `.pp-link` or `.pp-cap` cards → close.
- **Lead-gen:** split hero or centred headline + field, logo row, three numbers, FAQ, close.

Keep the side slot of a chapter filled: a customer quote with portrait and two-line mono credit if quotes exist, otherwise a one-sentence working note with a mono label. A homepage has 9 to 12 sections, a product page 8 to 11. Do not shorten pages to three or four sections: length and calm repetition are part of the look.

## Adapting to any domain
**Changes per brand:** accent, companion hue, logo, every word, IA, plans, icons, what the mocks show, which paper tones and motifs appear.

**Never changes:**
- White page, warm-grey `#f4f2f0` / paper `#f9f8f4` fills, ink `#1a1919` bands. No tinted page backgrounds.
- One type weight (450) for headlines, body and buttons. Second lines and support text are 60% ink.
- Headline steps 64 / 48 / 40 / 28 / 24 / 18 with near-solid line height.
- 64px gutters, 1312px content, 24px gaps, 128px between sections (192px on the homepage).
- Flat rectangular buttons, accent beside ink or grey. The accent fills buttons, the recommended plan, small send buttons and the ray banner, and little else.
- Square corners on the homepage, 12px everywhere else. Never mix the two on one page (UI mocks, fields and buttons keep their own radius).
- Quiet close + ink footer below the rounded page edge.

## Imagery
Three kinds, always inside a clean rectangle:
1. **Product at work:** white cards from the mock kit (`.pp-ui`, `.pp-item`, `.pp-app`, `.pp-phone`, `.pp-prompt`, `.pp-bub`) floating on grey, a dot field or paper art. Show one real moment with believable names and numbers. For non-software brands show the appointment, the order, the route, the menu, the message.
2. **Paper art:** `.pp-art` with `data-tone` (1, 1d, 2, 3, 4, slate, stone, mist, sky, deep) and `data-motif` (arcs, lattice, waves, grid, stitch, sweep, dots, strips, chevrons). Tones derive from the accent. Vary tone and motif between chapters.
3. **Photography:** natural light, real people at work, muted colour. Use the brand's photos (`<img>` with `object-fit:cover`) when they exist. Otherwise use the soft-focus scenes (`data-motif="window|table|shelf|street|lights|hills"`) as stand-ins and tell the user to replace them. Never draw people.

## Restraint
- Paper art with drafting motifs belongs on the homepage. Inner pages stay on flat grey, dots, a `sky` or `deep` gradient, or a photo or scene.
- Pricing pages carry no illustrations: plans, logos, table, FAQ.
- No gradients, shadows, glows or borders on buttons; no pill buttons; no hover lift.
- No bold headings, no italic, no second display face. Mono caps only for tiny labels on the homepage.
- No shadows on layout cards. On flat grey, mocks sit flat; `.lift` (very soft) is for cards that float over art, dots or photos.
- No coloured CTA block at the end, no icons in circles above every heading, no emoji.
- One ink band per page. No accent-coloured text or headings.
- At most one phone frame per page. Mocks use the companion hue for small marks, not for large solid areas.
- **Don't clone Ramp:** if you know its site, do not echo its headlines, its page order or its artwork. No Ramp slogans, product names, customer logos, corporate-card or expense themes unless the user's product needs them.

## Checklist
- [ ] Brief written; accent and companion hue set in the BRAND block only.
- [ ] Built from a template, PASTE markers inlined with `scripts/build.py`.
- [ ] No leftover template or Ramp copy, names or numbers.
- [ ] Every heading is weight 450; the h1 is 64px (48px if longer than about 60 characters) and at most 4 lines.
- [ ] Header has a ghost, an accent and an ink button; the hero has the joined field or one accent button.
- [ ] Homepage has `pp-sharp`; other pages do not.
- [ ] Every picture frame is filled: a mock, art, scene or photo. No empty grey boxes.
- [ ] UI mocks show this product and no text is cut off.
- [ ] Neighbouring chapters use different tones and motifs, and the section order follows this brand's arrangement, not the template's.
- [ ] Page ends with the quiet close and the six-column ink footer.
- [ ] Looks right at 1440px and 390px; no horizontal scroll.
