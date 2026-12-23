# Section patterns

Copy is a placeholder for an invented clinic-software brand. Rewrite it. Wrap sections in `<section class="pp-sec"><div class="pp-wrap">…</div></section>`. The three templates show most patterns in context; this file lists every pattern and gives snippets for those the templates do not contain.

| Pattern | Class | Role | In template |
|---|---|---|---|
| Announcement | `pp-bar` | one piece of news | home |
| Fan hero | `pp-hero-fan`, `pp-fan` | homepage promise | home |
| Split hero | `pp-hero-split` | page promise + product | product |
| Centred hero | `pp-hero-c` | pricing, platform overview | pricing |
| Dark story hero | `pp-hero-dark` | customer story | below |
| Ticker | `pp-ticker` | running totals | home |
| Logo row | `pp-logos` | trust | pricing, below |
| Proof grid | `pp-proof` | three results + logos | home |
| Chapter head | `pp-head-left` | left head + side quote | home |
| Centred head | `pp-head` | everything else | product |
| Wide panel | `pp-wide` (`light`, `plain`, `duo` for before/after) | one feature with art or grey | home, product |
| Tiles | `pp-tile` (`art`) | homepage features | home |
| Captioned pictures | `pp-cap` in `c2`/`c3`/`c4` | features, partners, releases | product |
| Fill cards | `pp-fill` (`half`) | features on ink or white, story card | below |
| Alternating rows | `pp-alt` | deep dive | product |
| Statement rows | `pp-say` | claim + square picture + voice | home |
| Stats | `pp-stats`, `pp-statband` | numbers | product, below |
| Icon features | `pp-feature` in `c4` | four short benefits | below |
| Step list | `pp-steps` | click through a process | below |
| Banner | `pp-banner` (`rays`) | mid-page nudge | home |
| Integrations | `pp-tools` | tools grid | home |
| Self-serve form | `pp-ask` | tailored plan | home |
| Quote, voices | `pp-quote`, `pp-voices` | voices | product, home |
| Plans, table | `pp-plans`, `pp-table` | pricing | pricing |
| Photo quote | `pp-photoquote` | one strong voice over a full-width dark photo | below |
| FAQ | `pp-faq` | objections | product, pricing |
| Link cards | `pp-link` | index pages | below |
| Article | `pp-story` | story body | below |
| Close, footer | `pp-close`, `pp-foot` | always last | all |

## Logo row under a split hero
```html
<section class="pp-logos"><p>Trusted by 2,400 clinics.</p><div class="set">
  <span class="pp-logo"><i data-i="leaf"></i>Northpaw</span><span class="pp-logo serif">Alder</span><span class="pp-logo caps">Vetra</span><span class="pp-logo heavy">BRIGHTSIDE</span>
</div></section>
```
Logo styles: `serif`, `caps`, `heavy`, `ital`, `thin`, `mono`. Mix them so the row looks like real companies.

## Photo hero with floating rows (audience page)
```html
<div class="pic"><div class="pp-art" data-tone="4" data-motif="window" style="position:absolute;inset:0"></div>
  <div class="pp-scene" data-w="684" data-h="684"><div class="pp-stack" style="position:absolute;left:104px;top:150px;width:476px;gap:12px">
    <div class="pp-item"><span class="pp-ico"><i data-i="bed"></i></span>Overnight stay<span class="pp-dim">max 2 nights</span></div>
    <div class="pp-item"><span class="pp-ico"><i data-i="doc"></i></span>Consent form<span class="pp-dim">required</span></div>
  </div></div></div>
```
Scenes for frames: `window`, `table`, `shelf`, `street`, `lights`, `hills`. Other hero pictures: `.pp-phone` on `data-tone="sky"` (position it so the bottom is cropped), or rows on `data-tone="deep"`.

## Fill cards, including the half-and-half card
```html
<div class="pp-grid"><article class="pp-fill half"><div class="txt"><h3>House rules, kept.</h3><p>Limits, forms and fees follow each visit.</p></div>
  <div class="pic"><div class="pp-art" data-tone="4" data-motif="window" style="position:absolute;inset:0"></div><div class="pp-ui" style="position:absolute;left:40px;bottom:40px;width:390px">…</div></div></article></div>
<div class="pp-grid c2"><article class="pp-fill"><div class="txt"><h3>…</h3><p>…</p></div><div class="pic"><div class="pp-stack">…</div></div></article>…</div>
```
Use `pic low` when a phone or window should be cropped by the card's bottom edge. For a story card, put the logo, a 28px quote, `.pp-cite` and an arrow link in `.txt`, and a photo in `.pic`.

## Icon features
```html
<div class="pp-grid c4"><div class="pp-feature"><span class="pp-ico"><i data-i="eye"></i></span><h3>See every visit</h3><p>One line, up to 20 words.</p></div>…</div>
```

## Step list beside a picture
```html
<div class="pp-alt"><div class="txt"><div class="pp-steps"><button class="on">Owners pick a time.<p>Only slots that fit the visit are shown.</p></button><button>The form fills itself.</button><button>The vet is ready.</button></div></div><div class="pic">…</div></div>
```

## Stat band
```html
<section class="pp-statband"><div class="pp-wrap"><div><b>2.7M</b><span>Hours saved</span></div>… four in total …</div></section>
```

## Dark story hero and article
```html
<section class="pp-hero-dark"><div class="pp-art" data-tone="1d" data-motif="shelf" data-seed="1"></div><div class="pp-wrap">
  <span class="pp-logo thin" style="color:#fff;font-size:44px">Northpaw</span><h1 class="pp-l">The practice that goes home at six</h1>
  <dl><div><dt>11 hours</dt><dd>saved per vet each week</dd></div>…</dl></div></section>
<section style="padding:64px 0"><div class="pp-wrap pp-quote"><blockquote>“…”</blockquote><cite><b>Ines Osei</b>Lead vet</cite><span class="pp-face round big" data-face="1"></span></div></section>
<div class="pp-wrap pp-story"><article><p class="k">The problem</p><h2>Notes that ate the evening</h2><p>…</p></article>
<aside><dl><dt>Company</dt><dd>Northpaw</dd><dt>Size</dt><dd>4 sites</dd></dl></aside></div>
```

## Photo quote (full width, between two white sections)
```html
<section class="pp-photoquote"><div class="pp-art" data-tone="1d" data-motif="lights" data-seed="2"></div><div class="pp-wrap"><span class="pp-logo heavy">Oakfold</span><blockquote>“…two or three sentences…”</blockquote><cite class="pp-cite"><b>Theo Lindqvist</b>Practice manager</cite><a class="pp-more" href="#">Read the story <i data-i="arrow"></i></a></div></section>
```

## Index page
```html
<section class="pp-hero-c pp-grey" style="padding-bottom:64px"><h1 class="pp-xl">Everything a clinic runs on.</h1><p class="pp-lead">…</p></section>
<div class="pp-filter"><span class="on">All</span><span>Booking</span><span>Records</span></div>
<div class="pp-grid c3"><a class="pp-link" href="#"><h3>Booking</h3><p>Visits that sort themselves.</p><span class="pp-more">Learn more <i data-i="arrow"></i></span></a>…</div>
```
Use the grey header (`pp-nav on-grey`) above a grey hero. For a hub with a strong one or two word title, use `<h1 class="pp-giant">`.

## Mock kit
`.pp-ui` card (`lift`, `edge`, `focus`, `flat`) · `.pp-item` row (`sm`, `lift`, `focus`, `ghosted`) inside `.pp-stack` · `.pp-ico` tile (`warn`, `ok`, `grey`, `brand`, `sm`) · `.pp-chip` (`ui`, `ok`, `warn`) · `.pp-prog` with `--v` · `.pp-mini` table · `.pp-bars` with `--v` per bar · `.pp-donut` with `--v` · `.pp-bub` chat (`me`, `ui`) · `.pp-prompt` · `.pp-app` window with sidebar · `.pp-phone` (`pale`) · `.pp-drop` · `.pp-fade`. Put mocks inside a `.pic` frame: anything wider than the frame is scaled down automatically. For free, overlapping compositions use a fixed canvas, `<div class="pp-scene" data-w="684" data-h="684">` (hero), `644×524` (alternating row), `755×755` (statement row), and position children with `left`/`top`/`width` in px; it scales as one piece on small screens. Keep 40px or more of free space around a mock unless it is cropped on purpose.

Icons: arrow, down, up, chev, check, x, plus, menu, search, clock, cal, doc, folder, card, user, users, home, building, chart, trend, bell, shield, lock, globe, mail, phone, chat, mic, clip, pin, star, heart, truck, box, tool, leaf, cup, fork, bed, car, book, bolt, sun, drop, eye, cam, link, cloud, sync, layers, flag, gear, spark, alert, play, music.
