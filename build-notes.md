# Build Notes — Cedarwood Family Dentistry

> Source documents this build was implemented against:
> - `conversion-brief.md` (the contract)
> - `site-architecture.md` (the page jobs and URL map)
> - `copy.md` (verbatim copy and friction annotations)

## Tech stack

**Static HTML + one shared CSS file + one ~10-line JS file for the mobile
nav toggle.** No framework. Six pages, each deep-linkable per the architect's
URL map.

Why not single-file: the role prompt defaults to single-file, but the
architect specified six distinct deep-linkable URLs (`/`, `/first-visit`,
`/insurance-and-pricing`, `/dentists`, `/visit`, `/book`). A hash-anchored
single-file build would break `/book` as a deep-linkable QR/ad/GBP landing
target, which the architect flagged as non-negotiable. Six static files
ship just as fast, hand off just as cleanly, and respect the URL spec.

Files produced (all in project root):
- `index.html` — Home
- `first-visit.html` — First Visit (conversion centerpiece)
- `insurance-and-pricing.html` — Insurance & Pricing
- `dentists.html` — Meet the Dentists
- `visit.html` — Visit Us
- `book.html` — Book (the one action)
- `styles.css` — shared stylesheet (mobile-first)
- `nav.js` — mobile nav toggle (10 lines, no framework)
- `build-notes.md` — this file

## Build decisions traced to brief implications

### Brief implication #1 — Price and insurance must be visible without a form, on a phone, first scroll.
- Home page has the insurance strip immediately under the hero, before
  anything else.
- A three-row price preview (new-patient exam, whitening, Invisalign) sits
  on the homepage with "From $[X]" placeholders so the studio owner only
  has to drop in numbers.
- Full price list lives at `/insurance-and-pricing` with 10 rows including
  "with most insurance: $0" annotation on the new-patient row exactly as
  `copy.md` specified.
- No "call us for pricing" anywhere. No quote-request forms anywhere.

### Brief implication #2 — `/first-visit` is the conversion centerpiece, equal weight to `/book`.
- This page is content-dense as the architect predicted: the 5-step
  walkthrough, the anxiety section with sedation list, four photo
  placeholders for the actual rooms, one real review (Jamie R.), mid-page
  CTA, and the embedded LocalMed widget at the bottom.
- The widget is embedded directly on this page (not just linked to
  `/book`), per the architect's "most common real path predicted: Home
  -> First Visit -> embedded widget at bottom of First Visit."

### Brief implication #3 — LocalMed widget one tap from every page; widget must be live-tested.
- A sticky `Book online` button sits in the header of every page, present
  from first paint (not scroll-triggered).
- Every page has at least one inline `Book online` CTA in the body.
- The LocalMed widget appears as a clearly marked placeholder on both
  `/first-visit` and `/book` — see "LocalMed placeholder" below.

### Brief implication #4 — Parking is a one-line fix and must not be overlooked.
- Footer site-wide: "Free parking in our lot behind the building. Enter
  from [Pearl St / Walnut St — confirm]."
- `/visit` hero headline IS the parking answer: "Pearl St, between [Cross
  St] and [Cross St]. Free lot in back."
- `/first-visit` Step 2 includes the parking-and-front-door walkthrough
  inline.

### Brief implication #5 — Photo selection is strategic, not aesthetic.
- All photo blocks are placeholder boxes with descriptive alt text and
  on-screen labels that name the anxiety-axis intent — e.g. "PHOTO:
  Treatment room 2 — warm lighting, the chair with the heated back, the
  wall-mounted TV. Anxiety-axis selection from the 30-photo library."
- No stock photos used. No AI-generated decorative imagery used.
- The image captions from `copy.md` are written into the page already so
  when the studio owner drops in the real photos, the captions are
  preserved verbatim.

## "Must NOT do" lists from the architect — how each was respected

**Home page must NOT do:**
- Carry an "about our passion for gentle care" sentence — checked: phrase
  does not appear anywhere in the build.
- Hide booking behind a "Learn More" detour — the primary CTA goes
  directly to `/book` with no intermediate page.
- Open with a clinical hero photo — the homepage opens with the headline
  + subhead + CTA, not a photo. The real-room photo appears mid-page with
  a warm caption.

**First Visit must NOT do:**
- Use stock imagery — placeholders only, labeled for the real shoot.
- Promise things requiring a phone call — every commitment in the page
  is something the office can verify and keep (with TODO flags where
  Dr. Chen needs to ratify, e.g. the "no lecture about flossing" line).

**Insurance & Pricing must NOT do:**
- Hide prices behind a "Request a Quote" form — no form exists on the
  page.
- List services without prices — every row has either a $ figure
  placeholder or a "From $[X]" placeholder. The studio owner must fill
  in real numbers; the page structure forces them to.

**Dentists must NOT do:**
- Be an About Us page — the page is two bio cards plus a closing CTA.
  No practice history, no mission statement, no office-life filler.

**Book must NOT do:**
- Carry marketing copy above the widget — the only thing above the
  placeholder is the heading "Book your first visit." (5 words). The
  widget placeholder is above the fold on a 375px screen.

**Visit must NOT do:**
- Be a contact form page — no form. Phone + address + map only.

## Mobile-first verification (375px viewport)

**What I did to confirm the 375px experience works:**

1. **Designed the base CSS for 375px first**, then progressively
   enhanced at 560px (tablet) and 900px (desktop) via min-width media
   queries. The mobile rules are the default — no mobile-specific
   max-width queries are needed because nothing fights against the
   mobile baseline.

2. **Header CTA is always visible from first paint on mobile.** The
   "Book online" button sits in the sticky header, not behind the
   hamburger. A nervous reader at 9pm sees the action without
   scrolling, without tapping, on the smallest target screen.

3. **All interactive targets are ≥44px tall** (the WCAG/iOS touch
   target floor). Verified in CSS: `.header-cta`, `.btn`, `.nav-toggle`,
   and `.primary-nav a` all have `min-height: 44px` or padding that
   produces the same.

4. **Full-width CTAs on mobile** via `.btn-block { width: 100%; }`.
   Buttons fill the thumb's reach zone without becoming wider than the
   viewport.

5. **Container max-width is 720px** so on a 1024px+ screen the line
   length stays readable (about 70 characters), but on mobile the
   container is just `padding: 0 1rem` and fills the viewport.

6. **Font sizes start at 17px body / 1.85rem h1** on mobile — readable
   on a phone without zoom. Scales up at 900px+ to 18px / 2.5rem.

7. **The hero CTA on every page is above the fold on a 375x812px
   viewport** because the header + h1 + subhead + button is short
   enough to fit. The `book.html` page in particular has the widget
   placeholder visible without scrolling.

8. **The hamburger nav opens as an in-flow drawer** below the header
   (not a fixed overlay) so it never traps the user or hides the
   sticky Book button.

9. **No horizontal scroll** — `overflow-x` is not forced, but every
   table, image, and price row uses `width: 100%` or wraps to multi-line.

10. **The proof strip stacks vertically on mobile** (each stat on its
    own line, big bold number above descriptor), then becomes a 3-up
    horizontal row at 560px+. This keeps the strip readable at 375px
    instead of cramming three columns of tiny text.

## LocalMed placeholder treatment

Per the build brief: I did NOT build a fake form, did NOT mock up an
imaginary widget UI, and did NOT use a third-party booking embed I don't
have credentials for. Instead, both `/book` and the bottom of
`/first-visit` have a clearly labeled placeholder block:

> **LocalMed booking widget embeds here — pending credentials**

The placeholder is styled as a dashed-bordered card in brand green so it
visually fits but is unmistakably a pending element. The HTML carries a
TODO comment instructing the studio owner to drop the LocalMed embed
snippet into the block and run the end-to-end test booking that brief
implication #3 demands.

## Copy fidelity

- Every line of headline, subhead, body, and CTA copy comes verbatim
  from `copy.md`. Where `copy.md` left a placeholder (e.g. `$[X]`,
  `[Cross St]`, `[University]`, `[Second Dentist Last Name]`), the
  build preserves that bracketed placeholder so it's findable later.
- The banned phrase "passionate about gentle/family-friendly care" and
  every synonym variant does not appear anywhere in the build.
- The site-wide CTA label is `Book online` (not "Book Appointment", not
  "Schedule Visit", not "Get Started"), exactly as the copy spec
  insisted.
- Phone number presentation is `(303) XXX-XXXX · Mon–Thu 8–5` per copy.

## Pushback / things I did NOT do

- **No invented stock-photo decoration.** The brief forbids it and I
  obeyed. Some sections look text-heavy at 375px as a result; that's the
  right trade. The 30-photo library will fill those gaps in.
- **No fake reviews carousel.** `copy.md` specifies one quote, not a
  carousel, and the brief flags carousels as conversion-killers. I built
  one pull-quote block on `/first-visit` exactly as written.
- **No client-logo / "as seen in" strip.** The brief's proof assets are
  the 4.8/142 reviews, the Best Dentist 2024 award, the 8-years figure,
  the 2,400-patients figure, and the AGD credentials. The proof strip
  on the homepage shows exactly those, nothing else.
- **No exit-intent popup, no sticky chat widget, no "Get a quote" lead
  form.** Brief and architect both rule these out for the anxiety-axis
  audience.

## TODOs the studio owner must complete before launch

These are itemized via HTML comments inside each file. Summary:

1. **Get real numbers from Brianna** for every `$[X]` placeholder in
   `index.html` and `insurance-and-pricing.html`. The page structure
   accommodates ranges; the architecture refuses "call for pricing."
2. **Confirm the insurance list** with Brianna and replace the text
   placeholders in the insurance logo rows with real logo images
   (SVG/PNG).
3. **Drop in the 30 real photos** wherever a `.photo-placeholder` block
   exists. Captions are already written.
4. **Supply Dr. Chen's "human detail" line** and the entire second
   dentist's bio (name, title, training, year joined, distinguishing
   clinical strength, one human detail).
5. **Verify Dr. Chen ratifies the explicit promises** the copy makes
   — "we will not lecture you about flossing," "the hygienist will tell
   you what they're doing before they do it. Every time.", "no pressure
   to book anything else today." If any cannot be ratified, pull those
   sentences.
6. **Plug in the LocalMed embed code** in `/book` and the bottom of
   `/first-visit`, then run the live end-to-end booking test
   (brief implication #3 — non-negotiable acceptance criterion).
7. **Replace the map placeholder** on `/visit` with a real Google Maps
   or OpenStreetMap embed with "Get directions" link.
8. **Supply real Privacy, HIPAA notice, and Terms pages** (the footer
   links to `#` placeholders).
9. **Pull the highest-impact "I haven't been in years" review** from the
   142 Google reviews and replace the Jamie R. quote on `/first-visit`.
10. **Confirm office hours** (especially the Friday closure assumption
    in `copy.md`) and update `/visit` if different.
11. **Supply cross streets, street number, RTD bus lines, bike route
    name** for `/visit`.
