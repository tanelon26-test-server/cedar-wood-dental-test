# Conversion Critique — Cedarwood Family Dentistry

> Audit perspective: 38-year-old Boulder resident on a mid-range phone at
> 9:47pm. Hasn't seen a dentist in 6 years. Reading on weak signal. Comparing
> Cedarwood against two other Boulder practices already open in tabs. Audited
> against `conversion-brief.md`, not against personal taste.

---

## Five-second test result: **FAIL**

The visitor lands on the homepage and sees the headline, the subhead, and the
"Book online" CTA — all three pass the five-second test in isolation. But the
moment they scroll a single thumb-flick, or tap the "Book online" button to
attempt the one action, they hit either `$[X]` placeholder pricing or the
sentence **"LocalMed booking widget embeds here — pending credentials"** in a
dashed-border developer-notes box. The five-second test does not survive
contact with the rest of the page.

The headline is good. The site under it is unfinished, and visibly so to a
non-technical visitor.

**Top finding (worst-first):** the build ships placeholders verbatim. The
visitor sees `$[X]`, `Dr. [Second Dentist Last Name]`, `(303) XXX-XXXX`,
`[Street number] Pearl St`, `[Pearl St / Walnut St — confirm]`, and "LocalMed
booking widget embeds here — pending credentials" in the actual page body.
This site is not shippable in its current state. It is a wireframe in HTML
clothing. Any visitor who scrolls past the hero will conclude the practice
itself is unfinished/unprofessional and bounce. Bounce rate on a real launch
of this exact build would be catastrophic — I'd predict 70%+ on the homepage
and 95%+ on `/book`.

The rest of this critique assumes the placeholders get filled before launch,
because nothing else matters until they do. Each finding below is severity-
ranked under that assumption.

---

## BLOCKING issues — must fix before ship

### B1. `$[X]` placeholders ship verbatim to the visitor on three pages

**Files:** `index.html` (lines 96–100), `insurance-and-pricing.html` (lines
92–103), `first-visit.html` (lines 100–104 in the sedation list).

The brief's friction #3 says: *"the site forces every price-sensitive visitor
into a phone call the client cannot answer at 9pm"* and brief implication #1
says: *"Price and insurance must be visible without a form, on a phone, in the
first scroll. ... 'call us for pricing' is not [acceptable]."*

The current build does worse than "call for pricing" — it prints the literal
characters `$[X]` on the page. To the visitor this reads as either (a) the
website is broken, or (b) the practice doesn't want to tell me prices and is
hiding behind a coding glitch. The homepage section header "Real prices. On
this page." directly contradicts what the table below it shows. That
contradiction is more credibility-destroying than a missing prices section
would be.

**Concrete fix:** before launch, the studio owner must call Brianna, get
every single one of the 13 price figures (3 on homepage, 10 on insurance-
and-pricing, 2 sedation prices on first-visit), and replace every `$[X]`
in those files. If Brianna won't commit to any single figure, replace that
row with the closest defensible "From $X" range. **Never** ship `$[X]`.

If any price cannot be obtained before launch, delete that row entirely from
the table rather than leaving a placeholder. A 7-row price table is more
trustworthy than a 10-row table with three `$[X]` lines.

### B2. Phone number is `(303) XXX-XXXX` and dials a fake number

**Files:** every HTML file. 14 instances of `(303) XXX-XXXX` displayed; 14
instances of `tel:+13035550000` as actual `href`.

The number is shown 2–4 times per page including in the header, footer, in
the body copy ("Brianna picks up"), and on the booking-widget reassurance
block ("If you're worried the booking widget isn't working — try refreshing
once, then call"). A visitor who taps any of these will dial 303-555-0000,
which is not assigned and will either fail or land in a carrier "not in
service" recording.

`555` numbers are the convention for fake numbers in Hollywood. A small
percentage of the audience knows this. The remainder will just see "XXX"
and conclude the website is a template that was never customized — which
maps to "this practice is sketchy / not real / will lose my information."

**Concrete fix:** get the actual Cedarwood phone number and do a global
find-and-replace across all 6 HTML files for both the display text `(303)
XXX-XXXX` and the `tel:` href `+13035550000`. Verify by tapping the number
on an actual phone and confirming it rings the front desk. This is a
10-minute fix and is not optional.

### B3. The `/book` page — the one-action destination — shows a developer-notes box, not a booking widget

**File:** `book.html` (lines 46–50).

The single most important page in the architecture, the one the entire site
points to, currently shows:

> **LocalMed booking widget embeds here — pending credentials**
> This is where the LocalMed embed goes. The widget must be live-tested
> end-to-end before launch (brief implication #3): a real test booking must
> land in the LocalMed calendar AND trigger the front-desk notification. No
> exceptions.

This is the build agent's note to the studio owner, rendered to the public
visitor verbatim. A visitor arriving from the homepage `Book online` CTA
will see the studio's internal QA instructions and bounce instantly. The
brief explicitly identifies the LocalMed widget as the highest-risk silent
killer in this vertical (brief implication #3, "the widget embed live-
tested end-to-end").

**Concrete fix:** the LocalMed embed code must be plugged in and the
end-to-end booking test (a real booking lands in the calendar and triggers
the front-desk notification) must pass before launch. This is the
non-negotiable acceptance criterion the architect flagged. If LocalMed
credentials are not yet available at launch time, the page must at minimum
replace the developer-notes language with a real interim message in the
visitor's voice — *"We're upgrading our booking system this week. Until
it's back, please call (303) XXX-XXXX or text us — we usually reply
within an hour during office hours."* — and the homepage primary CTA
must temporarily point to a phone-call/text fallback rather than `/book`.

The current placeholder language ("pending credentials", "brief
implication #3", "no exceptions") cannot be on a public page. The
brief said this is the silent killer in this vertical. The build delivers
the silent killer pre-broken.

### B4. The first embedded widget on `/first-visit` (the conversion centerpiece) is also the same placeholder

**File:** `first-visit.html` (lines 169–172).

Same problem as B3, in the page the architect called the conversion
centerpiece. The nervous-adult audience the brief identifies is predicted
by the architect to convert from here, not from the homepage. They will
have read 1,800 words of careful anxiety-defusing copy, gotten to the
embedded widget at the bottom, and seen the same "pending credentials" box.

**Concrete fix:** same as B3. Both widget placements must be live before
launch. Both must be tested end-to-end.

### B5. Photo placeholders ship as visible dark-green dashed-border boxes labeled "PHOTO"

**Files:** `index.html` (4 placeholders), `first-visit.html` (4
placeholders), `dentists.html` (2 placeholders).

The brief's implication #5 is unambiguous: *"Photo selection is strategic,
not aesthetic. ... Treat these photos as load-bearing, not decorative."*
The build correctly refused to use stock or AI imagery. But it ships
visible placeholder boxes in their place — dark green boxes with a dashed
cream border containing the literal text "PHOTO" plus a caption describing
what the photo would show.

These placeholders are visually jarring, look like broken images, and
appear directly in the position where the load-bearing trust signals (real
treatment rooms, real dentist faces) are supposed to convert the nervous
visitor. The brief identifies the 30-photo library as *"the single most
valuable proof asset for the anxiety-axis audience."* The build is shipping
the empty slots where that asset goes.

**Concrete fix:** the studio owner must drop the actual 30 photos into the
placeholder slots before launch. The captions are already written verbatim
in the HTML and should be preserved. If photo selection from the library
is not done, that is a 30-minute task the studio owner or strategist must
complete before this site goes anywhere near public traffic. Until those
photos land, this site cannot ship.

### B6. Visible bracketed placeholders in body copy and headlines

**Files:** every HTML file. Examples:

- `dentists.html` line 45: "You'll see Dr. Chen or **Dr. [Second Dentist
  Last Name]**." — placeholder in a hero element
- `dentists.html` lines 84–91: an entire bio reading `Dr. [Last Name] joined
  Cedarwood in [year] from [previous practice or training program]. They
  trained at the [University] School of Dental Medicine` — visible body copy
- `visit.html` line 45: hero headline "Pearl St, between **[Cross St]** and
  **[Cross St]**. Free lot in back." — the entire headline is unfilled
- `visit.html` line 60: address "**[Street number] Pearl St**" — the address
  itself is a placeholder
- Footer of every page: same `[Street number]` and `[Pearl St / Walnut St
  — confirm]`

These are not subtle. They are square-bracketed text in the visible page,
including in the most prominent headlines. The visitor cannot read past
them. They look exactly like what they are — a template the studio
forgot to fill in.

**Concrete fix:** the studio owner must complete the build-notes TODO
checklist (items 1–11 in `build-notes.md`) before launch. Every single
bracketed placeholder must be filled with real content or the entire
section deleted. Search for `[` in every HTML file and resolve each match.
No exceptions.

### B7. The hero on `/` has no visible image, just text and a button

**File:** `index.html` lines 43–51.

The hero section contains only the headline, subhead, button, subtext, and
text-link. No image. The build-notes file says this was a deliberate choice:
*"the homepage opens with the headline + subhead + CTA, not a photo."*

That choice is defensible for a generic SaaS landing page. It is wrong for
the brief's anxiety-axis dental audience. The brief specifically says the
photos are *"the single most valuable proof asset for the anxiety-axis
audience — seeing a real warm room and real faces is what defuses 'I'm
nervous.'"* The first image of a warm treatment room does not appear until
the visitor scrolls past the insurance strip, the proof strip, and the
price preview — roughly 5 thumb-flicks down on mobile.

The nervous visitor is forming their impression of whether this office is
warm or clinical in the first second. Without a photo above the fold,
they're forming that impression from a cream-and-dark-green color palette
and a serif font. That's a slow, weak signal compared to a single warm
real-room photo.

**Concrete fix:** add one full-bleed warm treatment-room photo immediately
above or below the hero text on the homepage. Use one of the 4 photo
placeholders already on `/first-visit` and elevate it to the homepage.
This is the single most-load-bearing conversion change in this critique
list, after the placeholders are filled.

---

## HIGH severity — ship without and you'll see it in the bounce rate

### H1. Insurance "logos" are text placeholders styled to look like coupons

**Files:** `index.html` line 58–66, `insurance-and-pricing.html` line 56–67.

The CSS class `.insurance-logo-row .logo-placeholder` styles each insurance
"logo" as a small text box with a dashed dark-green border on a cream
background, containing the brand name in serif type. These do not look like
insurance logos. They look like discount coupons or like placeholder boxes
the developer forgot to fill in.

The brief's friction #1 (the single biggest leak per the brief) demands
real insurance recognition: *"Visitors don't know if Cedarwood takes their
plan. ... Two local competitors show insurance logos on the homepage."*
The whole conversion logic depends on visual brand recognition — the
visitor sees the Delta Dental logo (red, specific) and instantly knows
"yes, they take mine." Text in a dashed box does not do that work. A
nervous visitor will not stop to read each name.

**Concrete fix:** drop the actual SVG/PNG logos in. Insurance company brand
assets are publicly available from each carrier's "for providers" page or
via standard partner-mark licenses. Estimated 30 minutes of work to source
and drop in 7–10 logos. Until the logos land, friction #1 is not solved by
this build.

### H2. The hero CTA goes to `/book` instead of the embedded widget on `/first-visit`

**File:** `index.html` line 47.

The architecture document (page 15, "Most common real path predicted") said:
*"The nervous-adult audience does not book from the homepage on first pass;
they read the First Visit page first, then book. This is why First Visit
gets its own embedded widget rather than just a link to `/book`."*

But the homepage primary CTA goes to `/book` (the bare widget page), not to
`/first-visit` (the conversion centerpiece). The text-link below the CTA
goes to `/first-visit` — meaning the primary action is pointed away from
the predicted highest-conversion path. The button is also visually
dominant; the text-link is a smaller secondary action.

The visitor who is "ready to book" (per the brief, a smaller share of the
audience) is being given the primary path. The visitor who needs the First
Visit walkthrough first (per the brief, the majority audience) is being
given the secondary text link. This is backward.

**Concrete fix:** A/B test, or just swap. Either (a) make the hero CTA
point to `/first-visit` (the conversion-centerpiece page) and use the
text-link to offer "Or skip ahead and book now →" for the ready-to-book
minority; or (b) reduce the visual weight of the `Book online` primary
CTA and increase the visual weight of the "Or read what happens on your
first visit →" link. Either way, stop optimizing for the minority path on
the highest-traffic page.

### H3. The `Book online` text-link subtext makes a verifiable promise the widget hasn't been tested against

**File:** `index.html` line 48.

Under the hero CTA: *"Takes about 90 seconds. No account needed."* The copy
spec (line 107 of `copy.md`) explicitly flagged: *"The '90 seconds' claim
must be verified against the LocalMed widget during the live booking
test — flag for the builder."*

The widget has not been tested. The 90-second claim is a guess. The "no
account needed" claim is also a guess — LocalMed in some configurations
requires email verification, which functions as account creation to the
visitor. If a visitor taps the button expecting a 90-second account-free
flow and finds themselves at a 4-minute email-verify-and-fill-medical-
history flow, they bounce, and they lose trust in everything else the site
told them.

**Concrete fix:** before launch, time a real booking through the actual
LocalMed widget on a mid-range phone. If it's 90 seconds, keep the line. If
it's 3 minutes, change the subtext to "Takes about 3 minutes." If LocalMed
requires email verification, remove "No account needed" and replace with
"Just your name and contact info." Match the promise to the reality.

### H4. The "Free Friday closed" claim is in the build but flagged unverified

**File:** `visit.html` lines 82, 86; also footer "Mon–Thu 8–5" on every page.

The site states authoritatively that Cedarwood is closed Friday. The copy
spec flagged this as a copywriter assumption to be verified. If Cedarwood
is actually open Fridays (even half-days), the site is turning away the
~14% of new-patient bookings that come in for Fridays.

This is a real conversion leak that is easy to fix and easy to miss. The
"Mon–Thu 8–5" line is in the header and footer of every page — wrong on
this and you've miseducated every visitor about when they can be seen.

**Concrete fix:** confirm office hours with Brianna. If Friday is open,
update hours table, footer, and header phone-hours line on all 6 pages.

### H5. The legal links in the footer go to `#`

**Files:** all 6 HTML files, footer block.

Privacy, HIPAA notice, and Terms all `href="#"`. A nervous medical
visitor — exactly the brief's audience — is more likely to check the
HIPAA notice than most visitors, because they're about to share personal
health information. A `#` link reloads the page (or jumps to the top),
which to a non-technical user looks like the site is broken. Also: a
healthcare site without a working HIPAA notice link is a soft legal
liability the studio owner is taking on.

**Concrete fix:** the brief calls these out as "client-input." The studio
owner must obtain real Privacy, HIPAA notice, and Terms pages from the
client (every dental practice has these — they're usually a PDF) and link
to them. Alternatively, remove the links entirely from the footer pre-
launch and add them when the documents are supplied.

### H6. The "Boulder Weekly Best Dentist 2024" claim isn't linked or visually marked

**File:** `index.html` line 80, in the proof strip.

The brief identifies this as *"High-value local-trust proof; use prominently."*
The build prints it in the proof strip as text on a green background — same
weight as the "8 years on Pearl St" line. The award has no visual treatment,
no icon, no badge, no link to the source. A skeptical visitor doesn't have a
way to verify it, and a skimmer doesn't have a visual cue that it's an award.

The brief lists this as one of only six concrete proof assets, and as
"the highest-value local-trust currency." It is currently styled the same
as years-in-business — which is fine proof but lower-leverage.

**Concrete fix:** add a small ribbon or badge graphic next to the award
line, OR link the award text to the Boulder Weekly article that announced
the result. Make it look like an award, not like a sentence.

### H7. No SMS option exposed on most pages, but copy promises "text Brianna"

**Files:** `first-visit.html` line 173, `book.html` line 60.

The copy says: *"text Brianna at (303) XXX-XXXX. She answers her own texts
during office hours."* This is a great anxiety-defusing feature for the
nervous-evening-browser audience — they prefer text over call.

But the `tel:+13035550000` href doesn't open SMS. On a phone, a tap on
that link opens the dialer, not the messaging app. The visitor who reads
"text Brianna" and taps the number to do exactly that gets the wrong app,
and either bounces or calls (during the unstaffed evening window the
brief flagged as the conversion problem).

**Concrete fix:** add a separate "Text us" link using `sms:+13035550000`
URI scheme alongside the `tel:` link in those two locations. Label them
clearly: "Call (303) XXX-XXXX" and "Text (303) XXX-XXXX." Don't make the
visitor figure out which app to open.

### H8. The "Free Friday" / hours assumption appears 6+ times across pages but is admitted unverified in build-notes

**Files:** every page footer; `visit.html` hours table.

Same as H4 but flagged separately because of repetition risk. If hours
change at any point, six files need updating. A weak abstraction. Use a
single source of truth for hours (one HTML include or one JS-injected
component, or just commit to a manual sync checklist).

This is HIGH because the hours are wrong (or right) on every page
simultaneously, and a hours-mismatch with reality is a guaranteed
new-patient leak.

**Concrete fix:** beyond fixing the actual hours, the studio owner should
commit to a single-source-of-truth pattern before this scales to v1.1.
For v1, a search-and-replace will do, but it must be done with discipline.

---

## MEDIUM severity — real issues, can be fixed in v1.1

### M1. The hero on `/insurance-and-pricing` has no CTA in the hero itself

**File:** `insurance-and-pricing.html` lines 43–48.

The page hero is just headline + subhead. No `Book online` button. The first
booking CTA is in the sticky header (44px high, top of page) but no inline
hero CTA. A visitor whose only friction was "do they take my insurance" gets
their answer in the section below the hero — but then has to scroll past the
full price table to reach the CTA. The architect's site map (line 173 of
`site-architecture.md`) specifies *"`Book your new-patient visit` CTA after
the new-patient pricing line"* — the build's CTA is after the entire 10-row
price table, not after the new-patient row.

**Concrete fix:** add a small inline CTA immediately after the new-patient
exam row in the price table — *"Book your first visit →"* — so the visitor
who got their pricing answer can act without scrolling through 9 more rows
of services they didn't come for.

### M2. The dentist preview on the homepage shows two placeholder photos that look identical

**File:** `index.html` lines 122–146.

The two dentist preview cards use the same `.photo-placeholder` styling — a
dark green box with cream dashed border, containing the text "PHOTO" and a
description. With no real photos yet, the two cards look interchangeable.
The brief explicitly says *"the dentists are the trust unit"* and the
architect specified *"the page reads as two real people with different
strengths, not two interchangeable headshots."*

When the real photos drop in, this issue dissolves. Until then, the page
sells "two interchangeable boxes." This is MEDIUM, not HIGH, because it
self-resolves when B5 is fixed.

### M3. The pull-quote review on `/first-visit` is admittedly a placeholder review

**File:** `first-visit.html` lines 157–161.

The Jamie R. quote is, per build-notes line 235, an example pending
replacement with a real eleven-years-or-similar review from the 142
available. Currently shipping, it looks credible — but it isn't real,
and the brief's discipline forbids invented proof.

**Concrete fix:** pull the highest-impact "I haven't been in years"
review from the actual 142 Google reviews and replace the quote, name,
and date. This is HIGH urgency if you take the brief's "no invented
proof" rule seriously — flagging as MEDIUM only because the brief did
flag this as a TODO from the start.

### M4. No alt text strategy for when the real photos drop in

**Files:** all HTML files with `.photo-placeholder` blocks.

The placeholder blocks use `role="img"` and `aria-label` to describe the
intended photo. When the real photos drop in, the builder needs to remember
to either preserve those `aria-label` strings as `alt` attributes on the new
`<img>` tags, or rewrite them. There's no template comment in the HTML
saying "when you replace this with an `<img>`, keep the alt text from the
aria-label."

**Concrete fix:** add an HTML comment immediately above each `.photo-
placeholder` block: `<!-- When replacing with <img>, copy the aria-label
text into the alt attribute. -->` Low effort, prevents an accessibility
regression on photo swap-in.

### M5. The sedation list uses `<ul>` semantics but visual styling that doesn't read as a list

**File:** `first-visit.html` lines 97–110. CSS: `.sedation-list` (line 413).

The CSS sets `list-style: none` and styles each `<li>` as a card with
padding and border. Semantically a list, visually three white cards. A
sighted user scanning the page might miss that these are three discrete
options ("nitrous", "oral sedation", "slow first visit"). They could also
read as three paragraphs of the same idea.

**Concrete fix:** either add a small visual list cue (a numbered badge or
an icon per item), or restructure the heading "If you'd like extra help"
to set up the three options explicitly: "We offer three options:" or
"You have three choices:" — so the reader knows what kind of structure
to expect when they hit the cards.

### M6. The "Read full bios →" link on the homepage dentist preview is below both cards, not per card

**File:** `index.html` line 144.

A reader who has just read Dr. Chen's two-line preview and wants to read
her full bio has to scroll past Dr. [Second Dentist]'s preview to find the
"Read full bios" link. The link is also generic ("full bios", not "Dr.
Chen's bio"). On a mobile screen this is a small extra step.

**Concrete fix:** either add a "Read more →" link inside each dentist card
linking to that dentist's anchor on `/dentists`, or accept this as a v1
limitation. Per-card links are better.

### M7. The proof strip uses dark forest green background with cream text — accessibility check

**File:** `styles.css` line 282–298. `.proof-strip` has `background: #2D5F3F` and
`color: #F5EFE0`.

Contrast ratio for `#F5EFE0` text on `#2D5F3F` background is approximately
7.5:1 — passes WCAG AAA for normal text. But the strong elements inside the
proof item use `display: block; font-size: 1.15rem` and are bold, which is
fine. The descriptive text below ("142 Google reviews", "Best Dentist 2024",
etc.) is at `font-size: 1rem` and bold (`font-weight: 700` inherited from
`.proof-item`). Bold serif at 1rem on a cream-on-green background is
readable but the visual hierarchy between the big number and the small
description is weak — the eye doesn't immediately know which is the headline.

**Concrete fix:** drop `.proof-item` `font-weight: 700` and let only the
`<strong>` element be bold, so the visual hierarchy is the bold metric and
the regular-weight descriptor. Improves scannability for the 9pm tired-eye
reader.

### M8. No way for a curious visitor to find an "About the practice" type page

**Files:** site-wide nav.

The architect deliberately cut the About page (architecture.md line 246).
That decision is correct for the brief's audience — but a small share of
visitors (especially older Boulder residents who research before booking)
will look for it and not find one. The dentists page covers the dentists
but doesn't cover the practice's broader story (8 years on Pearl St, 2,400
patients) in narrative form.

This is MEDIUM because the brief's primary audience doesn't need an About
page, and the architect's decision is defensible. But it would not cost
much in v1.1 to add a brief practice-story section to the bottom of the
`/dentists` page for the secondary audience.

**Concrete fix (v1.1):** add a "About Cedarwood" two-paragraph section to
the bottom of `/dentists`, just above the closing CTA. Cover: practice
opened 2017, 2,400 active patients, what makes it different (the actual
answer in the dentists' words). Keep it short — under 150 words. Not a
priority for v1.

### M9. The map placeholder on `/visit` is empty until launch

**File:** `visit.html` lines 96–101.

A static colored box with text "Embedded map will go here." A visitor who
wanted to see exactly where the office is gets nothing useful. Less
conversion-critical than the booking widget, but Boulder visitors will
absolutely look for the map before driving downtown.

**Concrete fix:** drop in a Google Maps iframe embed with the correct
address and a "Get directions" link. Free, ~10 minute task. Could ship as
a Google Maps static image with a tap-to-open-in-app link as a lightweight
v1 if the iframe causes performance concerns on weak signal.

### M10. The phone-hours rule "Mon–Thu 8–5" is shown next to phone numbers, but the brief audience reads at 9pm

**Files:** every footer, every header phone line.

The site is honest — *"We answer Monday–Thursday during office hours"* and
*"Outside hours, the booking widget is faster than voicemail."* But a 9pm
reader sees "Mon–Thu 8–5" right next to the phone number and may interpret
that as "I can't call them. I should come back tomorrow." Then they don't.
The friction the brief identified.

The honest answer is to make the SMS option visually as prominent as the
phone option, since SMS is the asynchronous answer to the 9pm problem.
Currently SMS is buried in body copy on two pages, not in the persistent
header/footer.

**Concrete fix:** add a `Text us: (303) XXX-XXXX` line in the footer
alongside the call line, with a `sms:` href. Optional: add it to the
header on mobile. The brief flags this as a top-priority audience need.

---

## LOW severity — nits

### L1. The header logo on mobile reads "Cedarwood / Family Dentistry · Boulder" stacked

**File:** `styles.css` lines 74–89.

It's fine. Two-line treatment on a small screen reads cleanly. Just noting:
some visitors will read "Family Dentistry" and assume this is a peds/family
shop, not the "for people who've been putting it off" practice the headline
promises. Small mismatch between header subtitle and brand positioning.

**Concrete fix:** consider dropping the "Family Dentistry" subtitle on
mobile and keeping just "Boulder" or "Cedarwood Dental." Low priority.

### L2. The "Book online" text-link subtext on the homepage uses italic, not bold

**File:** `styles.css` line 233–239. `.btn-subtext` is italic.

Italic serif under a green button reads as a quiet aside, which is
appropriate. But the subtext content ("Takes about 90 seconds. No account
needed.") is doing real conversion work — pre-handling the activation-
energy objection. It deserves more visual weight than italic 0.85rem can
carry on a weak-signal phone screen.

**Concrete fix:** test a regular-weight, slightly larger (0.95rem) version,
or A/B test.

### L3. The skip-link works, but its visible state is positioned absolute left:0 which can overlay the header

**File:** `styles.css` lines 44–55.

When focused, `.skip-link` lands at `left: 0; top: 0` and visually overlays
the header. Functions correctly but visually crowded. Low priority.

### L4. The brand name "Cedarwood" appears in the logo but the `<title>` says "Cedarwood Dental" — minor brand-name drift

**File:** all 6 HTML files, `<title>` tags vs `.site-logo` content.

Header logo: "Cedarwood / Family Dentistry · Boulder."
Title bar: "Cedarwood Dental — A Boulder dentist for people putting it off."

The title bar version "Cedarwood Dental" doesn't match the practice's
official name "Cedarwood Family Dentistry." Search engine snippets will
show "Cedarwood Dental" and visitors who arrived via Google will see a
slight mismatch on landing. Minor.

**Concrete fix:** standardize on either "Cedarwood Family Dentistry" or
"Cedarwood Dental." Use consistently in titles, meta descriptions, and
logo treatment. Low priority but free to fix.

### L5. The `/dentists` page has two `<h2>` tags but no `<h1>` after the hero

**File:** `dentists.html`.

The hero h1 is "Two dentists. That's the whole roster." Each dentist bio
uses `<h2>` for the dentist's name. The page heading outline is fine, but
there's no semantic hook saying "this is a list of two people" between the
h1 and the two h2s. Minor accessibility/semantics nit.

**Concrete fix:** add an `<h2>` "Our two dentists" or restructure the page
to use `<section>` landmarks more clearly. Low priority.

### L6. The CSS uses `text-underline-offset: 3px` consistently, but underlines on serif type at small sizes can hit the descender

**File:** `styles.css` line 21.

Minor typographic detail. Serif underlines are notoriously fiddly.

---

## What's working — keep these

These are things the build got right that the studio should not change in
v1.1 unless data forces it:

1. **Headline on `/`: "A Boulder dentist for people who've been putting it
   off."** This is the strongest single line on the site. Names the audience
   in their own words without using "anxiety" or "family-friendly." Passes
   the five-second test. Don't touch.

2. **The five-step walkthrough on `/first-visit`.** Steps 1–5 with the
   "Step N" pill badges read cleanly on mobile, the procedural detail is
   specific and concrete (regular chair not the dental chair, hygienist
   tells you what they're doing before they do it), and the friction
   annotations in the source code show genuine intent-preservation. This
   is the page the build was made for. The copy is doing the job.

3. **"Pick a time. You don't have to talk to anyone."** Single most
   load-bearing line on the site for the brief's audience. Sits exactly
   where it needs to (immediately above the embedded widget). If the
   widget actually works at launch, this line is what converts.

4. **"Free parking in our lot behind the building."** Appears in the
   `/visit` hero headline, the first-visit walkthrough step 2, and every
   footer. Triple placement matches the brief's friction #4 weight. The
   only thing missing is the actual cross street.

5. **No exit-intent popup. No sticky chat widget. No "Get a quote" lead
   form. No cookie consent banner.** The build correctly refused to add
   the standard set of conversion-killing dental-website noise that
   competitors all carry. Keep this discipline.

6. **The `Book online` label is consistent everywhere.** Same two words
   in the header CTA, hero CTA, mid-page CTA, footer CTA. The visitor
   learns the label once and trusts it. Don't let v1.1 introduce
   variants ("Book now", "Schedule", "Get started") in different places.

7. **Sticky header with persistent `Book online` button.** From first
   paint on every page. The one-tap-to-the-action promise from the
   architect is honored.

8. **Mobile-first CSS is genuinely mobile-first.** Base rules are 375px,
   progressively enhanced at 560px and 900px. Container max-width 720px
   keeps line length readable on desktop without going wide. Touch
   targets are ≥44px throughout. This is the right way to build it.

9. **`aria-current="page"` on the nav item for the current page.**
   Correctly implemented across all 5 sub-pages. Small accessibility
   win that the build didn't have to do but did.

10. **No fake testimonials carousel.** One real (placeholder-flagged)
    pull-quote on `/first-visit`. Brief was right — carousels kill
    conversion. Build refused. Keep this.

---

## Summary

The build's strategy, structure, copy, and CSS are largely correct against
the brief. The discipline around what NOT to do is good — no stock photos,
no carousels, no exit popups, no contact forms, no "passionate about gentle
care" sentence. The architecture matches the brief, the copy matches the
architecture, and the build matches the copy.

But the build is shipped (or near-shipped) with placeholders visible to the
visitor. A real 38-year-old Boulder browser at 9:47pm will see `$[X]` and
`(303) XXX-XXXX` and "LocalMed booking widget embeds here — pending
credentials" and bounce within 15 seconds. No amount of correct strategy
survives that.

**The order to fix:**

1. Fill every placeholder (B1, B2, B5, B6).
2. Get LocalMed live (B3, B4).
3. Add the missing hero photo (B7).
4. Drop in real insurance logos (H1).
5. Verify the 90-second claim (H3) and Friday hours (H4).
6. Everything else.

Steps 1–3 are not optional. Steps 4–6 are the difference between a good
launch and a great one. Below that is v1.1 work.
