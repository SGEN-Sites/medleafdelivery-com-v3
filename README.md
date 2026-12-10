# MedLeaf Delivery: homepage enhancement preview

An **enhance-only** rebuild of the MedLeaf Delivery homepage (https://medleafdelivery.com/). Every word, heading,
image, logo, link, title, meta tag, canonical and JSON-LD block is kept exactly as the live page has it, and so is
the section order. This layer only adds interaction, motion and responsiveness, plus a few small UI labels
("Copied ✓", day tabs, "Close", "Read more", the city searches and the deal countdown) and the four declared
additions listed below. The reviews' Pause, Previous and Next buttons show icons only; screen readers hear "Pause reviews" (or "Play reviews"), "Previous reviews" and "Next reviews".

- **Preview:** the website link of this repository (top right of the repository page). The preview is `noindex`.
- **Version 3** (10 December 2026): the operator's third round. Version 3 changes look, motion
  and usability only. The SEO architecture is unchanged from version 2: the URLs, title, meta tags, H1, heading
  wording, body copy, images, links and section order are the same, except the declared additions listed below.
  The version 1 and version 2 previews stay online for side-by-side comparison.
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
| 7 | Motion trimmed | Gone: the category wall's rotation, the two drifting review rows, the looping map pings and the hero button's magnet. The app phone keeps its sway, tilt and drag (your call). |
| 8 | Performance | The CSS and JavaScript are minified at build time. Load-time numbers for version 3 are not measured yet (see QA verification). |
| 9 | Accessibility | The Premium Brands subtitle now passes 4.5:1. The reviews have a section heading, so the page outline is correct (the review titles no longer follow the H1 with no H2 between). |
| 10 | Typeface | Headings use a display face, chosen from three open-licence options: Unbounded (bold, self-hosted, SIL Open Font License). |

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

Run on [PENDING V3 RUN: published first, full QA follows] against this version (version 3) at 360, 390 and 1440 px (the keyboard and interaction checks also at 1024 px). The live site was compared with the same fixed
clock, and its trackers were blocked.

| Check | Brief requirement | Result |
|---|---|---|
| seoguard | The SEO freeze list matches 100% | [PENDING V3 RUN] |
| chromediff | Text, images and links match the baseline with zero missing; only motion and interaction differ | [PENDING V3 RUN] |
| formparity | The waitlist and contact forms keep their fields and endpoints | [PENDING V3 RUN] |
| contrast | Every new hover, focus and active state passes WCAG AA | [PENDING V3 RUN] |
| linkcheck | Zero broken links; every CTA routes to its original destination | [PENDING V3 RUN] |
| geosweep | The delivery-area search covers every active and coming-soon city | [PENDING V3 RUN] |
| Keyboard-only and reduced motion | A keyboard-only test and a test with reduced motion on | [PENDING V3 RUN] |
| Accessibility widget | (the live site's own widget, kept) | [PENDING V3 RUN] |
| Hero background video | Kept from the live site; reduced motion, keyboard, 44 px targets, LCP | [PENDING V3 RUN] |
| Lighthouse | Mobile and desktop; LCP < 2.5 s on mobile, CLS < 0.1, INP < 200 ms | [PENDING V3 RUN] |
| Tap response (INP) | INP < 200 ms | [PENDING V3 RUN] |
| Release gate | Our own definition of done for a preview (6 checks) | [PENDING V3 RUN] |

New labels that sit over a photo or a gradient (the "Shop {Category} →" labels, the countdown chip and the hero's
new chip and city check) cannot be measured from computed colours, so they are measured from pixels instead: the
text colour against the worst background pixel directly behind the letters. [PENDING V3 RUN]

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
   cards; their measured ratios there: [PENDING V3 RUN].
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
    poster: [PENDING V3 RUN]. Dropping the `poster` attribute would save that download wherever the video is used.
17. **The hero on small phones** (updated in version 3). Under 768 px wide the hero has no video and no pause
    button, so the card no longer has to keep clear of one. The hero gains the city check field and the "Today: N%
    off" chip and loses the countdown chip. Whether "Shop Everyday Deals" is on the first screen at 320 × 568,
    360 × 640, 375 × 667, 390 × 844 and 412 × 915, and whether the fixed accessibility button still covers part of
    it before the page scrolls: [PENDING V3 RUN].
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
