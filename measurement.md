# Measurement Plan — Cedarwood Family Dentistry

> Source documents this plan was built against:
> - `conversion-brief.md` (the contract — measurable target section)
> - `site-architecture.md` (where the conversion action lives on the site)
> - `build-notes.md` (the placeholder state of the LocalMed widget at build hand-off)
>
> The measurable target in the brief is flagged **UNCONFIRMED**. This plan is
> built against the brief's working hypothesis — LocalMed-tracked new-patient
> online bookings — and is the number the studio will report monthly unless
> Dr. Chen returns a different answer before launch. If the target shifts,
> this document is re-run, not patched.

---

## The number we report (from the brief)

**New-patient appointments booked online via the LocalMed widget — per calendar month.**

Exactly as it appears in the monthly report headline:

> **Online bookings in [Month]: [N]**

Baseline (per Brianna, pre-launch): **12–15 per month.**
Six-month target (per the brief): **20–25 per month.**

This is the only number on the front page of the report. Everything else
in this document either feeds this number or diagnoses why it stalled.
It is not "sessions," not "visitors," not "page views," not "engagement."
It is real new-patient bookings the practice can see land in its LocalMed
calendar — i.e. business value, not website noise.

### Why not the things this number is NOT

- **"Website visitors"** is what the client offered. The brief explicitly
  refuses it. Traffic is not business value; bookings are. If a redesign
  doubled visits and bookings stayed flat, the website would have failed —
  any metric that hides that failure is the wrong metric.
- **"Total new-patient appointments (all channels)"** sounds more complete
  but mixes the website's contribution with phone bookings the website
  didn't influence. We cannot claim credit for those reliably, so we
  don't headline them. They appear as a secondary line in the report
  (see "Secondary metrics" below) because the practice still wants the
  full picture — but they don't go on top.
- **"Booking widget conversion rate"** is the right thing to optimize
  against, but it's diagnostic, not headline. A dentist who reads
  "online bookings: 23 this month, up from 17 last month" understands
  immediately. "Conversion rate 4.2%" requires explanation. The brief
  is explicit: the report must be readable in 60 seconds by a
  non-technical reader.

---

## What/how we track to get it (minimal, privacy-respecting)

The single number above comes from **the LocalMed dashboard, not from
Google Analytics.** LocalMed already records every booking that goes
through the widget — that is its job, and the number is more reliable
than anything we could rebuild on the website.

### The attribution path (one sentence)

LocalMed records every booking submitted through the embedded widget on
`/book` and `/first-visit` as a distinct channel separate from phone
bookings — Brianna pulls that count from the LocalMed admin dashboard at
the end of each month and sends it to the studio owner.

### What we instrument on the site (the minimum)

The website needs to track exactly two things, both privacy-respecting:

1. **Confirmation that someone reached the booking widget.** A single
   GA4 event named `book_widget_loaded` fires when the LocalMed embed
   renders on `/book` or `/first-visit`. Property: `page` (`/book` or
   `/first-visit`). This is our denominator — it lets us spot if the
   site is sending people to the widget but they're not completing
   bookings (a widget-side problem, not a website-side problem).

2. **Source of the visit.** GA4's built-in `session_source` /
   `session_medium`. No custom code. This tells us whether the bookings
   are coming from Google search, Google Business Profile, direct, or
   referral. UTM parameters get added to any non-organic links the
   practice runs (Google Business Profile booking link, future ads,
   newsletter, etc.) so we can tell those apart.

That is the entire site-side tracking spec. Two signals. No funnel
mapping, no scroll-depth, no heatmaps, no rage-click tracking, no
Microsoft Clarity, no Hotjar. The brief's discipline is "one reliable
number beats a dashboard nobody reads" — we obey it.

### What we instrument off the site (the harder part)

Three process commitments, not code:

1. **Brianna pulls the LocalMed online-bookings count once a month.**
   The studio owner needs Brianna to confirm at kickoff that she can
   actually filter LocalMed by online vs. phone channel and export
   that monthly. This is the single biggest measurement risk — if
   LocalMed's reporting is limited or Brianna doesn't have admin
   access, the headline number cannot be reported and the whole plan
   collapses. Verify this before launch, not after.

2. **Front-desk "how did you find us?" question, added to the
   intake script.** One question, asked of every new patient when
   they arrive for their first appointment, recorded in a Brianna-
   owned spreadsheet (or LocalMed's notes field if available). Three
   answer buckets are enough: "website / online," "Google search,"
   "referral / other." This captures attribution for **phone bookings**
   so the report can also show "new patients who first found us via
   the website but called instead of using the widget." This number
   is reported as a secondary line, not the headline — but it stops
   the practice from undercounting the website's contribution. The
   brief flags this exact mechanism as the cheap fix.

3. **Privacy posture: cookie consent banner with a clear "decline"
   path.** GA4 runs in consent mode — if the visitor declines, no
   GA4 events fire, only the LocalMed widget itself (which is the
   booking transaction the user is initiating, not surveillance).
   The LocalMed booking number is unaffected by consent rates because
   it lives in LocalMed's own system, not in our analytics. This is
   load-bearing: the privacy stance does not weaken the headline
   number, only the diagnostic ones — which is the correct trade.

### Privacy-respecting defaults (non-negotiable)

- GA4 with IP anonymization on, consent mode on, ad personalization off.
- No PII in any event property. No name, no email, no phone, no IP.
- No tracking pixels from Meta, TikTok, LinkedIn, or any ad network
  unless the practice starts running paid ads — and then only on the
  page they're directing ads to, with consent.
- No session replay tools (Clarity, Hotjar, FullStory). A dental
  patient at 9pm reading about their anxiety should not be recorded.
- Data retention set to 14 months in GA4 (the default 2-month setting
  is too short; the maximum 38 months is more than the report needs).
- No PII in URLs — confirmed already in `build-notes.md` (no contact
  forms with query-string echoes, no email-in-URL patterns).
- Privacy and HIPAA notice pages in the footer must be real before
  launch — `build-notes.md` flags they are currently `#` placeholders.

---

## The monthly report template (1 number + trend + 1 sentence)

This is the artifact the client receives at the end of each month. It
fits in a short email. It can be screenshot for a PDF if Dr. Chen wants
it for her records. It is designed to be read in 60 seconds while she
is between patients.

```
─────────────────────────────────────────────────────────
Cedarwood Family Dentistry — Website Report — [Month YYYY]
─────────────────────────────────────────────────────────

Online bookings in [Month]: [N]

  Last month:    [N-1]
  Six months ago (pre-launch baseline):  ~13

  Trend:  [▲ up X from last month  /  ▼ down X  /  — flat]

─────────────────────────────────────────────────────────

What this means in one sentence:

  [The studio owner writes ONE plain-English sentence here
  each month. Examples below.]

─────────────────────────────────────────────────────────

Also worth knowing (no action needed from you):
  • New patients who said "I found you on the website" at
    the front desk: [N]    (Brianna's intake question)
  • Total new patients this month (all sources): [N]

Anything you'd like us to look into?  Just reply.
─────────────────────────────────────────────────────────
```

### The "one sentence" — examples for the studio owner to model

The sentence is not the studio owner showing off; it is the dentist's
60-second takeaway. It must be plain English, true, and useful.

**Good ones (what to copy the cadence of):**

- "The site brought in 23 new-patient bookings in May — eight more than
  the month before launch, and on track for the six-month goal of 25."
- "Bookings held steady at 17 this month. The First Visit page is doing
  the work as expected — most bookings now come from there, not the
  homepage."
- "A small dip this month (14 vs 18 in March) — most likely the spring
  break week. We'll see if April recovers; if it doesn't, we'll look
  at the booking widget itself."
- "Bookings jumped to 28 — your Boulder Weekly award placement seems
  to be the cause, based on visitors arriving from `boulderweekly.com`."

**Bad ones (forbidden):**

- "Engagement metrics indicate strong user intent across the funnel."
  (Glossary required. Reject.)
- "Sessions were up 34% MoM with bounce rate trending downward."
  (Vanity metrics. Reject.)
- "The site is performing well." (Says nothing. Reject.)

### How the trend arrow is computed

- **▲ up**: this month is at least 2 bookings higher than last month
  *and* higher than the rolling 3-month average. Small monthly noise
  is not "up."
- **▼ down**: this month is at least 2 bookings lower than last month
  *and* lower than the rolling 3-month average.
- **— flat**: anything within ±1 of last month.

This is deliberately fuzzy. A practice doing 12–25 bookings/month has
real month-to-month variance; calling a 16→17 month "up 6%" misrepresents
the signal. Better to say "flat" honestly than overclaim.

### Cadence

- **First report**: end of month 1 after launch. Compare to the
  pre-launch baseline (~13/mo per Brianna), not to month 0 (which
  will be a partial month).
- **Every report after**: end of month, by the 5th of the following
  month, so Brianna's LocalMed export and intake-question tally are
  both complete.
- **Six-month review**: month 6 gets a slightly longer report — same
  headline number, but with a six-month chart and a yes/no on whether
  the 20–25 target was hit. This is the contract the brief specified.

---

## What we deliberately do NOT track (and why)

The discipline that makes this plan work is the things we refused to
add. Each of these would feel useful, none of them would change a
decision the studio owner or Dr. Chen actually makes.

- **Page views, sessions, "visitors."** The client offered these as
  the target and the brief refused them. Tracking them and not
  reporting them is fine; reporting them would invite the wrong
  conversation. They are visible in GA4 if the studio owner ever
  needs to debug a real problem.

- **Bounce rate, time on page, scroll depth, engagement rate.** These
  are the kind of numbers that look smart in a report and never
  cause an action. A nervous adult reading the First Visit page for
  90 seconds and not booking that night is not a failure — they may
  book next week. Time-on-page would punish the page that does the
  hardest work.

- **Heatmaps and session replay.** Privacy-disrespecting on a dental
  site (people read this page about their anxiety) and the brief
  doesn't justify them. Diagnostic value is real but the cost is
  wrong.

- **"Goal value" / monetary attribution per booking.** Tempting because
  it lets us claim "the site generated $X this month," but the
  practice's per-patient lifetime value is not stable enough to
  publish a number and the dentist would correctly distrust it.
  We headline the count, not a fabricated dollar figure.

- **A/B testing infrastructure.** Not yet. The site just launched; we
  need a baseline before we test variants. Revisit in month 4–6 once
  there is signal to test against.

- **Cross-device tracking, user IDs.** Not needed for this site. Most
  visitors are one-and-done — they book or they don't — and stitching
  identities across devices invites a privacy posture we shouldn't take.

- **Form abandonment tracking on the LocalMed widget.** We can't —
  the widget is a third-party iframe. We could ask LocalMed support
  if they expose drop-off analytics; if they do and it's free, take
  it. If not, don't replace it with a client-side approximation.

- **Phone-call tracking via dynamic number insertion (CallRail etc.).**
  Considered and rejected for this build. Adds cost, requires showing
  a tracking number instead of the real one (the brief specifies the
  real number is shown), and the front-desk intake question solves
  the same attribution question for $0. Revisit if the practice ever
  wants to attribute paid ads to phone calls specifically.

- **Conversion paths / "user journey" reports.** GA4 will generate
  these automatically; we will not put them in the monthly report.
  They are useful occasionally for the studio owner's own diagnosis,
  never useful to the dentist.

---

## Secondary metrics (diagnostics — separate from the headline report)

These do **not** appear in the monthly client report unless something
is wrong. They live in the studio owner's GA4 dashboard. Their job is
to answer "why has the headline number stalled or dropped?" if it does.

| Diagnostic | What it tells us | When to look at it |
|---|---|---|
| `book_widget_loaded` event count (split by `/book` vs `/first-visit`) | Whether the site is sending people to the widget | If bookings drop but sessions are steady — widget may not be loading |
| Sessions on `/first-visit` | Whether the conversion centerpiece is getting traffic | If `/first-visit` traffic drops, the homepage CTA path may be broken |
| Sessions by source/medium (Google organic, Google Business Profile, direct, referral) | Which channel is feeding bookings | If bookings drop, which traffic source dried up |
| Mobile share of sessions (should be ~70%+ per the brief) | Whether the audience is still arriving the way the build assumed | If desktop share rises sharply, audience may have shifted and we need to retest the brief |
| Bookings per source (LocalMed dashboard, if filterable) | Which channels actually convert, not just which drive traffic | At six-month review, for the next round of decisions |
| Brianna's intake-question tally (website / Google / referral) | Phone-booking attribution | Every month, as a secondary line; weekly if the practice ever runs paid ads |
| Page load time on `/book` and `/first-visit` (PageSpeed Insights, monthly spot-check) | Whether widget embed or images regressed performance | If bookings drop and nothing else explains it |
| LocalMed widget end-to-end test (a real test booking lands in the calendar) | Whether the widget still works | Monthly. Most common silent failure mode in this vertical per the brief. |

The order matters. If the headline number stalls, the studio owner
walks down this list in order: did anyone reach the widget, did the
right page get traffic, did the right channel deliver, did the device
mix change, did a channel collapse, what did the front desk hear, did
the site get slow, is the widget even working. The widget test sits at
the bottom because it is the rarest cause — and the most expensive to
miss.

---

## Setup checklist (before launch — measurement-side only)

These are the measurement-side items that must be ready at launch.
Site-build items live in `build-notes.md`'s TODO list.

1. **Confirm with Brianna** that the LocalMed admin dashboard can
   filter bookings by "online channel" vs. "phone channel" and that
   she has access to export that number monthly. **If she cannot, the
   entire plan fails — escalate before launch.** This is the single
   highest-risk measurement dependency.
2. **Add the front-desk intake question** to Brianna's new-patient
   script: "How did you find us?" with three buckets recorded.
   Spreadsheet or LocalMed notes field; her choice.
3. **Set up GA4 property** (free) with consent mode on, IP
   anonymization on, ad personalization off, data retention 14 months.
4. **Add one custom event** `book_widget_loaded` to fire on both
   `/book` and `/first-visit` once the LocalMed embed renders. Property:
   `page`.
5. **Tag any non-organic inbound links** (Google Business Profile
   booking link, future Google Business posts, newsletter, any
   future ads) with UTM parameters using the convention
   `utm_source=gbp&utm_medium=booking_link&utm_campaign=evergreen`.
6. **Cookie consent banner** with a real decline path that respects
   consent mode (GA4 events do not fire on decline; the LocalMed
   widget still works because it is the transaction itself).
7. **Privacy policy and HIPAA notice pages** must be real, not `#`
   placeholders — `build-notes.md` flags this as a launch TODO.
8. **Pre-launch baseline snapshot**: capture the last 3 months of
   LocalMed online bookings before the new site goes live, so month-1
   post-launch has a real comparison point and the trend arrow is
   meaningful from day one.

---

## What changes if the brief's UNCONFIRMED target flips

The brief flags three answers as still needed from the client. Two of
them affect this plan:

- **If the one action is NOT online booking** (e.g. it becomes
  "request a sedation consult" or a hybrid that counts phone bookings
  as equal): the headline number shifts to the new action's primary
  channel, and the front-desk intake question gets weighted differently
  (or replaced with a tracked phone number, which we currently refuse).
  The privacy and report-readability discipline does not change.
- **If the target shifts to a combined "new patients, any channel"
  number**: the report can absolutely show that number — it already
  appears as a secondary line. But "any channel" weakens the website's
  causal claim, which is exactly what the brief wants to avoid. Push
  back before agreeing.
- **If the target stays as proposed (LocalMed online bookings)**: this
  plan ships as written. No changes needed.

---

This plan is the measurement contract. The studio owner runs it
monthly. The dentist reads one number, one trend, one sentence, and
knows whether the site is producing business results. If the headline
number cannot be produced reliably from month one, the entire plan
fails — which is why the LocalMed-export confirmation with Brianna is
item #1 on the checklist, not item #8.
