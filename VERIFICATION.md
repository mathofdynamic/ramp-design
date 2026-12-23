# Verification

How we know this skill reproduces the design direction of Ramp's marketing site. Produced with `design-system-extractor` on 2026-12-23.

## 1. What was captured
- Public pages discovered: 4,151 (165 page templates). A curated sample of 81 covered the marketing templates; long tails (vendors, expense categories, calculators, authors, most articles) and folders excluded by robots.txt were left out.
- Captured and analysed: 79 of 81 at 1440px, 75 of them also at 390px. Two failed: the vendor index and the 404 page.
- Dashboard screens: none.
- Fonts on the reference: a licensed neo-grotesk (weight 400) and IBM Plex Mono. Used in the skill: Switzer 450 and IBM Plex Mono. Two blind judges ranked Switzer first of six open fonts (87 and 87; the next best scored 70 to 73).

## 2. Method
- **Generators:** fresh agents with only the skill and a short brief for an invented brand matching the role of a reference page (homepage, product page, pricing page). New brands each round.
- **Judges:** two separate fresh agents per page, shown unlabeled screenshots of the real page and the candidate at the same width and scale, told to ignore brand, wording and specific imagery. Scores 0 to 100 on Typography (T), Colour and surfaces (C), Layout (L), Components (Comp), Decorative details (D), Gestalt (G). Weighted = 0.15T + 0.15C + 0.20L + 0.20Comp + 0.10D + 0.20G.
- **Controls each round:** calibration (two real product pages), a generic page, and a real page from a different well-designed site.
- **Pass rule:** raw mean at least 90, or calibrated at least 95 with raw at least 85; every page at least 82, every dimension at least 80, calibration at least 85, generic page at most 60.

## 3. Rounds
| round | pages x judges | raw mean | calibrated | lowest page | calibration | negative | other site | main fixes afterwards |
|---|---|---|---|---|---|---|---|---|
| 1 | 3 x 2 | 91.2 | 98.7 | 89.7 | 92.4 | 10.8 | 21.4 | richer art tones, softer mock shadows, pricing table details; then, after an originality review, all template copy rewritten, motifs replaced, section orders varied |
| 2 | 3 x 2 | 91.7 | 97.2 | 90.2 | 94.4 | 10.4 | 20.8 | see section 6 |

Both rounds met the pass rule. Round 2 was run because the changes after round 1 were too large to rely on its score.

## 4. Final round detail
| page | judges | T | C | L | Comp | D | G | weighted |
|---|---|---|---|---|---|---|---|---|
| A | 2 | 90 | 91 | 95 | 92 | 86 | 92 | **91.7** |
| B | 2 | 86 | 90 | 95 | 91 | 83 | 91 | **90.2** |
| C | 2 | 88 | 96 | 94 | 94 | 91 | 94 | **93.4** |
| alt | 2 | 30 | 28 | 21 | 18 | 11 | 16 | **20.8** |
| calib | 2 | 98 | 94 | 95 | 92 | 91 | 96 | **94.4** |
| neg | 2 | 10 | 14 | 14 | 11 | 4 | 7 | **10.4** |

- PASS similarity: raw 91.7 >= 90.0  OR  calibrated 97.2 >= 95.0 with raw >= 85.0
- PASS lowest page 90.2 >= 82.0
- PASS lowest dimension D=86.5 >= 80.0
- PASS calibration 94.4 >= 85 (judges recognise the site's own pages)
- PASS negative control 10.4 <= 60 (judges can tell a generic page apart)
- PASS different-site control 20.8 <= 75 (judges reject good design that is not this style)
- PASS 3 candidate pages >= 3
- PASS every page and control has >= 2 judges
Raw 91.7 · calibration 94.4 · calibrated 97.2 (passed on raw)

**Verdict: PASS**

A = homepage, B = product page, C = pricing page.

## 5. Generalisation test
Three fresh agents each built one homepage for an unrelated brand. Two style judges each (target 85) and one originality judge ("clearly its own brand rather than a copy?").

| example | brand, domain, accent | style score | originality | leaks of reference copy |
|---|---|---|---|---|
| dental-clinic | Willowbrook Dental, clinic, teal | 89.8 | yes | none found |
| language-app | Murmur, consumer app, violet | 89.9 | yes | none found |
| pump-maker | Tallis Works, industrial maker, orange | 89.5 | yes | none found |

An earlier set, built before the originality fixes, scored 91.6, 91.3 and 91.7. The final set is slightly less similar because its section orders differ on purpose.

## 6. Changes after the last judged round
Small fixes for points several judges raised. They were measured and checked on screenshots, but not judged again: tracking set to -0.01em (seven measured lines now within 1% of the reference), clean edges on the soft-focus scenes, softer lights scene, a rule above the first FAQ row. The published examples were built just before these fixes.

## 7. Known gaps
- Photography. The reference relies on real photos; the skill ships drawn soft-focus stand-ins. Every judge noticed. Use real photos where possible.
- Typeface. Switzer is slightly squarer than the reference face and its "1" has a foot; the font has no alternate.
- Product pictures drawn by generators are simpler and larger than the reference's dense miniature screens.
- The originality judges said yes for every page, but noted that someone who knows the reference well would recognise the shared hero composition, tailored-plan form and ray banner.
- The calibration pair is two product pages; homepage and pricing have no second page of the same template to calibrate against.
- Similarity was judged at 1440px. Mobile layouts were checked by eye only.
