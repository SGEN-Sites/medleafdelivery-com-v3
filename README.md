# MedLeaf Delivery: homepage enhancement preview

An **enhance-only** rebuild of the MedLeaf Delivery homepage (https://medleafdelivery.com/). Every word, heading,
image, logo, link, title, meta tag, canonical and JSON-LD block is kept exactly as the live page has it, and so is
the section order. This layer only adds interaction, motion and responsiveness, plus a few small UI labels
("Copied ✓", day tabs, "Close", "Read more", the city searches and the deal countdown) and the declared
additions listed below. The reviews' Pause, Previous and Next buttons show icons only; screen readers hear "Pause reviews" (or "Play reviews"), "Previous reviews" and "Next reviews".

- **Preview:** the website link of this repository (top right of the repository page). The preview is `noindex`.
- **Version 3** (10 December 2026): the operator's third round. Version 3 changes look, motion
  and usability only. The SEO architecture is unchanged from version 2: the URLs, title, meta tags, H1, heading
  wording, body copy, images, links and section order are the same, except the declared additions listed below.
  The version 1 and version 2 previews stay online for side-by-side comparison. Version 3 also includes 19 inner
  pages restyled to the homepage design (see "What changed in version 3"); their words, links, headings, images and
  SEO tags are unchanged too.
- **Captured from:** the live homepage on Monday 7 December 2026 (Pacific time): the December deals
  ("DEC 1 – 31") and their images. The build clock is 2026-12-07 18:56 PT.
- **Stack:** static HTML, CSS and vanilla JavaScript. No framework, no library, nothing fetched on click. The CSS
  and JavaScript are minified at build time.

## How the page is put together

| File | What it is |
|---|---|
| `index.html` | The live homepage's own markup, with every section the live site streams in placed where it renders. Platform scripts removed (see below). |
| `styles/medleaf.css` | The live site's stylesheet, unchanged (tokens untouched). |
| `styles/overrides.css` | **Every new style.** Scoped under `html.ml-fx`, so if the enhancement script does not run, nothing in it applies. Uses only the site's own colours: navy/black, lime `#a8fc18`, pink, lavender, blue, white. |
| `scripts/site.js` | Vanilla stand-ins for what the live Next.js app does in the browser: age gate, mobile menu, Cities popover, waitlist modal, floating SMS button, today's deal by Pacific weekday, the "orders today" number, the hero's background video. |
| `scripts/enhance.js` | The enhancement layer, section by section (below). Add `?fx=off` to the URL to see the page without it. |
| `scripts/a11y-widget.js` | The live site's accessibility widget, kept. |

The stylesheets and scripts are served minified; the readable sources are in `src/`.

Rules the build follows: animate only `transform` and `opacity`;
`prefers-reduced-motion` turns off autoplay (the hero video included), marquees and one-shot reveals and leaves plain fades; nothing moves while
the visitor is meant to read it; every interaction works from the keyboard with a visible focus ring; touch targets are at least 44 × 44 px where that
does not cover a neighbour; with JavaScript off, every section shows its full content.

## What changed in version 3

Everything not listed here works as in version 2; the version 2 preview's README describes that layer section by
section. Version 3 uses no outside reference: the changes come from the operator's review of version 2.

| # | Section | What the visitor now experiences |
|---|---|---|
| 1 | Hero | A city check field: type a city name and the hero says whether MedLeaf delivers there. It takes city names only (ZIP codes need a ZIP list from you; see the change requests). A "Today: N% off" chip jumps to Today's Deal. The hero's countdown chip is gone. The "Shop Everyday Deals" button no longer moves toward the cursor. The headline's words reveal once, on load. On phones (under 768 px wide) there is no background video and no pause button: the still photo stays. |
| 2 | Google reviews | One row instead of two, on dark cards. Each review shows 4 lines, with "Read more" to open the rest. The section now has a heading: "4.9 from 2,397 verified reviews". |
| 3 | Today's Deal and Everyday Deals | Only Today's Deal keeps a live countdown; the Everyday card shows its end date instead. Today's Deal's percentage rolls up once. Deal cards light under the pointer (spotlight hover), and an underline slides between the weekly tabs. |
| 4 | Shop by Category | The rotating 3D wall is gone. Desktops show a still grid of the six cards; phones show a sideways swipe row. Every card opens its shop on the first tap. |
| 5 | Phones (bottom order bar) | "Text" joins Order Now and Call in the bottom bar. The floating text bubble hides while the bar shows, and the accessibility button docks above the bar. |
| 6 | Look, site-wide | One heading style: white, one size, left-aligned. The pink-to-blue gradient is kept for the hero's "Best Weed" only. Lime is kept for things you can press. One card style throughout. One continuous dark background (the Cities section is now dark). Headings reveal once as they come into view. The header's Order Now gets a slow shimmer. |
| 7 | Motion trimmed | Gone: the category wall's rotation, the two drifting review rows, the looping map pings and the hero button's magnet. The app phone keeps its gentle sway, mouse tilt and drag from version 2; with reduced motion it rests still. |
| 8 | Performance | The CSS and JavaScript are minified at build time. Version 3's load time was measured in a lab test, not with Lighthouse (see QA verification). |
| 9 | Accessibility | The Premium Brands subtitle now passes 4.5:1. The reviews have a section heading, so the page outline is correct (the review titles no longer follow the H1 with no H2 between). |
| 10 | Typeface | Headings use a display face, chosen from three open-licence options: Unbounded (bold, self-hosted, SIL Open Font License). |
| 11 | Hero layout ("Kinetic Bento") | The hero's content now sits in a grid of tiles. The deal tile shows today's two deals as big figures (for example "60% OFF" and "50% OFF"), the deal brands' logos in white, and a divider between the two deals. The deal text itself is unchanged and stays on the page. |
| 12 | Hero cursor spotlight | On desktops with a mouse, a soft light follows the cursor under the hero tiles. Its edges fade out on all four sides, and from 1280 px wide it stops at the video tile's border, so the light never falls on the video. Off with reduced motion and with the widget's "Stop Animations". |
| 13 | Deal carousel | Today's Deal and Everyday Deals sit in one carousel with two tabs, "Today's Deal" and "Everyday Deals". Each deal card has a "More details" button ("Less details" when open) that shows the rest of the card's text. |
| 14 | Week schedule | The seven day banners of the weekly deals show as a gently concave carousel (from 768 px wide): the centre banner flat and largest, its neighbours turned toward it, smaller and dimmed. The day tabs, Previous and Next buttons, arrow keys, a drag or swipe, or a click on a side banner move it; it never turns on its own. Phones, reduced motion and "Stop Animations" get a flat sideways row with the same buttons. |
| 15 | App section | The App Store and Google Play badges now sit right under the phone, centred. The badges drawn inside the phone's screen are gone. The three App Store reviews fill the column beside the phone and drift slowly upward in a loop, with soft fades at the top and bottom and a Pause button (they also stop under the mouse and while a review has keyboard focus). With reduced motion or "Stop Animations" the three reviews stand still and there is no button. |
| 16 | Inner pages | 19 inner pages are restyled to the homepage design (below). |

### Inner pages in version 3

Version 3 now includes 19 inner pages restyled to the homepage design: Deals, Rewards, FAQs, About, Contact, the
Weed Delivery hub and its 13 city pages (Bonsall, Carlsbad, Del Mar, Encinitas, Escondido, Fallbrook, Murrieta,
Oceanside, Poway, San Marcos, Solana Beach, Temecula and Vista). The Deals page shows the weekly deals in the same
concave carousel as the homepage's week schedule, with a tab for each day. Their words, links, headings, images and
SEO tags are unchanged from the live pages. The blog, legal, Spanish and product delivery pages are not part of the
preview: links to them still go to the live site.

The multi-page check covered all 20 pages (the homepage and the 19 inner pages) at 1440, 390 and 360 px, and all
20 pass: 0 console errors, 0 pages that scroll sideways, 0 broken images, the SEO head the same as the live page's,
no wording changed, and a visible keyboard focus ring on every tab stop. The first full run passed 19 of the 20;
the Deals page failed on 2 lines of text (the new "Today's Deal" pill, shown in capitals, was not yet on the list of
additions). After that fix the final full run, on the build published here, passed all 20 pages. A second check of all 20 pages at 1440 and 390 px also found 0
console errors, 0 pages with sideways scroll, 0 broken images, 0 SEO head differences and 0 pages with frozen text
removed or undeclared text added. One warning is left on each inner page: the `ai-catalog` link in the page head
is written as the full live address (`https://medleafdelivery.com/.well-known/ai-catalog.json`) instead of
`/.well-known/ai-catalog.json`.

## Declared additions (new UI, nothing frozen changed)

These four items are new on the page. Each adds words; none replaces or moves a frozen word, link, image or
heading.

1. **Hero city check.** Label "Check your city", placeholder "Your city". Results: the city's name with "We deliver
   here" (a link to that city's page) or "Join the waitlist" (opens the waitlist with the city preselected), or "Not
   on our delivery list yet." with "See all cities" (goes to the Cities section).
2. **"Today: N% off" chip** in the hero, where N is today's deal percentage. It jumps to Today's Deal.
3. **Reviews heading (H2):** "4.9 from 2,397 verified reviews". This adds one heading to the frozen outline: an H2
   before the review titles. Its figures are the hero's own rating line.
4. **"Text" button** on the bottom order bar, next to Order Now and Call.

### Full list of visible text version 3 may add

Our checks accept new text only if it is on this list (24 entries); anything else fails them. The four items above
are part of it.

**Homepage**

1. The reviews heading (H2) "4.9 from 2,397 verified reviews", once.
2. The hero chip "Today: N% off", where N is today's deal percentage; a link to Today's Deal.
3. The "Text" button on the phones' bottom order bar; it opens a text message to the page's own text-us number.
4. The Everyday Deals card's end-date chip, "Through" plus a month and day (for example "Through Dec 31"),
   which replaces its countdown.
5. The hero city check's label, "Check your city".
6. The hero city check's placeholder, "Your city".
7. While the hero city field waits, its placeholder types out the names of the delivery cities (taken from the
   Cities section's own list), then returns to "Your city".
8. The hero city check's result "We deliver here", a link to that city's page.
9. The hero city check's result "Join the waitlist" (inside the city check only; the same words on the Coming Soon
   city cards are live text).
10. The hero city check's result "Not on our delivery list yet."
11. The hero city check's link "See all cities", to the Cities section.
12. The city search status wording "✓ We deliver here".
13. The city search status wording "Coming soon, join the waitlist".
14. The city search status wording "No match".
15. The hero city check may sit in a form holding only its field and at most one button.
16. The placeholder "Search your city" of the Cities section's search (added in version 2, listed so the list is
    complete).
17. The deal tile's big figures, in the form "60% OFF" and "50% OFF" (up to four), one per deal group, taken from the
    tile's own deal text. Screen readers skip them; the deal text stays on the page.
18. The deal tile's brand logos in white: Jeeter, Maven Genetics, PlugPlay, Alien Labs, Connected Cannabis Co. and
    Hashish, each with the brand's name as its alt text (up to 12 images).
19. The deal carousel's tab "Everyday Deals" (the "Everyday Deals" card heading is live text).
20. The deal carousel's tab "Today's Deal", and the "Today's Deal" pill on today's banner in the week schedule
    carousel (screen readers skip the pill). The "Today's Deal" badge on the card is live text.
21. The deal cards' button "More details".
22. The same button's label while open, "Less details".

**Inner pages**

23. The Deals page's day tabs, "Monday" to "Sunday" (each from its card's heading without the word "Every").
24. The Deals page's "Today's Deal" pill on today's card (shown in capitals; screen readers skip it).

## Change requests for the client (not in this preview; they touch frozen content)

Each of these changes a frozen word, link, image or the section order, so it needs your approval before anyone
makes it on the live site.

1. **Deal buttons.** Point each deal's button at `/menu/deals/` or at its brand's filter, instead of `/menu/`.
2. **Brand links.** The Quiet Kings and Up! brand links contain stray spaces; remove them.
3. **Broken links.** Confirm the Vapes category link and the App Store links (both answer 404 on the live site;
   client note 3).
4. **Hero deal.** Feature the bigger of today's two deals in the hero.
5. **Section order.** Hero, deals, categories, reviews, How It Works, coverage, app.
6. **Deal cards.** Shorten each to one line plus brand chips, and crop the banner images to the product art.
7. **Stay in the Loop.** Add an email or SMS opt-in, or retitle the section (client note 1).
8. **Phone number.** Show it once, above the city grid.
9. **"Trending now".** A row of 6 to 8 products with prices, taken from the shop's menu.
10. **ZIP codes.** A ZIP list, if the hero's city check should accept ZIP codes.

## Removed from the preview only

Platform runtime, not content. None of it is visible on the page:

- Next.js runtime scripts (30): the preview renders the same markup statically.
- Google Tag Manager (3) and the Cloudflare Insights beacon (1): analytics.
- The Cloudflare email-protection decoder (1): the two protected email links were decoded at build time, so they
  read as on the live page.
- The WebMCP tools script (1): it answers AI agents by calling the site's `/api/…` endpoints, which a static
  preview does not have.
- Cloudflare Turnstile on the waitlist: it only works on the live domain (see client notes).

## QA verification

Run on 10 December 2026 against this version (version 3) at 360, 390 and 1440 px (this time the keyboard and
interaction checks ran at those three widths, not at 1024 px; the hero video checks also ran at 14 screen sizes from
320 × 568 to 1920 × 1080). The live site was compared with the same fixed clock, and its trackers were blocked.
Summary: of the 13 automated homepage checks, 10 pass (the SEO freeze-list check after a re-run); linkcheck fails
only on 3 links that are broken on the live site too; chromediff fails mostly on changes to the live site since
capture (8 other items are explained in its row); the hero video fails one lab speed test. Lighthouse was not run.

| Check | Brief requirement | Result |
|---|---|---|
| seoguard | The SEO freeze list matches 100% | **PASS.** 534 of 534 frozen items (100%) in the built files and in the rendered page; 0 missing, 0 violations, section order unchanged. The freeze-list check first flagged two version 3 entries ("Today's Deal" on the new tab and on the Deals page pill) because the same words are also frozen live text; after that fix the freeze-list check and the rendered check were re-run and both pass. |
| chromediff | Text, images and links match the baseline with zero missing; only motion and interaction differ | **FAIL, mostly because the live site changed.** At 360, 390 and 1440 px: 70 failures each, of which 62 are changes on the live site since our 7 December capture (13 text lines, 2 images, 47 links). The other 8: the six white brand logos of the new hero deal tile (declared addition 18, but this comparison did not match them to it), one All-in-Ones category card link to `/menu/` that the live page does not have, and one "Order Now" link to the shop menu that the live page showed once more than the preview. No text is missing. |
| formparity | The waitlist and contact forms keep their fields and endpoints | **PASS.** 56 of 56 field rows match; the endpoint is unchanged (`POST https://medleafdelivery.com/api/join-waitlist`); contact details 4 of 4; 9 of 9 behaviour checks; the preview sent 0 requests to `/api/`. |
| contrast | Every new hover, focus and active state passes WCAG AA | **PASS.** 117 items measured at 390 px and 123 at 1440 px: 0 new failures, 0 inherited failures. Items over photos or gradients (118 at 390 px, 156 at 1440 px) cannot be measured this way; the new labels among them are measured from pixels (below). |
| linkcheck | Zero broken links; every CTA routes to its original destination | **FAIL, on links that are also broken on the live site.** 61 unique links: 58 work, 3 broken, and all 3 are broken on the live site too (HTTP 404): the App Store page for "MedLeaf Dispensary" (`apps.apple.com/us/app/medleaf-dispensary/id6754936154`), its "see all reviews" link, and the shop's Vapes category (`/menu/categories/disposable-vape/`). See client note 3. Every shop button goes where the live one does (17 of 17). |
| geosweep | The delivery-area search covers every active and coming-soon city | **PASS.** 240 of 240 checks: 13 delivery cities and 16 coming-soon cities at 3 widths. |
| Keyboard-only and reduced motion | A keyboard-only test and a test with reduced motion on | **PASS.** The interaction checks passed 251 of 251 at 1440 px, 240 of 240 at 390 px and 240 of 240 at 360 px, including a keyboard-only tour of every tab stop (152 at 1440 px, 151 on phones). With reduced motion on, the hero video goes and the photo shows (row below). |
| Accessibility widget | (the live site's own widget, kept) | **PASS.** 97 of 97 checks at 390 and 1440 px. Its "Stop Animations" leaves 0 animations and 0 transitions running, and also stops the hero video. |
| Hero background video | Kept from the live site; reduced motion, keyboard, 44 px targets, LCP | **44 of 45 checks pass.** At 1440 px the video loads after the page, plays, has a 44 × 44 px pause button that works by mouse and keyboard, and stops with reduced motion, "Stop Animations", the age gate and JavaScript off. Under 768 px there is no video, no video download and no pause button. The one failure is a lab speed test at 390 px (CPU slowed 4 times, about 1.6 Mbps, 150 ms delay): the largest image (the phone hero photo, not the video) appeared at 3.08 s on our test server, which does not compress files. With compression like GitHub Pages uses, the same image appeared at 1.04 s (median of 5 runs, same throttling); the published version 3 measured 0.98 s. |
| Lighthouse | Mobile and desktop; LCP < 2.5 s on mobile, CLS < 0.1, INP < 200 ms | Not run for version 3. |
| Tap response (INP) | INP < 200 ms | **PASS.** 43 taps and key presses at 390 px with the CPU slowed 4 times: the slowest took 128 ms. |
| Release gate | Our own definition of done for a preview (29 checks) | **Not ready: 14 pass, 5 fail, 10 unproven.** The 5 failures: C03, one page could not be fetched, and it is Cloudflare's email-obfuscation link, not a page (the build writes the address as a plain email link); C07, 9 images could not be downloaded because they answer 404 on the live site, used only by the Spanish blog pages, which are not built (client note 24); C22, pixel match to the old design, which version 3 changes on purpose; C23, the gate's own responsive sweep was not re-run for version 3 (its stored result dates from 8 December; our own multi-page checks cover 1440, 390 and 360 px); C25, handoff documents (`DEPLOY.md`, `BRAND-SYSTEM.md`, `CHANGE-LOG.md`) not written yet. The 10 unproven checks have no report for this build: their input files were not produced, or their reports date from 8 December. |

New labels that sit over a photo or a gradient (the "Shop {Category} →" labels, the countdown chip and the hero's
new chip and city check) cannot be measured from computed colours, so they are measured from pixels instead: the
text colour against the worst background pixel directly behind the letters. Result: **PASS**, 18 label states
measured, 0 below WCAG AA, 0 not shown.

## Client notes

Things we noticed but did not change, because the brief freezes them or they are a decision for you. Notes marked
**(updated in version 3)** or **(new in version 3)** differ from the version 2 list.

1. **Email sign-up** (updated in version 3). "Stay in the Loop" promises deals by email, but the section has no
   email field. As instructed, none was added. Adding one needs a list provider (and its endpoint) from you. It is
   now also change request 7: add an email or SMS opt-in, or retitle the section.
2. **Waitlist on the preview.** The form keeps the live fields and endpoint, but the live endpoint requires a
   Cloudflare Turnstile token that is only issued on medleafdelivery.com. So the preview never sends, and says
   "Preview only: not sent". On the live domain, keep Turnstile when this layer is merged.
3. **Broken links on the live site** (kept as they are): the App Store links for "MedLeaf Dispensary"
   (`apps.apple.com/us/app/medleaf-dispensary/id6754936154`, twice, plus its "see all reviews" link) answered
   HTTP 404 on 2026-12-08, and so did the shop's "Vapes" category (`/menu/categories/disposable-vape/`). See
   change request 3.
4. **Brand logos with the wrong alt text** on the live page (kept word for word): the City Roots logo says
   "Raw Garden", Lights Out says "Stiiizy", Quiet Kings says "Kiva", Direct says "Jetty Extracts" and UP! says
   "Wyld". This affects screen readers and image search.
5. **The 4.9 rating pill** (updated in version 3) sits next to the Weedmaps icon ("4.9 · 2,397 verified
   reviews"), and, as the brief asked, it scrolls to the Google reviews section. If the rating is Weedmaps', you may
   prefer it to link to your Weedmaps page. The new reviews heading ("4.9 from 2,397 verified reviews") uses the
   same figures over the Google reviews, so the same question applies to it.
6. **"Orders today."** The live server HTML says "0", and the live page's script then calculates the number from
   the time of day (0 before 8:00 PT, rising to 500 at 21:30); it is not read from orders. The preview keeps that
   behaviour as found, and writes the number into the HTML so it never shows 0. Please confirm you are
   comfortable showing it.
7. **Contrast on the live page** (updated in version 3; kept because colours are brand-frozen): the review
   sign-offs and dates ("Linz2772", "Dec 2025", …) at 3.94:1, "We're here to help" at 3.8:1 and "$75 minimum
   order for this app offer" at 4.16:1. AA needs 4.5:1. "We partner with the most trusted names in cannabis" (the
   Premium Brands subtitle, 4.28:1 on the live page) now passes 4.5:1 in this preview. The reviews now sit on dark
   cards; their measured ratios there (computed text colour against the card's background, at 1440 and 390 px
   alike): the App Store review sign-offs and dates ("Linz2772", "Dec 2025", …) 7.36:1 (`#a1a1aa` on `#0d111b`),
   and the Google review names and dates ("Chad Buck", "11/18/2025", …) 9.67:1 (`#b4bac4` on `#0d111b`). Both pass
   AA in this preview.
8. **Em dashes.** The only em dashes on the page are in three of the live review sign-offs (before "Linz2772",
   "E-2112" and "Farfie7"). They are kept verbatim.
9. **Holiday hours.** The live site's code still carries last season's "Adjusted Holiday Hours" notice
   (31 December 2025 and 1 January 2026). It is not on the homepage as captured and is not in this preview. If
   you want one for this season, the dates need updating.
10. **Defects on the live homepage that this preview fixes** (updated in version 3): the header scrolls away
    instead of sticking; sections can render blank or late while scrolling; How It Works step 3 can stay blank; a
    vertical swipe that starts on the reviews row does not scroll the page on phones; the accessibility widget's
    own styles never compiled; several touch targets are under 44 px; the review titles follow the H1 with no H2
    between (the declared reviews heading fixes the outline).
11. **Still under 44 px:** five city links in the footer's dense list at 360 px (for example "Del Mar" at 51 × 23 px
    and "Vista" at 44 × 23 px). A bigger touch area would cover their neighbours, so they keep the live size.
12. **Layout on phones** (updated in version 3). Shop by Strain and Shop by Category are horizontal swipe rows, so
    the page is shorter; the city search adds about 100 px above the city cards, and the hero's city check adds a
    field to the hero.
13. **Preview only:** a `noindex, nofollow` robots tag, no analytics, no Turnstile and no WebMCP. The app
    manifest's icon and start addresses are written relative to the manifest, so they also work from the preview's
    subfolder (at a site root they name the same files). When this layer goes onto the live site, all of these
    stay as they are there.
14. **Age gate on small phones.** At 360 px the age-gate box's text lines end 2 px past the right edge of the
    screen, on the live site and in the preview alike (the preview keeps the live markup and styles). Nothing
    scrolls sideways.
15. **Hero scroll effects not reproduced.** On the live site, the hero's background (the photo, and the video
    inside it) drifts down as the hero scrolls away, up to 30% of its height, and the hero's content (the card)
    fades out over the first half of that scroll. This preview has neither: the first build did not capture
    them. They can be added on request (off with reduced motion, like every other effect here).
16. **Hero video poster** (updated in version 3). The video's poster is the desktop photo (87 KB). On the live
    site phones download it on top of their own 34 KB photo, for an image that shows at most for a moment before
    the video's first frame. In version 3, phones under 768 px wide get no video; whether they still download the
    poster: they do not. At 390 × 844 the page (loaded, then scrolled to the bottom and back) requested only the
    phone photo (`hero_img_medaleaf__2_-mobile.webp`), never the desktop photo used as the poster, and had no video
    element. Dropping the `poster` attribute would save that download wherever the video is used.
17. **The hero on small phones** (updated in version 3). Under 768 px wide the hero has no video and no pause
    button, so the card no longer has to keep clear of one. The hero gains the city check field and the "Today: N%
    off" chip and loses the countdown chip. Whether "Shop Everyday Deals" is on the first screen at 320 × 568,
    360 × 640, 375 × 667, 390 × 844 and 412 × 915, and whether the fixed accessibility button still covers part of
    it before the page scrolls (measured with the age gate already passed):

    | Screen | "Shop Everyday Deals" fully on the first screen | Accessibility button over it |
    |---|---|---|
    | 320 × 568 | No: the button starts at 555 px, so 13 of its 48 px show | No |
    | 360 × 640 | Yes (537 to 585 px) | Yes, a little: it covers 176 px² of the button's bottom-left corner (about 26 × 8 px), clear of the words |
    | 375 × 667 | Yes (524 to 572 px) | No |
    | 390 × 844 | Yes (568 to 620 px) | No |
    | 412 × 915 | Yes (574 to 626 px) | No |

18. **Text-us button glow** (updated in version 3). When the floating text-us button springs in from the right
    (after the first 50 px of scroll), its glow passes the right edge of the screen for a moment, on the live site
    and in the preview alike (at 360 px its right edge runs from 408 to 331 px on both). Settled, the button sits at
    280 to 336 px across and its glow ends at 334 to 344 px, again on both. Nothing scrolls sideways. On phones it
    now hides while the bottom order bar shows, as the bar has its own "Text" button.
19. **Shop by Strain subtitles over the art.** INDICA's subtitle "Unwind & Unplug" is white at 90% over the lime
    card art, under the live dark gradient. Measured against the pixels behind its letters it reaches only about 2.2
    to 2.7:1 (WCAG AA asks 4.5:1 for text this size); CBD's subtitle measures 3.2 to 5.4:1. The card art, markup
    and styles are the live ones, unchanged here, and the preview measures the same with this layer switched off.
    A stronger gradient behind the subtitles would fix it, if you want that.
20. **City check takes city names only** (new in version 3). The hero's city check matches the delivery and
    coming-soon cities by name. It does not accept ZIP codes: that needs a list of the ZIP codes you
    deliver to (change request 10).
21. **Heading typeface** (new in version 3). The headings' display face is chosen from three open-licence options.
    Your pick: Unbounded, used for the H1 and every section heading; body text stays Inter.
22. **"Coming soon" towns on the Contact page** (new in version 3). On the preview's Contact page, each "Coming
    soon" town button opens the waitlist with that town already chosen in its Location list, the way the homepage's
    Coming Soon tiles do. Without the live site's app code the buttons did nothing in the preview. We have not
    confirmed what these buttons do on the live site.
23. **Small footer links on the inner pages** (new in version 3). The inner pages' small footer links are under
    44 px tall, as they are on the live site, and keep the live size (as on the homepage, note 11). The multi-page
    check reports these small touch targets as warnings, not failures: 6 on each city page and 50 on the Weed
    Delivery hub.
24. **Broken images on the live Spanish blog pages** (new in version 3). Nine images answer HTTP 404 on the live
    site itself: `/images/juneUpdated/1.png`, `2.png`, `4.png`, `5.png`, `6.png`, `7.png`, `8.png`, `9.png` and
    `10.png`. Only the Spanish blog pages use them, and this preview does not build those pages (they link to the
    live site), so nothing in the preview is affected. On the live site the images need restoring or removing.
