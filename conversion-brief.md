# Conversion Brief — Cedarwood Family Dentistry

> Source: 40-min discovery call with Dr. Mei Chen (owner) and Brianna (office
> manager), captured in `discovery-questionnaire.md`. Vertical pattern loaded:
> appointment/booking businesses, anxiety/avoidance sub-type. Sections marked
> **UNCONFIRMED** require a real client answer before the architect runs;
> they are NOT assumptions to act on.

## The One Action

**UNCONFIRMED — assumption, verify with client.**

Working hypothesis: **book a new-patient appointment online via the embedded
LocalMed widget.**

Why this is only a hypothesis and not an answer: the client named three actions
("book an appointment, show services, let new patients meet the dentists") and
when explicitly pressed to pick one, declined: *"Probably... all of them? If I
had to pick I guess bookings, but if someone comes in because they read about
Dr. Chen on the About page that's also a win. We just want growth."*

Why the hypothesis is reasonable as a starting point (but still needs client
confirmation, not strategist confirmation):
- The vertical pattern for booking businesses is unambiguous — the one action
  is "book an appointment," and the highest-leverage move is removing the
  phone-call requirement at peak motivation (evenings, when phones are
  unstaffed).
- The client's own data corroborates the pattern: most new-patient bookings
  already come in 7pm–10pm on phones, exactly when the office is closed.
- "Show services" and "meet the dentists" are supporting content that exists
  to make booking happen — they are not parallel actions, they are unblockers
  for the booking action. That collapse may be acceptable to Dr. Chen, but
  she has not been told it and has not agreed to it.

**Question to put back to the client before build, in plain words:**
"If the site got more bookings but fewer general visitors who 'just browsed
the About page,' would you consider that a win? If yes, booking is the one
action and everything else serves it. If you'd be unhappy with that trade,
we need to talk before I commission the build."

## The One Audience (and their context/device)

**Partially confirmed; segment definition UNCONFIRMED.**

What IS confirmed (Brianna's booking-system data, treat as fact):
- Device: **mobile phone** (overwhelming majority of new-patient bookings).
- Time/context: **evenings 7pm–10pm**, after kids are in bed, on the couch.
- Mode: comparing options, not in crisis. (The behavior — booking from the
  couch — is a considered choice, not a pain emergency. Dental-emergency
  visitors call; they don't shop on the site at 9pm.)

What is NOT confirmed: **who** specifically. The client said "everyone who
needs a dentist in Boulder really. We see families, college students from CU,
retirees. We don't want to exclude anyone." That is the textbook "we don't
want to narrow" answer, and it does real damage downstream — the homepage
hero, the proof selection, the tone of the anxiety-reassurance copy, and
the photography choices all hinge on it. "Everyone" is not an audience the
copywriter can write to.

**The vertical pattern offers a sharper hypothesis worth putting to the
client:** for an anxiety-axis dental practice, the audience that moves the
business most is *the nervous adult new patient who hasn't been to a dentist
in years and is finally bringing themselves (and possibly their family) in.*
Half the client's incoming calls open with that exact line, per the
questionnaire. This is the audience whose friction list the client described
most vividly — it is also the audience the proof assets (gentle care,
photos of the actual rooms, dentist bios) are aimed at.

**Question to put back to the client:** "If we built the site primarily for
the nervous adult new patient — copy, photos, proof, the whole feel — would
that exclude the families and CU students you don't want to lose, or would
it actually serve them too? Our read is it serves them too, because nobody
prefers an unwelcoming dentist. We need your call before we narrow."

## Friction Inventory (ranked, worst first)

Five concrete, named frictions, drawn from client statements. Ranked by what
the vertical pattern and the client's own incoming-call data suggest is
costing them the most bookings.

1. **Insurance opacity.** Visitors don't know if Cedarwood takes their plan.
   The practice accepts most major plans but does not list them on the
   current site. Two local competitors show insurance logos on the homepage.
   This is the single most-asked question on incoming calls — meaning every
   call that doesn't happen is a likely lost booking.

2. **No reassurance for the nervous patient.** Roughly half of incoming calls
   open with "I haven't been in years and I'm nervous." The current site has
   no "what to expect on your first visit" content, no acknowledgment of
   anxiety, no sedation/gentle-care information. A nervous person browsing
   at 9pm has no reason to believe Cedarwood will be different from the bad
   experience that kept them away.

3. **No prices for self-pay services.** Whitening, Invisalign, and out-of-pocket
   cleaning costs are asked about constantly but not posted. Combined with #1
   (insurance), the site forces every price-sensitive visitor into a phone
   call the client cannot answer at 9pm. Competitor's "$99 new-patient
   cleaning + xray" offer is exactly this friction solved in one line.

4. **Hidden parking.** Downtown Boulder, perceived parking pain. The practice
   has a free lot behind the building and nobody knows. Low-cost to fix,
   real conversion impact for the on-the-fence visitor — parking anxiety is
   a common silent reason people pick a suburban dentist over a downtown one.

5. **No first-visit walkthrough / no "are you gentle with anxious patients"
   answer.** Distinct from #2 (the emotional reassurance) — this is the
   procedural "what literally happens when I walk in, who do I meet, how
   long does it take, do you offer sedation." Same incoming-call evidence
   from the client: "Do you do sedation / are you gentle with anxious
   patients?" is one of the five questions always asked. An unanswered
   procedural question at 9pm is a closed tab.

Note for downstream agents: items 1, 2, 3, and 5 all share a root cause —
the current site forces a phone call to learn anything that matters, and
the phone is unstaffed when the audience is actually deciding. The build
must answer these on the page, not promise to answer them on a call.

## Proof Assets (only concrete ones)

Accepted as-is from the questionnaire (all concrete, all verifiable):

- **8 years in operation.** Opened 2017.
- **~2,400 active patients.** Use as a credibility anchor, not a brag.
- **142 Google reviews at 4.8 average.** Volume + recency + rating all strong.
  Client has confirmed names and photos from those reviews can be used.
- **"Boulder's Best Dentist 2024" — Boulder Weekly reader-voted award.** Real,
  named, local, verifiable. High-value local-trust proof; use prominently.
- **Both dentists are AGD (Academy of General Dentistry) members.** Use as a
  small credential badge, not a hero element.
- **~30 real photos** from a recent professional shoot: office interior,
  treatment rooms, both dentists, the team. All releases signed. This is
  the single most valuable proof asset for the anxiety-axis audience —
  seeing a real warm room and real faces is what defuses "I'm nervous."
  Treat these photos as load-bearing, not decorative.

Explicitly REJECTED as proof, per the discipline of this role:

- *"We're really passionate about gentle, family-friendly care and we treat
  every patient like family."* This is sentiment, not proof. A nervous
  visitor has heard the same line on every dentist site they've already
  rejected. The reviews, the photos of the actual rooms, the named award,
  and a real first-visit walkthrough do this job. The sentence itself
  must not appear in the build.

## Measurable Target (the monthly number)

**UNCONFIRMED — assumption, verify with client.**

Working hypothesis: **new-patient appointments booked online per month**,
measured directly from the LocalMed dashboard. Baseline is 12–15/month
(per Brianna). A defensible 6-month target is **20–25/month**, i.e.
roughly +60% over baseline, achievable for an anxiety-axis dental site
that fixes the insurance/anxiety/pricing friction stack above.

Why this is unconfirmed and must be ratified by the client before the
architect runs:

The client's actual answer to the question was: *"More website visitors I
guess? And bookings, but we can't really tell which bookings came from the
website vs people who would have called anyway."*

That answer contains two problems my role exists to refuse:

1. **"More website visitors" is a vanity metric** and is explicitly forbidden
   as a primary target. Traffic without bookings is not business value, and
   "the website is working" cannot be defined by a number that does not
   prove the business benefit.

2. **"We can't tell which bookings came from the website"** is a real
   limitation, not a reason to give up on measurement. The site uses
   LocalMed, which already tracks online bookings as a distinct channel
   separate from phone bookings. The number is available; the client just
   isn't looking at it yet. The phone-bookings question is separate and
   can be partially attributed by a single front-desk question ("how did
   you find us?") — but that is a process change, not a website target.

**Question to put back to the client:** "We propose measuring success by
LocalMed-tracked new-patient online bookings per month, starting baseline
12–15, target 20–25 in six months. Are you willing to commit to that as
the number we report on monthly? If you want phone bookings included, we
need Brianna to add one question to the front-desk script. Yes or no
before the architect starts."

## Implications for the build (the contract the architect inherits)

1. **Price and insurance must be visible without a form, on a phone, in the
   first scroll.** Friction #1 and #3 are the largest leak. Insurance logos
   on the homepage; a self-pay price list (or at minimum a clear "from $X"
   for cleanings, whitening, Invisalign) on or one tap from the homepage.
   If the client cannot publish exact prices, ranges are acceptable; "call
   us for pricing" is not.

2. **"What to expect on your first visit" is not an optional page — it is
   the conversion centerpiece for the nervous-adult audience.** Treat it as
   important as the booking page itself. Must include: walk-through of a
   first visit (procedural), explicit acknowledgment of dental anxiety,
   sedation/gentle-care information, named photos of the actual rooms and
   the dentist who will see them. This is the page that converts the 9pm
   couch-browser who has been putting off the dentist for three years.

3. **LocalMed booking widget must be one tap from every page on mobile**,
   with the embed live-tested end-to-end (does a test booking actually
   land in the calendar and notify the front desk?). The vertical pattern
   flags this explicitly as the most common silent killer in this category:
   a widget that displays availability but doesn't actually route bookings.
   Non-negotiable verification path.

4. **Parking is a one-line fix that the build must not overlook.** A short
   "free lot behind the building, enter from [street]" line on the contact
   block, the booking confirmation, and ideally near the address in the
   header on mobile. Cost to implement: zero. Cost of omitting: a real
   conversion leak the client has already identified.

5. **Photo selection is strategic, not aesthetic.** The 30-photo library
   must be filtered through the anxiety-axis lens: real treatment rooms
   that look warm and bright, real faces of the dentists, real team
   members. No close-ups of instruments, no clinical-cold imagery, no
   stock-photo "happy family laughing at camera" — the client has
   explicitly forbidden the latter. The copywriter and builder should
   treat the photo brief as part of the conversion brief, not a separate
   choice.

## Vertical patterns applied / overridden

**Patterns from the appointment/booking vertical that THIS client confirmed:**
- *Anxiety/avoidance sub-type identified.* Confirmed by "half our calls
  start with 'I haven't been in years and I'm nervous.'" This sets the
  tone for the entire site: reassurance-first, not vibe-first.
- *Online booking is the one action.* Tentatively confirmed (see the One
  Action section — client did not commit cleanly, but their own data
  agrees: 7pm–10pm mobile, when phones can't answer).
- *Insurance/price/services accuracy is conversion-critical.* Strongly
  confirmed — friction #1 and #3 are exactly this.
- *Provider profiles matter.* Confirmed; client lists "both dentists' bios"
  as a must-have. Photos from the shoot make this credible.
- *"What to expect" content as anxiety defusion.* Confirmed by the call
  pattern; the current absence of this content is friction #2 and #5.
- *Proof stack: real reviews + credentials + real photos + price
  transparency.* All four assets exist and are usable.
- *Mobile-first.* Confirmed by Brianna's booking-system data.

**Patterns the client's reality OVERRIDES or requires the studio to test
before trusting:**

- *Standard pattern: "the one action is unambiguous."* The client refused
  to commit to a single action. The strategist is NOT overruling the
  pattern — the pattern is correct — but the brief honestly records that
  the client did not yet agree to it. The architect must not proceed
  until the studio owner gets a direct yes.

- *Standard pattern: "narrow to one audience."* The client refused to
  narrow ("everyone in Boulder"). Same handling — pattern is correct,
  client agreement is missing, do not silently narrow without it.

- *Standard pattern: "measure a real business number."* The client offered
  a vanity metric and admitted to no attribution discipline. The pattern
  is correct, the client needs to ratify the proposed LocalMed-based
  number, and Brianna needs to commit to the front-desk attribution
  question if phone bookings are to count.

- *Standard pattern caution: "the booking widget is highest-risk."* The
  build must include a live end-to-end booking test as an acceptance
  criterion — this is not auto-applied by the vertical, it is being
  recorded here so the architect cannot quietly skip it.

---

This brief is now the contract. Architect, copywriter, and builder agents
must not contradict it. Re-run me if the business goal changes.

**Three answers are still needed from the client before the architect runs.**
The studio owner should obtain explicit yes/no on:
1. Is online booking THE one action, with all other content subordinate to it?
2. May we write primarily for the nervous adult new patient, trusting that
   doing so still serves families and CU students?
3. Will you report on LocalMed-tracked online new-patient bookings monthly,
   with a 6-month target of 20–25/month from a 12–15 baseline?
