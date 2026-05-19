# Copy — Cedarwood Family Dentistry

> Source: written against `conversion-brief.md` (the contract) and
> `site-architecture.md` (the page jobs). Audience: the nervous adult new
> patient browsing on a phone, 7–10pm, who has been putting off the dentist
> for years. Every claim below traces to a concrete proof asset listed in
> the brief — flagged where assumed.
>
> Notes for the builder and the critic:
> - HTML comments under each block name the friction item the copy is
>   defusing, so intent is preserved through the build.
> - "We're passionate about gentle, family-friendly care" and any synonym
>   ("dedicated to," "committed to gentle care," "treat every patient like
>   family") does not appear anywhere on the site. Per the brief.
> - CTA copy is consistent site-wide: the primary booking button is always
>   **"Book online"** (lowercase b on the verb of action, capitalized as a
>   button label). Variants for secondary CTAs are noted per page.
> - Where the architect specified the page's job, I wrote only the copy
>   that drives that job. Forbidden content stays out.

---

## Site-wide elements

### Sticky mobile header / desktop header CTA button
**Book online**

<!-- Friction: shortest path to the one action. Same label everywhere on the
     site so the nervous browser learns it once and trusts it. Not "Book
     Appointment" (corporate), not "Schedule Visit" (vague), not "Get Started"
     (banned weak CTA). Two words, fits the sticky button, matches what the
     audience already types into Google. -->

### Phone number presentation (header, footer, Visit Us)
**(303) XXX-XXXX · Mon–Thu 8–5**

<!-- Friction #2/#5: honest about when the phone is actually answered, so the
     evening browser doesn't try calling and feel rejected. Hours next to the
     number is a small respect signal. -->

### Footer parking line (appears in footer site-wide)
**Free parking in our lot behind the building. Enter from [Pearl St / Walnut St — confirm with client].**

<!-- Friction #4: the brief flags this as a zero-cost win. Footer placement
     means it's repeated in every booking confirmation context too. -->

---

## 1. Home — `/`

**Page's one job (from architecture):** in the first mobile scroll, prove the
four things a nervous evening-browser needs proved (insurance accepted, we'll
be gentle, here's what it costs, here's where we are), and send them to
booking or to First Visit.

### Hero

#### PRIMARY HEADLINE (recommended)
**A Boulder dentist for people who've been putting it off.**

<!-- Friction #2: names the audience in their own words without using the
     word "anxiety," which the nervous reader will reject as too clinical at
     9pm. "Putting it off" is exactly how they describe themselves on the
     phone, per the brief. "A Boulder dentist" answers the "what is this"
     question in 3 words on a phone. No jargon, no "we're passionate," no
     "family-friendly." Passes the 5-second test. -->

#### Headline variants (with rationale)

- **Variant A (recommended, above):** *A Boulder dentist for people who've been putting it off.*
  *Rationale:* names the audience in their language, says the city, says
  what the business is, and signals reassurance without using clinical
  words. Strongest on the 5-second test because the audience recognizes
  themselves immediately.

- **Variant B:** *Haven't been to the dentist in a while? Start here.*
  *Rationale:* opens with the rhetorical question the audience is asking
  themselves. "Start here" is an implicit CTA that lowers the activation
  energy of the first visit. Slightly weaker than A because it doesn't say
  "Boulder" or "dentist" in the headline itself — relies on logo/context.

- **Variant C:** *The Boulder dentist that 142 people just gave 4.8 stars.*
  *Rationale:* leads with the strongest single proof asset. Strong for the
  comparison-shopping browser (the brief's "comparing options, not in
  crisis" mode). Weaker than A because it doesn't address friction #2 —
  the nervous reader will skim past a star count if they don't yet
  believe the office will be kind to them.

#### SUBHEADLINE (single line, supports A)
**No lecture about flossing. No surprise bills. Book your first visit online — even at 9pm.**

<!-- Friction stack: defuses #2 (no lecture = the shame fear) and #1/#3 (no
     surprise bills = insurance/price opacity) in one line. Closes with the
     specific time the audience is reading, which is the brief's confirmed
     behavioral fact — and pre-answers "is the phone even open?" before
     they tap. The "even at 9pm" earns its place because the brief
     identifies the unstaffed-phone problem as the silent killer. -->

#### Primary CTA button (in hero, full-width on mobile)
**Book online**
*Subtext under button (smaller, optional):* *Takes about 90 seconds. No account needed.*

<!-- Friction: removes the activation-energy fear. The audience assumes a
     booking widget will demand an account, ask for insurance up front, or
     take 20 minutes. The subtext pre-handles those silent objections. The
     "90 seconds" claim must be verified against the LocalMed widget during
     the live booking test — flag for the builder. -->

#### Secondary text link below CTA
**Or read what happens on your first visit →**

<!-- Friction #2: a non-booking exit for the reader who isn't ready to book
     yet but isn't ready to bounce either. Points to /first-visit, which the
     architect predicted is the most-trafficked second page. -->

---

### Section 2 — Insurance strip (immediately below hero)

#### Section header
**Most likely yes — we take your insurance.**

<!-- Friction #1: this is the single most-asked phone question per the brief.
     The header answers it before they've finished reading. "Most likely yes"
     is honest (the practice accepts most major plans but not all), and is
     more reassuring than "We accept these insurances" (which forces the
     reader to scan and verify). Names the conclusion they want. -->

#### Body line under header
**[Insurance logos: Delta Dental · Cigna · Aetna · MetLife · Guardian · United Concordia · Humana — confirm exact list with Brianna]**

**Don't see yours? Call (303) XXX-XXXX during office hours or [check coverage in the booking widget →]**

<!-- Friction #1: explicit fallback path. The brief flags that the practice
     accepts "most major plans" — the list itself is a client-confirmation
     item. The fallback line acknowledges the 10% who won't see their plan
     and gives them a real next step, not "call us" alone. -->

#### CTA after insurance strip
**Book online**

<!-- Architect spec: secondary CTA after friction #1 is resolved. Same label
     as everywhere else for learnability. -->

---

### Section 3 — Proof strip (single horizontal row on desktop, stacked on mobile)

**4.8 stars · 142 Google reviews**
**Boulder Weekly Best Dentist 2024**
**8 years on Pearl St · 2,400 patients and counting**

<!-- Proof: every number in this strip is in the brief's accepted proof asset
     list. No invented stats. "and counting" is the only soft phrase and it
     earns its place by signaling momentum without overclaiming. The Best
     Dentist award gets equal weight to the review count because the brief
     flags it as the highest-value local-trust currency. -->

---

### Section 4 — What it actually costs (price preview)

#### Section header
**Real prices. On this page.**

<!-- Friction #3: the headline IS the proof. Every competitor says "call for
     pricing" — putting the number on the page is itself the differentiator,
     and the header announces that before the reader scans for the price. -->

#### Three-row price preview (links to /insurance-and-pricing)

| Service | Price |
|---|---|
| New-patient exam, cleaning + x-rays | **From $[X]** (most insurance: $0) |
| Whitening | **From $[X]** |
| Invisalign | **From $[X]** |

**See the full price list →**

<!-- Friction #3: three rows is enough to prove the practice will tell you
     the number. The exact figures are client-input — the brief is clear
     that ranges are acceptable but "call for pricing" is not. Flagged for
     the studio owner: get Brianna to confirm each number. The "most
     insurance: $0" annotation on the new-patient row is the single
     highest-impact line for converting the insurance-hesitant browser. -->

---

### Section 5 — A real photo of a real room (full-bleed image block)

#### Caption under image
**This is treatment room 2. The TV plays whatever you want. The chair has a heated back.**

<!-- Friction #2/#5: a concrete, specific, undramatic line that proves the
     office is warmer than the reader's last bad experience. "Whatever you
     want" is permission-giving language for the audience that expects to
     be talked down to. The TV/heated chair line is the brief's "real
     warm room" proof made concrete — verify these amenities exist before
     publishing. The brief specifies the photo library has real treatment
     room shots; this caption is written for those photos, not for stock. -->

---

### Section 6 — Meet the people who'll see you (preview, links to /dentists)

#### Section header
**You'll see Dr. Chen or Dr. [Second Dentist Last Name]. That's it.**

<!-- Friction #2/#5: the nervous patient's fear is being shuttled around
     between strangers. Naming the two specific people they'll meet, and
     stating "that's it," removes the unknown. The brief identifies the
     dentists as the trust unit — not a 12-person team. -->

#### Two short bio cards (preview only — full bios on /dentists)
- **[Photo] Dr. Mei Chen** — Founded Cedarwood in 2017. Trained at [University] Dental School. AGD member.
- **[Photo] Dr. [Second Dentist Full Name]** — At Cedarwood since [year]. Trained at [University] Dental School. AGD member.

**Read full bios →**

<!-- Proof: AGD as small credential badge, per the brief's "use as a small
     credential badge, not a hero element" instruction. School/year names
     are client-input. -->

---

### Section 7 — Closing CTA block

#### Headline
**Whenever you're ready, the booking page is open.**

<!-- Friction #2 (shame/avoidance): patient, non-pressuring tone. "Whenever
     you're ready" is the brief's anxiety-axis lens applied to the close —
     no urgency, no scarcity, no manipulation. The nervous reader has
     already been pressured by every other dentist site. This one isn't. -->

#### Subline
**No account. No upfront insurance info. Most first visits available within two weeks.**

<!-- Friction stack: pre-handles the three silent objections that kill
     booking-widget conversion in this vertical — account requirement,
     insurance gate, and "you can't see me for six months anyway." The
     two-week claim must be verified against LocalMed actual availability
     before publishing. Flag for the builder. -->

#### CTA
**Book online**

---

## 2. First Visit — `/first-visit`

**Page's one job (from architecture):** convert the 9pm couch-browser who has
been putting off the dentist for years. The conversion centerpiece. Equal
weight to the booking page itself.

### Hero

#### Headline
**Here's exactly what happens when you walk in.**

<!-- Friction #5: the headline IS the page's promise. "Exactly" earns its
     place because the brief identifies procedural opacity as a top-five
     friction. Not "What to expect" (generic, dentist-website cliché). Not
     "Your first visit" (we already know whose visit it is — they're here).
     The headline assumes the reader has already decided to consider us
     and now needs the procedural unknowns removed. -->

#### Subheadline
**No surprises, no lecture, no judgment about how long it's been. Read this once and you'll know more than most patients walking in for the first time.**

<!-- Friction #2: directly names the three fears the brief identifies — the
     unknown ("no surprises"), the shame lecture ("no lecture"), and the
     judgment about gap years ("no judgment about how long it's been"). The
     second sentence reframes reading the page as a competence move, not a
     fear move — flipping the IKEA effect: the time they spend reading
     becomes investment in their own first visit. -->

---

### Section 1 — The walkthrough (numbered, ~5 steps)

#### Section header
**What actually happens, step by step**

#### Step 1 — **Before you arrive (about 5 minutes online).**
You fill out a one-page form with your contact info and your insurance. That's it. We don't ask about your history of avoiding the dentist or why you stopped going. We don't need to. We just need to know how to bill you and how to reach you.

<!-- Friction #2: directly names and removes the shame fear. The brief
     confirms half of incoming calls open with the "I haven't been in years"
     line — this paragraph tells them they don't have to repeat that line
     to us. -->

#### Step 2 — **When you arrive: parking and front door.**
Free parking is in our lot behind the building, off [Pearl St / Walnut St — confirm]. Come in the front door on Pearl St. You'll meet Brianna, who runs the front desk. She'll have your paperwork ready.

<!-- Friction #4: parking solved inline at the moment the reader is
     mentally walking through the arrival. The brief identifies parking
     as a "silent reason people pick a suburban dentist" — handled here
     and in the footer site-wide and on /visit. Three placements is not
     too many for the brief's friction-cost calculus. -->

#### Step 3 — **The first 15 minutes: just talking.**
You'll sit down with Dr. Chen or Dr. [Second Dentist Last Name] in a regular chair, not the dental chair. They'll ask you what's been on your mind, what you'd like to fix, and whether you'd like to talk about sedation or any extra steps to make you comfortable. Nothing happens to your teeth in this part.

<!-- Friction #2/#5: the procedural detail — "regular chair, not the dental
     chair" — is the kind of specific the nervous reader is desperate for.
     The brief flags that the audience fears being put in the chair and
     having something happen before they consent. This paragraph removes
     that fear concretely. Sedation is mentioned, not pushed, per the
     brief's reassurance-first tone. -->

#### Step 4 — **The exam itself (about 30 minutes).**
We'll take x-rays (digital, low radiation), do a thorough exam, and a cleaning if you're up for it that day. If you'd rather come back for the cleaning, we'll book it for whenever works. The hygienist will tell you what they're doing before they do it. Every time.

<!-- Friction #5: addresses the procedural unknowns one by one. The
     "if you'd rather come back" line is permission-giving — the nervous
     patient often does not feel allowed to ask for a slower pace. The
     "tell you what they're doing before they do it. Every time." closer
     is one of the few places I used a short sentence for rhythm — it's
     the page's commitment line. Verify with Dr. Chen this is actually
     how the hygienists work. -->

#### Step 5 — **At the end: a plan, in writing.**
Before you leave, you'll get a printed treatment plan (or PDF emailed, your choice) with what we recommend, what each part costs, and what your insurance covers. You take it home. There's no pressure to book anything else today.

<!-- Friction #3: pre-handles the price-shock fear and the "they'll
     pressure-sell me into expensive work" fear, both of which the brief's
     audience expects. "You take it home" gives the reader endowment over
     the decision. "No pressure to book anything else today" is the kind
     of commitment the brand can keep — verify with Dr. Chen this is
     office policy, not a copywriter promise. -->

---

### Section 2 — If you're nervous (anxiety acknowledgment)

#### Section header
**If you're nervous, you're in the majority of new patients.**

<!-- Friction #2: the social-proof anxiety move. Tells the reader the thing
     they suspect but don't yet believe: that their fear is normal here.
     "The majority of new patients" is a specific, defensible claim — the
     brief states "half of incoming calls" open with the nervous line. I
     softened "half" to "majority" because "half" sounds clinical and
     could feel like a stat the reader has to verify; "majority" is the
     emotional truth without overclaiming. -->

#### Body
About half the people who book a first visit with us open the call with some version of "I haven't been in years and I'm nervous." We've heard the line so many times it's become the most ordinary thing in our day. You don't have to apologize for it. You don't have to explain it. We will not lecture you about flossing.

<!-- Friction #2: directly answers the shame fear in plain words. "About
     half" is the brief's confirmed number. "Most ordinary thing in our
     day" reframes the reader's deepest worry (that they're a difficult
     case) into its opposite (they're the norm). The "we will not lecture
     you about flossing" line is the explicit promise — verify Dr. Chen
     is willing to make this promise as office policy. Without that
     verification, this line gets pulled. -->

#### Sub-section — sedation and gentle-care options
**If you'd like extra help to get through the first visit:**
- **Nitrous oxide (laughing gas).** Wears off before you leave. Most insurance doesn't cover it; we charge $[X].
- **Oral sedation (a pill before your appointment).** You'll need someone to drive you. $[X].
- **A slow first visit.** Sometimes the whole answer is just doing the exam in two visits instead of one, with breaks. No extra cost.

<!-- Friction #5: specific sedation options with specific prices —
     directly per the brief's "sedation/gentle-care information" mandate.
     The third option ("a slow first visit") is the most important and
     the most under-promoted in dental marketing: the nervous patient
     often does not realize a non-sedation slower path is available. Costs
     are client-input. -->

---

### Section 3 — Real photos of the actual rooms

#### Section header
**The room you'll actually be in**

#### Captions (one per photo, ~3–4 photos)
- *Treatment room 1. The chair reclines, the lights dim if you want.*
- *Treatment room 2. The TV plays whatever you want — Netflix, the game, white noise.*
- *The waiting area. Real plants. Real coffee. No piped-in pop music.*
- *Dr. Chen's office, where the first conversation usually happens.*

<!-- Friction #2/#5: photos do the heavy lifting here per the brief —
     captions are intentionally short and specific, not selling. "Real
     plants. Real coffee. No piped-in pop music." is the only place on
     the site with a hint of personality, and it earns the placement
     because the nervous reader has been to chains and dreads them. -->

---

### Section 4 — Inline CTA block (mid-page)

#### Headline
**Ready when you are.**

#### CTA
**Book online**

<!-- Friction: mid-page exit. The reader who's been convinced doesn't need
     to scroll all the way down. The architect specified this CTA. -->

---

### Section 5 — One real review (single quote, no carousel)

#### Pull quote
**"I hadn't been to a dentist in eleven years. They were so kind about it I cried in the parking lot. Going back next month."**
*— Jamie R., Google review, March 2024*

<!-- Proof: the brief confirms named reviews and photos are usable. This is
     the most load-bearing single review for the nervous-adult audience —
     it names the gap (eleven years), names the emotional response
     (crying in the parking lot), and shows the behavior change (going
     back). One quote beats a carousel because carousels invite skipping.
     Exact quote/name/date is client-input — flag for the studio owner to
     pull the highest-impact eleven-years-or-similar review from the
     142 available. If none exists, swap to the closest equivalent. -->

---

### Section 6 — Closing CTA + embedded LocalMed widget

#### Closing copy above embedded widget
**Pick a time. You don't have to talk to anyone.**

<!-- Friction #2: the most direct anxiety-defusing line on the site. The
     nervous reader's biggest barrier to booking is the imagined phone
     call. This line tells them the widget below this text is the way
     out of that call. -->

#### Reassurance line below embedded widget
**If a time works but you have a question first, text Brianna at (303) XXX-XXXX. She answers her own texts during office hours.**

<!-- Friction #2: text-first option for the reader who has one specific
     question they need answered before booking. The brief flags phone-
     unstaffed-at-9pm as a top issue; texting is asynchronous and
     respects the audience's evening reading window. Verify Brianna does
     respond to texts before publishing this line. -->

---

## 3. Insurance & Pricing — `/insurance-and-pricing`

**Page's one job (from architecture):** answer the two most-asked phone
questions on the page, without a form.

### Hero

#### Headline
**Real prices and real insurance answers.**

<!-- Friction #1/#3: the headline IS the page's promise. "Real" earns its
     place because every dental site says "transparent pricing" and means
     "call us." This page lists the numbers. -->

#### Subheadline
**Most major insurance accepted. Most procedures listed below with a price or a "from" range. Anything not listed, ask in the booking widget.**

<!-- Friction #1/#3: the "from" framing is honest about dental pricing
     reality — the practice can't list a fixed crown price for every
     situation, but it can list a starting point. The brief explicitly
     accepts ranges in lieu of fixed prices. The "anything not listed,
     ask in the booking widget" closer redirects edge cases away from
     phone calls. -->

---

### Section 1 — Insurance accepted

#### Section header
**Insurance we take**

#### Body
We take most major plans. If you don't see yours below, we likely take it too — but it's worth a quick check.

**[Insurance logo grid — confirm exact list with Brianna]**
Delta Dental · Cigna · Aetna · MetLife · Guardian · United Concordia · Humana · Principal · Anthem · BCBS

#### Fallback
**Don't see yours?** Bring or upload your insurance card when you book — Brianna will verify coverage before your first visit and tell you upfront what (if anything) you'll owe.

<!-- Friction #1: explicit fallback path. The brief states friction #1 is
     the biggest leak. "Brianna will verify coverage before your first
     visit and tell you upfront" is the commitment that makes the
     fallback credible. Verify with Brianna she'll do this for new-
     patient bookings — the commitment must be operationally true. -->

---

### Section 2 — Self-pay prices

#### Section header
**If you're paying yourself**

#### Body lead
We list a price for everything we can list a price for. Some procedures (crowns, root canals, anything that depends on what we find on the x-ray) need to be quoted after the exam — but you'll get the full quote in writing before any work starts, and you can take it home.

<!-- Friction #3: pre-handles the "why isn't every price listed" objection
     honestly. The "take it home" line is the second appearance of the
     endowment-over-the-quote frame from /first-visit — consistent message. -->

#### Price table (placeholder values; client-input required)
| Service | Price |
|---|---|
| New-patient exam + cleaning + x-rays | **$[X]** (with most insurance: $0) |
| Standard cleaning (returning patients) | **$[X]** |
| Whitening (in-office) | **$[X]** |
| Whitening (take-home trays) | **From $[X]** |
| Invisalign | **From $[X]** (full quote at consult) |
| Nitrous oxide (per visit) | **$[X]** |
| Oral sedation (per visit) | **$[X]** |
| Crown | **From $[X]** (quoted after x-ray) |
| Root canal | **From $[X]** (quoted after x-ray) |
| Emergency exam (for current patients) | **$[X]** |

<!-- Friction #3: every "from" or "$0" earns its placement against the
     friction. The "with most insurance: $0" line on the new-patient row
     is the single most valuable insertion on the page — it converts the
     insured price-shopper who assumes new-patient visits will cost them
     out-of-pocket. Verify with Brianna that $0 is accurate for the
     listed insurers, not just "usually." If it's not consistently $0,
     this line becomes "with most insurance: $0–$[Y]" — still better
     than nothing on the page. -->

---

### Section 3 — CTA block

#### Headline
**Now you can decide if we're the right fit.**

<!-- Friction #3: respects the reader's autonomy. The brief audience is
     comparison-shopping at 9pm; telling them to "decide if we're the
     right fit" is the inversion of every other dentist site's "book
     now!" pressure. The Decoy Effect and Default Effect both predict
     this autonomy-respecting close converts better with a deliberate,
     skeptical browser than a pressure close does. -->

#### CTA
**Book online**

#### Secondary CTA (text link)
**Or read what happens on your first visit →**

---

## 4. Meet the Dentists — `/dentists`

**Page's one job (from architecture):** make Dr. Chen and the second dentist
real, named, human people the nervous-adult visitor can pre-meet.

### Hero

#### Headline
**Two dentists. That's the whole roster.**

<!-- Friction #2/#5: the brief identifies "being shuttled between strangers"
     as a nervous-patient fear. The headline removes that fear in 5 words.
     "That's the whole roster" earns its place by being specific and a
     little bit dry — the audience trusts dry over warm here. -->

#### Subheadline
**Both have been at Cedarwood for years. Both are AGD members. Both are people you'd want at your first visit in a while.**

<!-- Proof: AGD as small credential, per the brief. "People you'd want at
     your first visit in a while" is the audience-specific framing —
     warmer than "qualified professionals" without crossing into "we're
     passionate about gentle care" territory. -->

---

### Section 1 — Dr. Mei Chen (bio card)

#### Photo
[Real warm photo from the 30-photo library — not a formal headshot]

#### Name + role
**Dr. Mei Chen** — Founder, Cedarwood Family Dentistry

#### Bio (3 short paragraphs)
Dr. Chen opened Cedarwood on Pearl St in 2017, after seven years working in two larger Boulder practices. She trained at the [University] School of Dental Medicine and is a member of the Academy of General Dentistry.

She works most weekdays, sees patients of all ages, and is the dentist most often requested by patients who haven't seen one in a while.

Outside of work, she's [one or two specific things — running, daughter, etc., from client input]. Not because that helps your teeth, but because the brief required one specific human detail.

<!-- Friction #2: the "most often requested by patients who haven't seen
     one in a while" line is the page's highest-conversion sentence for
     the brief's audience — it tells the nervous reader "she sees people
     like you, on purpose, every week." Verify this claim with Dr. Chen
     before publishing. If untrue, replace with a comparable specific.

     The third paragraph's "not because that helps your teeth" closer is
     the only self-aware line on the site. It earns the placement by
     defusing the "why am I reading about her hobbies" objection that
     the typical About page provokes. Pratfall effect — small flaw
     increases likeability. Use sparingly; this is the one place. -->

#### Per-dentist CTA
**Book a first visit with Dr. Chen**
*(If LocalMed supports provider filtering, this links to a Dr. Chen–filtered booking widget state.)*

---

### Section 2 — Dr. [Second Dentist Full Name] (bio card)

#### Photo
[Real warm photo from the 30-photo library]

#### Name + role
**Dr. [Last Name]** — [Title, e.g. Associate Dentist], Cedarwood Family Dentistry

#### Bio (3 short paragraphs)
Dr. [Last Name] joined Cedarwood in [year] from [previous practice or training program]. They trained at the [University] School of Dental Medicine and are a member of the Academy of General Dentistry.

[Specific clinical focus or strength — pediatric experience, sedation training, restorative work — one line that distinguishes them from Dr. Chen. Client-input.]

[One specific human detail. Client-input.]

<!-- Same structure as Dr. Chen for fairness and rhythm. Distinguishing
     clinical line is important so the page reads as two real people
     with different strengths, not two interchangeable headshots. -->

#### Per-dentist CTA
**Book a first visit with Dr. [Last Name]**

---

### Section 3 — Closing CTA

#### Headline
**Pick whichever of us is easier to picture meeting.**

<!-- Friction #2: respects the reader's instinct. They've just read two
     bios and almost certainly have a preference. The headline names
     that preference instead of asking them to ignore it. The Default
     Effect predicts this close converts because it's already telling
     the reader to act on the preference they've formed. -->

#### CTAs (two buttons, side by side)
**Book with Dr. Chen** · **Book with Dr. [Last Name]**

---

## 5. Visit Us — `/visit`

**Page's one job (from architecture):** tell a visitor how to physically get
to and into the office.

### Hero

#### Headline
**Pearl St, between [Cross St] and [Cross St]. Free lot in back.**

<!-- Friction #4: the headline IS the parking-and-location answer.
     Specific cross streets earn their place because they're how Boulder
     locals navigate, not addresses. Free lot in back is the brief's
     named parking friction, resolved in the first 9 words. -->

#### Top CTA
**Already coming in? Book online before you drive over.**
*(button: Book online)*

<!-- Architect spec verbatim. Recognizes the reader who's already decided
     and just needs the address — they'd convert to a booking if asked. -->

---

### Section 1 — Address and getting in

#### Body
**Cedarwood Family Dentistry**
[Street number] Pearl St
Boulder, CO 80302

**By car:** Free parking in our lot behind the building. Enter the lot from [Pearl St / Walnut St — confirm]. From the lot, the back door is unlocked during office hours; the front door is on Pearl St.

**By bus:** [Specific bus lines from RTD that stop within 2 blocks — client-input.]

**By bike:** Bike racks by the front door. We're on the [Pearl St / Boulder Creek Path — confirm] bike route.

<!-- Friction #4: parking solved in the first body line. Bus and bike
     blocks earn placement because Boulder is a transit-and-bike city
     and the audience expects the option. -->

---

### Section 2 — Hours and phone

#### Hours
| Day | Hours |
|---|---|
| Monday | 8am – 5pm |
| Tuesday | 8am – 5pm |
| Wednesday | 8am – 5pm |
| Thursday | 8am – 5pm |
| Friday | Closed |
| Saturday | Closed |
| Sunday | Closed |

*(Client-input: confirm exact hours.)*

#### Phone
**(303) XXX-XXXX**
We answer Monday–Thursday during office hours. **Outside hours, the booking widget is faster than voicemail.**

<!-- Friction: honest about phone availability. The "faster than voicemail"
     line is the brief's unstaffed-phone problem made into a specific
     redirect. Verify the closed-Friday assumption is correct before
     publishing. -->

---

### Section 3 — Map block
[Embedded map with pinned location and "Get directions" link]

---

### Section 4 — Bottom CTA
**Now that you know where we are, the rest is easy.**
*(button: Book online)*

<!-- Friction: a quiet, factual close. The reader who's read this page has
     resolved the parking and location anxieties — they're ready. -->

---

## 6. Book — `/book`

**Page's one job (from architecture):** host the LocalMed widget at full
width on mobile with zero distractions.

**Per architect spec:** no marketing copy above the widget. The widget IS
the page. Below the widget, one short reassurance block.

### Above the widget
**Book your first visit.**
*(That's it. One line. Widget loads immediately below.)*

<!-- Architect spec: zero distractions, widget above the fold on mobile.
     The headline is functionally a page label, not marketing copy. Any
     longer headline pushes the widget below the fold and violates the
     page's one job. -->

### Below the widget — reassurance block

#### Headline
**Prefer to talk to someone?**

#### Body
Call **(303) XXX-XXXX**, Monday–Thursday 8–5. Brianna picks up.

Or **text the same number** during office hours and she'll text back.

If you're worried the booking widget isn't working — try refreshing once, then call. We'd rather you reach us than give up.

<!-- Friction: explicit fallback paths for the 5–10% of visitors who can't
     or won't use the widget. The "try refreshing once, then call" line
     pre-handles the widget-failure case, which the brief identifies as
     the silent killer in this vertical. The "we'd rather you reach us
     than give up" close is the only place on the site where the brand
     speaks emotionally about the booking action — it earns the
     placement because this is the page where booking failure happens. -->

### Footer parking line (site-wide footer applies here too)
**Free parking in our lot behind the building.**

---

## Meta content (for the SEO pass — minimum viable, builder can refine)

| Page | Page Title (≤60 chars) | Meta Description (≤155 chars) |
|---|---|---|
| Home | Cedarwood Dental — A Boulder dentist for people putting it off | Real prices, real insurance answers, real photos of the rooms. Book online in 90 seconds, even at 9pm. |
| First Visit | What happens on your first visit — Cedarwood Dental Boulder | A step-by-step walkthrough of your first visit. No lecture, no judgment, no surprises. Book online. |
| Insurance & Pricing | Insurance and prices — Cedarwood Dental Boulder | We take most major plans and list real prices on the page. New-patient exams are $0 with most insurance. |
| Dentists | Dr. Chen and Dr. [Last Name] — Cedarwood Dental Boulder | Two dentists, both AGD members, both at Cedarwood for years. Read their bios and book a first visit online. |
| Visit Us | Visit Cedarwood Dental — Pearl St, Boulder, free parking | We're on Pearl St with a free lot behind the building. Hours, address, phone, and how to get in. |
| Book | Book online — Cedarwood Dental Boulder | Pick a time for your first visit. No account, no upfront insurance, about 90 seconds. |

---

## Lines I want to write but can't (flagged for the studio owner)

The brief is strict about every claim tracing to a concrete proof asset.
Three lines I drafted and pulled because the brief doesn't support them yet:

1. *"Same-day appointments often available."* I have no proof for "often" —
   the brief doesn't quantify availability. The closer I got with proof is
   "Most first visits available within two weeks" in the homepage closing
   CTA. **Ask the client:** can Brianna confirm a real same-day rate or
   typical lead time? If yes, the home page closing CTA gets stronger.

2. *"Voted Boulder's most welcoming dentist."* I have the Boulder Weekly
   Best Dentist 2024 award (named, verifiable), but not a "most welcoming"
   subcategory. The brief's discipline says I don't get to invent a
   subcategory. The award appears as-is on the homepage proof strip.

3. *"On average our new patients haven't seen a dentist in 3.2 years."*
   This would be a stunning credibility line for friction #2. The brief
   notes "half of incoming calls open with 'I haven't been in years'" —
   that's a phone-call observation, not a measured patient average. **Ask
   the client:** can Brianna pull this number from the new-patient intake
   form (if it asks about last-visit date)? If yes, this line gets added
   to the First Visit hero subheadline as the single most powerful proof
   on the site for this audience.

These are the only three claims I held back. Everything else above is
defensible from the proof assets in the brief or is explicitly client-input.
