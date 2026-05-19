# Site Architecture — Cedarwood Family Dentistry

> Source: derived from `conversion-brief.md` (the contract). Vertical pattern:
> appointment/booking, anxiety/avoidance sub-type.
>
> Three brief sections are flagged **UNCONFIRMED** (the one action, the one
> audience, the measurable target). This architecture is built against the
> brief's working hypotheses — online booking via LocalMed, nervous adult new
> patient, LocalMed-tracked bookings — and the places that would flip if those
> hypotheses came back different are called out in "Decision points that flip
> if the UNCONFIRMED hypotheses change" at the bottom.

---

## Page list (with the ONE job of each)

Six pages. The page count was tested against the brief, not against the
vertical's standard page set: each page below has a job that maps back to the
brief's one action or to a named friction item. Anything that did not pass
that test is in "What we deliberately left out" below.

### 1. Home — `/`
**One job:** In the first mobile scroll, prove the four things a nervous
adult evening-browser needs proved (we take your insurance, we'll be gentle,
here's what it costs, here's where we are) and send them either to the
booking widget or to the First Visit page.

**Must NOT do:** Sell services it doesn't have a price for. Carry an
"about our passion for gentle care" sentence (the brief explicitly bans
this). Hide the booking action behind a "Learn More" detour. Open with a
hero photo that's clinical or stocky.

**Where the one action lives on this page:** Sticky "Book Online" button
top-right on mobile, present from first paint. Inline LocalMed CTA in
hero, again after the insurance strip, again at the bottom. The hero CTA
goes to `/book` (full widget page); the sticky button goes to the same.

---

### 2. First Visit — `/first-visit`
**One job:** Convert the 9pm couch-browser who has been putting off the
dentist for three years. Defuses dental anxiety with (a) a procedural
walkthrough of what literally happens on a first visit, (b) explicit
acknowledgment that anxiety is common and welcome, (c) sedation /
gentle-care options, (d) real photos of the actual treatment rooms and the
dentist who will see them. This is the conversion centerpiece per the
brief — equal weight to the booking page itself.

**Must NOT do:** Be a generic "New Patient Information" page with forms
to download. Use stock imagery. Use the word "family" as a substitute for
specifying who this page is for. Promise things that require a phone call
to confirm.

**Where the one action lives on this page:** Booking CTA after the
walkthrough section ("Ready when you are — book your first visit") and at
the bottom. Embedded LocalMed widget at the bottom of the page so a
nervous reader who has been convinced does not have to navigate elsewhere
to act.

---

### 3. Insurance & Pricing — `/insurance-and-pricing`
**One job:** Answer the two most-asked phone questions on the page,
without a form. Show insurance logos for accepted plans (friction #1).
Show self-pay ranges or "from $X" for the services people ask about most:
new-patient exam + cleaning + x-ray, whitening, Invisalign, sedation
(friction #3). Replace "call us for pricing" entirely.

**Must NOT do:** Hide prices behind a "Request a Quote" form. List
services without prices. Pad the page with marketing copy about each
service when the visitor came for one number.

**Where the one action lives on this page:** "Book your new-patient
visit" CTA after the new-patient pricing line. Sticky booking button
remains on mobile.

---

### 4. Meet the Dentists — `/dentists`
**One job:** Make Dr. Chen and the second dentist real, named, human
people the nervous-adult visitor can pre-meet. Photo of each, short bio
that says where they trained, how long they've been at Cedarwood, one
thing they actually care about (not "passionate about gentle care"), and
the AGD membership shown as a small credential badge.

**Must NOT do:** Be a separate "About Us" page with practice history,
mission statement, or office-life filler. Use formal headshot-only photos
when warm, in-room photos exist. List every team member — the brief
specifies *the dentists* as the trust unit.

**Where the one action lives on this page:** Booking CTA next to each
dentist's bio ("Book a first visit with Dr. Chen"). If LocalMed supports
provider selection, link directly to that filtered widget state.

---

### 5. Book — `/book`
**One job:** Host the LocalMed widget at full width on mobile with zero
distractions, so a visitor arriving here from anywhere (homepage CTA,
sticky button, ad, QR code, Google Business Profile booking link) can
complete a booking in the fewest possible taps. Deep-linkable.

**Must NOT do:** Carry marketing copy above the widget that pushes it
below the fold on a phone. Require account creation before showing
availability. Be reachable only from the homepage.

**Where the one action lives on this page:** It IS the one action. The
page is the widget. A small reassurance block below it ("If you'd rather
call: (303) XXX-XXXX, M–Th 8–5") is the only secondary content.

**Acceptance criterion (non-negotiable, from brief implication #3):**
end-to-end live test before launch — a real booking submitted through
this page must land in the LocalMed calendar AND trigger the front-desk
notification. No exceptions.

---

### 6. Visit Us — `/visit`
**One job:** Tell a visitor how to physically get to and into the office
on the day of their appointment. Address, map, hours, phone, and — the
brief flags this explicitly — the free parking lot behind the building
and which street to enter from.

**Must NOT do:** Be a generic "Contact Us" page with a form that emails
the office. Bury the parking line in a paragraph. Hide the phone number
behind a click-to-reveal interaction.

**Where the one action lives on this page:** Booking CTA at the top
("Already coming in? Book online before you drive over"). Phone number
prominent for the smaller share of visitors who prefer to call.

---

## Primary path: entry to the one action

```
Google search ("Boulder dentist" / "Cedarwood Dental")
        │
        ▼
   Home  ──────────────────────► /book  (one tap, sticky button or hero CTA)
        │
        ├─► /first-visit  ─────► /book  (booking CTA + embedded widget at bottom)
        │
        ├─► /insurance-and-pricing  ─► /book  (CTA after new-patient price)
        │
        ├─► /dentists  ─────────► /book  (CTA per dentist; provider-filtered if supported)
        │
        └─► /visit  ────────────► /book  (CTA at top)
```

**Shortest path from any entry to the one action: one tap** (sticky
booking button is present site-wide on mobile, per brief implication #3).

**Most common real path predicted:** Home → First Visit → embedded widget
at bottom of First Visit. The nervous-adult audience does not book from
the homepage on first pass; they read the First Visit page first, then
book. This is why First Visit gets its own embedded widget rather than
just a link to `/book`.

---

## Where the conversion action appears site-wide

| Surface | Booking action present? | Notes |
|---|---|---|
| Mobile sticky header | Yes — "Book Online" button, every page | Present from first paint, not after-scroll |
| Desktop header | Yes — "Book Online" CTA button rightmost | After "Visit Us", before the phone number |
| Home hero | Yes — primary CTA to `/book` | Above the fold on mobile |
| Home — after insurance strip | Yes — secondary CTA | After friction #1 is resolved |
| Home — footer of page | Yes — closing CTA | |
| First Visit — mid-page | Yes — after procedural walkthrough | |
| First Visit — bottom | Yes — embedded LocalMed widget itself | |
| Insurance & Pricing — after new-patient row | Yes — CTA | |
| Dentists — under each bio | Yes — provider-filtered if supported | |
| Visit Us — top | Yes — top CTA | |
| Footer (site-wide) | Yes — "Book Online" link in footer column | |
| 404 page | Yes — booking link in 404 recovery copy | |

The action is reachable from every page, never more than one tap away on
mobile, and embedded directly (not just linked) on the two pages the
nervous-adult audience is most likely to convert from (First Visit and
Book).

---

## Navigation spec

**Mobile header (collapsed):** Logo (left) · "Book Online" button (right,
sticky). Hamburger reveals: Home, First Visit, Insurance & Pricing,
Dentists, Visit Us, Book Online.

**Desktop header:** Logo · First Visit · Insurance & Pricing · Dentists ·
Visit Us · (303) XXX-XXXX · **Book Online** (button).

Five nav items plus phone plus CTA. Within the 4–7 rule. Order is by
priority for the nervous-adult audience: First Visit first because it is
the conversion centerpiece, not About-style "filler" first.

**Footer:** Single block. Address with parking line. Hours. Phone.
"Book Online" link. Three legal links (Privacy, HIPAA notice, Terms).
No mega-footer — there isn't enough content to justify one and a fat
footer dilutes the booking CTA.

**Breadcrumbs:** Not used. Site is one level deep; breadcrumbs would add
visual noise on mobile without adding navigational value.

---

## URL map

| Page | URL | Parent | Nav location | Priority |
|---|---|---|---|---|
| Home | `/` | — | Logo / hamburger | High |
| First Visit | `/first-visit` | Home | Header (1st item) | High |
| Insurance & Pricing | `/insurance-and-pricing` | Home | Header (2nd) | High |
| Dentists | `/dentists` | Home | Header (3rd) | High |
| Visit Us | `/visit` | Home | Header (4th) | Medium |
| Book | `/book` | Home | Header CTA + sticky | High (the action) |

All URLs lowercase, hyphens not underscores, no trailing slash, no dates,
no IDs. `/insurance-and-pricing` is slightly long but reads cleanly and
is what people will search for; `/pricing` alone would mis-signal that
the page is only about cost.

---

## What we deliberately left out (and why)

These pages are common in the appointment/booking vertical's "standard
page set" and would normally appear by default. Each was tested against
the brief and cut. If the studio owner wants any of these added, it
should be a conscious decision against the budget and the one action,
not a default inclusion.

- **Separate Services hub + per-service pages (Whitening, Invisalign,
  Cleanings, Sedation, Crowns, etc.).** Cut. The brief says price and
  insurance must be visible without a form — the question visitors
  actually ask is "do you do X and what does it cost," and that's
  answered by Insurance & Pricing as a single grouped list. A full
  service tree would add 5–8 pages, push the build over budget, and
  give visitors more places to bounce before reaching the booking
  widget. **Flip this decision if the one action turns out to be a
  sedation/consult request instead of an online booking** — see below.

- **Generic "About Us" / practice history page.** Cut. The brief
  identifies the dentists as the trust unit, not the practice as an
  institution. The 8-years-in-operation, ~2,400 patients, Best Dentist
  award, and AGD credentials all live as proof on Home and Dentists,
  where they convert. A standalone About page would absorb proof
  assets without converting and dilute the path to booking.

- **Blog / News / Resources.** Cut. The brief does not justify it,
  the audience is not arriving via content marketing (they are
  arriving via local search and Google Business Profile), and a
  blog at this scale almost always becomes either abandoned (worse
  than not having one) or a budget sink. If SEO surface area becomes
  a goal later, revisit — but not in this build.

- **Family / Pediatric / Children's Dentistry page.** Cut for this
  build. The brief identifies the nervous adult new patient as the
  audience and explicitly states writing for that audience also serves
  families. A children-specific page would split focus. **Flip this
  decision if the one audience turns out to be "young families with
  kids" instead of nervous adults** — see below.

- **CU Students page.** Cut. Same logic — supports the same audience
  as nervous adults (price-sensitive, evening-bookers, mobile, no
  insurance comprehension). A dedicated student page would not pay
  for itself.

- **Testimonials / Reviews page.** Cut as a standalone. Reviews are
  load-bearing proof and live inline on Home and First Visit, where
  they convert. A dedicated reviews page collects them in a spot no
  one navigates to.

- **Patient forms / portal page.** Cut. The brief's friction list
  does not include forms as a leak, and a forms page in the public
  nav signals "paperwork" to a nervous browser at 9pm — the opposite
  of the tone the brief sets. Existing patients who need forms can
  access them via a footer link or the booking confirmation email.

- **Contact form on Visit Us.** Cut. The brief flags that the office
  is unstaffed 7–10pm exactly when the audience is browsing — a
  contact form during that window is a promise the practice cannot
  keep that night. Phone + booking widget + address is the honest
  set; a form invites failure.

---

## Decision points that flip if the UNCONFIRMED hypotheses change

The studio owner asked for these to be flagged so they can be
spot-checked before the copywriter runs.

### If THE ONE ACTION is NOT "book online via LocalMed" — e.g. it's "request a sedation consult" or "book any way you can"

- `/book` is no longer the architectural center. A different conversion
  surface (a sedation-specific intake form, or a "Call us — we'll text
  back" form) replaces or supplements the LocalMed widget.
- First Visit page's embedded widget at the bottom changes to that
  surface instead.
- A standalone `/sedation` page becomes likely justified and would be
  added back from the "left out" list above.
- Insurance & Pricing's prominence may decrease — sedation consult
  requesters are less price-shoppy than routine new-patient bookers.

### If THE ONE AUDIENCE is NOT "nervous adult new patient" — e.g. it's "young families with kids"

- First Visit loses its role as the conversion centerpiece. A
  `/family` or `/childrens-dentistry` page becomes the centerpiece
  instead, and gets added back from the "left out" list.
- Anxiety/sedation content gets demoted to a sub-section, not its
  own page-level emphasis.
- Photo selection brief shifts toward kids-in-rooms, families-at-front-
  desk imagery (the brief currently filters the 30-photo library
  through the anxiety-axis lens; that filter changes).
- The Dentists page's bio tone shifts from "you're safe with us" to
  "we're great with your kids."

### If THE MEASURABLE TARGET shifts off LocalMed-tracked bookings

- Architecture itself does not change materially.
- `/book` page may need additional UTM-tagged entry points and a
  tracked phone number if phone bookings are folded in.
- Brianna's "how did you find us?" front-desk question becomes a
  build dependency (an out-of-website process change).

---

## Budget and scope concern (for the studio owner, before the copywriter runs)

The architect's read on the $4,200 cap, surfaced honestly:

**Six pages is the right page count.** Cutting deeper (e.g. folding
First Visit into Home, or merging Visit Us into the footer of every
page) would damage the one action — First Visit is the conversion
centerpiece per the brief, not optional content, and the Visit Us
page is where parking (a named friction) gets solved.

**The budget is workable but tight.** It pencils if the six pages
share a strong component library (header / sticky booking button /
proof strip / insurance strip / dentist card / photo block / footer
all built once and re-used across pages) and if the LocalMed widget
embed is straightforward.

**The risk to flag to the studio owner:**

1. The First Visit page is meaningfully more content-dense than the
   other five — procedural walkthrough, anxiety-acknowledgment copy,
   sedation/gentle-care section, real-room photos, plus an embedded
   widget. Copywriter and builder should price this page as roughly
   1.5–2x the effort of a standard page. If they don't, the budget
   gets eaten on this one page and the others get rushed.

2. The 30-photo library still needs to be filtered through the
   anxiety-axis lens (per brief implication #5) before the build. If
   that filtering work is not included in someone's scope, it will
   either fall to the builder (slowing the build) or default to
   "use whatever looks nice" (defeating the brief). Recommend the
   studio owner assigns this — maybe a 30-minute pass by the
   strategist or copywriter — before the builder starts.

3. The LocalMed end-to-end test (brief implication #3 — does a test
   booking actually land in the calendar) is a launch-acceptance
   criterion, not a nice-to-have. If LocalMed credentials or admin
   access need to be obtained from the client, request them at
   kickoff, not at QA. Discovering at launch that the widget is
   misconfigured is the single most common failure mode in this
   vertical, per the brief.

None of these blow the budget if anticipated at kickoff. All of them
blow the budget if discovered mid-build.
