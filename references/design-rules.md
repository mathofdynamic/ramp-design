# Measured design rules

Measured from computed styles on public marketing pages at 1440px and checked against zoomed pixels. "Accent" means the brand's own colour: the reference uses one very bright yellow-green in this role.

## Essence
1. Huge regular-weight grotesk headlines with almost no tracking and near-solid leading. 2. White, warm grey and ink, with one loud accent kept for actions. 3. Flat, square-ish controls; an email field with the button inside it. 4. Calm white product cards on grey, dots or grainy paper. 5. Generous, regular spacing and a quiet ending.

## Tokens
| Token | Value | Use |
|---|---|---|
| ink | `#0c0a08` | text |
| ink 60% | `rgba(12,10,8,.6)` | support text, second headline line, links with arrows |
| panel ink | `#1a1919` | ink buttons, ink band, footer, announcement bar |
| grey | `#f4f2f0` | card fills, grey buttons, homepage hero |
| paper | `#f9f8f4` | homepage tiles, integration cells |
| greige | `#d2cecb` | borders of tables, plans, proof grid |
| hairline | `rgba(33,33,33,.1)` | field borders, faint rules |
| slate | `#53524e` | dark paper panels |
| accent | brand | buttons, recommended plan, tab label |
| companion | same lightness and chroma as a calm mid blue | selection, progress, icons **inside mocks** |
| status | green `#5cb56e`, orange `#e0691c`, each with a pale tint | inside mocks and comparison ticks |

Radii: small buttons 6, large button 8, field and cards 12, mock cards 12, homepage panels 0, page bottom edge 24. Shadows: none on layout; floating mocks `0 1px 2px /.04, 0 10px 30px -8px /.10`.

## Type
The reference uses a licensed neo-grotesk at weight 400. The substitute is **Switzer at 450** (free, Fontshare), with tracking −0.01em and word-spacing +0.055em, which brings seven measured lines to within 1% of the reference's widths. Labels use IBM Plex Mono 400, which the reference also uses.

| Role | Size / line | Tracking | Colour |
|---|---|---|---|
| Index headline | about 11.4vw, one line | −0.035em | ink |
| h1 | 64 / 64 (48 / 50 when long) | −0.01em | ink |
| Section h2 | 48 / 50 | −0.01em | ink |
| Chapter h2, article h2 | 40 / 42 | −0.01em | ink |
| Card h3, quote, plan name | 28 / 32 | −0.01em | ink |
| Tile h3, closing line | 24 / 28 | −0.01em | ink |
| Lead | 20 / 26 | −0.01em | 60% |
| Small card h3 | 18 / 24 | −0.01em | ink |
| Body, buttons, eyebrow | 16 / 22 | −0.01em | 60% (buttons full) |
| Nav, plan lists, tables, footer | 14 / 20 | −0.01em | mixed |
| Legal | 13 / 19 | −0.01em | white 60% |
| Mono label | 14 / 20 caps; 12 / 18 for bylines | +0.01 / +0.06em | 60% |

Sentence case. Headlines often end with a full stop. Balanced wrapping; headline blocks up to 960px wide, sub copy about 460px (28 to 46 characters per line).

## Layout
- 1440 canvas, 64px gutters, 1312px content, 24px gaps. 2-up = 644, 3-up = 421, 2/3 + 1/3 = 867 + 421.
- 128px above every section, 192px on the homepage. Ink band: 128px padding.
- Section heads are centred on inner pages (eyebrow 14px above, sub 14px below, 60px to the content). Homepage chapters are left-aligned with a quote bottom-aligned in the right third.
- Copy inside cards is always left-aligned.

## Components
- **Announcement bar:** 40px, ink, 14px text, one underlined link, close icon right.
- **Header:** 62px, sticky, page-coloured with a barely visible rule. Items 14px with small chevrons. Right: ghost, accent, ink; 35px high, 16px apart.
- **Buttons:** 43px (16px sides, radius 6) or 52px (20px sides, radius 8). Zoomed pixels are perfectly flat: no gradient, highlight, border or text shadow. Hover: a lighter accent, .3s.
- **Joined field:** 500 × 62, radius 12, 1px hairline, 2.5% ink fill, 4px inset; the 52px button sits inside at the right.
- **Arrow link:** 16px, 60% ink, thin 14px arrow 10px after the text.
- **Split hero:** 684 × 684 picture that ends 24px from the window edge, so it passes the content margin by 40px; top 24px under the header. Copy vertically centred, breadcrumb top left.
- **Fan hero:** grey, centred; panels 283×219, 283×295, 546×364, 283×295, 283×219, bottom-aligned, touching, cropped by the window.
- **Ticker:** 40px row, 11px caps, running totals in small grey chips, faded edges.
- **Proof grid:** three 336px photo cells, 1px apart, 64px numbers in white, then a 6-column bordered logo row, 176px high. Logos `#97948f`.
- **Cards:** *caption outside* (grey picture, text below), *fill* (text top, picture bottom), *tile* (homepage: picture top, text bottom, 552px high), *link* (166px, title, line, arrow).
- **Wide panel:** 1312 × 552, copy in the left 42%, UI in the right 58%.
- **Ink band rows:** 644 × 524 pictures alternate sides, 128px apart, copy up to 380px wide.
- **Stats:** three 212px boxes with 72px figures; or a full-width grey band with four 48px figures.
- **Quote:** centred logo, 28px text up to 760px, name in ink + role in 60%.
- **Plans:** 421px columns, 1px border, radius 8; the recommended one has a 3px accent border. A 175 × 32 label straddles the top border. Email input stacked over a full-width button.
- **Comparison table:** 57px rows, greige rules, black rule under group titles, dashed underlines on terms, green ticks.
- **FAQ:** 48px left title, 71px rows, 38px bordered chevron button.
- **Close:** 24px line + joined field, 128px above and below.
- **Footer:** ink, 122px top padding, six columns, 26px rows, first column white and the rest 60%; pale rule; three-column small print; another field.

## Signature motifs
- **Paper art:** two or three soft radial lights, visible fine grain, and one thin drafting motif: dashed arcs or diagonals, halftone dot waves, a 32px grid, running stitches. A panel drifts through several muted tones (cream light, warm middle, deep base, a cool edge), never one flat colour, never neon.
- **Dot field:** 17px pitch, 0.8px dots, fading into grey around a soft white centre.
- **Two-tone headline:** first sentence ink, second 60%.
- **Ray banner:** grey card whose right side opens into slanted accent rays.

## Motion
Hover .15 to .3s, `cubic-bezier(.4,0,.2,1)`. Slow marquees (about 60s). Digits roll in counters. No bounces, no scroll hijacking.

## At 390px
20px gutters, 80px sections, h1 40/42, h2 34/38, h3 22/26. Everything becomes one column, copy before pictures. The field stays joined. Footer becomes two columns.
