# Audio Creations of St. Pete — demo site

Single-page, self-contained demo built for Wilson Innovations outreach (wave 54).

- **Business:** Audio Creations of St. Pete — car audio, subwoofers, security &amp; custom fabrication, St. Petersburg, FL
- **Phone:** (727) 564-4806 (GBP-matched; also printed on the shop's own storefront/flyer photos — no painted-phone conflict)
- **Address:** 1960 34th St S, St. Petersburg, FL 33711 (Pinellas)
- **Rating shown:** 4.6 stars, 64 Google reviews (≥4.4, shown but not over-emphasized vs 5.0 siblings)
- **Hours:** Mon–Fri 10:00 AM–5:30 PM, Sat &amp; Sun closed (GBP-normal; presented as-is)
- **Owner referenced factually:** Jethro (owner, tunes systems); team members named only inside verbatim reviews — Jolene (sales/office) and Calvin (installer). No owner-personality section (banned pattern).
- **Tier:** 2 (Showpiece / Night Shift) — car audio = image-conscious trade
- **Fonts:** Big Shoulders (display) + Public Sans (body) — approved proven pair. NOTE: Google consolidated the family, so the css2 URL uses `family=Big+Shoulders` and the CSS uses `font-family:"Big Shoulders"` (the legacy `Big+Shoulders+Display` name is avoided). Font render verified in Edge — `document.fonts.check("700 40px 'Big Shoulders'")` = true; h1 renders in the condensed industrial display face, not a sans fallback.
- **Palette claim:** "Neon EQ" — midnight-blue canvas (#080a11 / #0c1020 / #10163a aurora) with a dual electric-purple (#8b5cff/#a983ff) → cyan (#22d3ee/#66ecff) EQ gradient and an animated equalizer-bar motif. Distinct from the Tier-2 fleet and from tint siblings (solar amber/coral, alley-cat acid-green, magic mono-violet, bayou teal): this is a purple+cyan **dual** synthwave accent on midnight blue, not black, with EQ bars as the signature.
- **Live URL:** https://wilsoninnovations.net/audio-creations-st-pete/

## Images — 100% the business's own Google Business Profile photos (NO stock / NO Unsplash)
All six source images came from the shop's own Google Business Profile via the Places API (Place `ChIJ74Uo6mjiwogREByKOZO4IXg`). Three are owner-posted (author "Audio Creations of St Pete"), three are customer-posted on the same listing. Re-encoded with Pillow, all ≤350 KB, progressive JPEG. Every image was visually inspected against its alt in Edge screenshots.

- `assets/hero.jpg` + `assets/og.jpg` ← GBP photo (author *tommy evans*): bright-orange custom mini-truck (Ford Ranger) with door open, laptop tuning on the ground, outside the shop with the storefront in the background. Real work, hero &amp; DM link-preview bait (og is a 1200×630 crop).
- `assets/build-door.jpg` ← GBP photo (author *Steven Young*): custom fiberglass car-door build with three midbass drivers + two tweeters. Custom-fabrication "money shot."
- `assets/spl.jpg` ← GBP photo (author *tommy evans*): SPL meter reading 154.6 dB on a laptop during a bass tune. "Built to slam" band.
- `assets/shop.jpg` ← owner GBP photo: real storefront with the shop's signage/branding, carried brands (Rockford Fosgate, Pioneer, JVC) and phone **727-564-4806** printed (confirms the painted phone matches the GBP phone). Visit band.
- `assets/projects.jpg` ← owner GBP photo: project collage (custom interiors, subs, builds). Used only as a darkened background under the pull-quote divider.

**Unsplash / stock:** none used, so the global Unsplash dedup grep and the stock-vs-UNKNOWN-image-ID phash comparison are not applicable to this build (nothing to dedup — every asset originates from this business's own Google listing).

## Content — facts verified, nothing invented
- **Services** are grounded in the shop's own marketing (storefront/flyer photos list: Bluetooth, car &amp; truck accessories, car security alarms, GPS &amp; navi, mobile video, wheels &amp; tires, headlight restoration, home audio &amp; video) plus review evidence (infotainment/head-unit swaps, tough factory-radio integration, subs/custom boxes, custom door &amp; dash fabrication).
- **Brands strip** (Rockford Fosgate, Pioneer, JVC, Kicker) — the first three appear on the shop's own storefront/flyer; Kicker is named in a customer review (10&quot; Kicker sub). All grounded.
- **Reviews** are real Google reviews, verbatim with light normalization (spelling/typo fixes, trimmed to keep tasteful), attributed first name + last initial: Sandra M. (2015 Camry infotainment — Jolene/Calvin/Jethro, stands behind it), Paul E. (tough Mercedes old-radio swap), Bill J. (10&quot; Kicker bass build, "taste the music" — excerpted, verbatim), John D. (Jethro + sister + Calvin's perfect install), Chet S. (crumbling-dash Dodge Ram, "I got you," above and beyond). No review card fabricated.
- No founding year, email, license numbers, or pricing invented. No contact form. No fixed bottom mobile call bar (header call CTA is the persistent contact affordance; icon-only ≤600px, flush right; brand ≤2 lines, not clipped).
- JSON-LD `AutomotiveBusiness` with real phone, address, St. Petersburg / Tampa Bay areaServed, brands, and 4.6/64 aggregateRating; `openingHours Mo-Fr 10:00-17:30`.

## Verification
- puppeteer-core + system Edge, true 390 px and 1440 px full pages, plus 1440×900, 1366×768 fold shots and a 390×844 mobile fold.
- Zero horizontal overflow at 390 / 1366 / 1440 (scrollWidth == clientWidth at every width). Full hero stack (badge → headline → sub → CTA pair → 4.6 trust chip) visible with NO scroll at both 1440×900 and 1366×768. Mobile: headline + sub + both CTAs in the first viewport.
- Display font confirmed rendered (Big Shoulders condensed caps, not a fallback); `document.fonts.check` true for both families.
- All motion gated behind `prefers-reduced-motion` (aurora, EQ bars, button sheen, scroll reveals).

## Deploy
- `<meta name="robots" content="noindex">` + DEMO comment present. `.nojekyll` included.
- Public repo `wilsonramstead/audio-creations-st-pete`, branch `main`, Pages `main`/root.
