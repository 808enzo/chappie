---
claim_type: definition
source: "internal synthesis"
source_type: internal
checked: 2026-09-04
---

# Program vocabulary

The terms the three mechanics assume. These definitions are scoped to this skill. The general
dictionary of marketing metrics, with formulas and denominators, belongs to `metric-definitions`.

## Program cycle

The planning unit of the program: the median interval between purchases in the category for a
retail business, the billing period for a subscription, the deal cycle for B2B.

Derive it, do not assume it. Take completed purchase pairs over a long enough history and use
the median rather than the mean, because a handful of very long gaps drags a mean into
uselessness. Every window, gap and review point in this skill is expressed in cycles, so that it
survives a move to another category.

## Send inventory

The list of everything that leaves the channel in one cycle: manual campaigns, automated flows,
service messages. One line per send, each with an owner. It exists to show the difference
between the planned program and the real one, which is larger than teams expect and hides in the
automated flows.

## Touch load

Messages received by **one person** over a period, counted across every send type. The unit is
per person, not per program. A program sending four times a cycle can still put twelve messages
in front of one recipient once you count the flows. Load is the number to argue about. Volume of
sends is not.

Load is read per person and the gap is enforced per address, and the two come apart on anyone who
sits in the base twice: a work address and a personal one that `list-building` has linked without
merging are two records, each resting on its own timer, and the person receives everything twice.
Where records are linked, run the gap on the linked group rather than on the row, and where they
are not linked yet, that is `list-building`'s to resolve before the load number means anything.

## Engagement window

Agree on a follow-up horizon and how much of the late response the team can afford to miss.
Use comparable ordinary sends with complete follow-up and reporting. For each person and
message, measure the lag from delivery to the first verified human response: a click or an
open you can distinguish from automated activity. Exclude bounces, prefetches, scanners and
unverified activity. Count each responding pair once. For each lag, divide the number of
pairs that responded by then by all pairs that responded within the horizon. Use the earliest
lag that covers one minus the acceptable late share, with one program cycle as the minimum.
Require a late share from zero up to but excluding one. Record both choices
and the period used. With no verified responses, unreliable tracking or an open horizon,
leave the estimate unset. Check for responses beyond the horizon before reusing it.

## Engagement tiers

Recalculate once per cycle at a recorded cutoff. Apply exclusions first. Keep holdout
assignments fixed and exclude unobservable periods from evidence of silence. Use recency
of response to email; purchase frequency belongs to `rfm-segments`.

- **Suppressed.** No marketing where the law, the person's choice or a technical block
  excludes it. Hold unknown eligibility for verification. Check mandatory notices and
  service messages separately.
- **Unclassified.** For new arrivals, including handovers from `welcome-and-activation`, keep people with less
  than a full observable window here, even if a click has arrived. Keep that event for
  review. Use only a permitted starter schedule. If delivery or tracking is in doubt,
  investigate before treating missing events as silence.
- **Active.** A verified response in the most recent window. Include its end and exclude
  its start so a boundary event counts once. Use the base rhythm.
- **Occasional.** No response in that window but a prior verified response, with fewer
  complete silent windows than the agreed dormant threshold. Use the reduced schedule.
  If there has never been a verified response, keep the person unclassified until the
  dormant threshold is met. Do not increase their frequency.
- **Dormant.** The count of consecutive complete silent windows meets or exceeds the
  dormant threshold and is below sunset. Only eligible anchor sends remain.

A tier belongs to the email program, not to the customer. Someone dormant here can be active in
another channel, and merging the two views produces contradictory sends.

**Silence and sunset.** Count back from the cutoff in adjacent, non-overlapping windows.
A silent window needs a delivered opportunity, complete tracking and no verified response.
Keep the window pending until every delivery in it has had the full follow-up horizon plus
reporting lag. A response during follow-up breaks silence even if it arrives after the
window ends. Defer a demotion or sunset while that follow-up is pending. Recheck the same
window when its last follow-up closes. Before acting, check for later responses and withdrawals.
Count newer deliveries in their own windows so they do not keep moving this review date.
Stop the count at a response or a gap in evidence. If a gap prevents classification, hold
the decision and preserve any existing restriction. A missed send cannot promote someone.
Investigate gaps by provider and check for a tracking change before any demotion. Agree on positive whole counts for dormant and
sunset, with sunset later. At sunset stop standing marketing email, anchors included.
Check the customer's activity separately. Only consider a finite return attempt through
`lapse-and-winback` if its own entry conditions, permission and control rules hold.
Keep the stop in force until a separate re-entry decision with fresh evidence and a valid
basis. `list-building` decides what happens to the record.

## Slot

A recurring send in the calendar, defined by five things: purpose, recipient tier, frequency,
owner, and the fallback when there is no material. A send without a slot is a one-off, and a
program made of one-offs has no rhythm to measure. `in-product-messaging` uses the same word for a
screen and format pair, which is a different object; a bare "slot" here is always this one.

## Anchor send

A send tied to something that cannot move: a demand peak, a product launch, a program milestone.
You place anchors on the calendar first, and inside the standing program they are the only sends
the dormant tier receives, the deliberate return attempt of `lapse-and-winback` being outside the
standing program rather than an exception to this.

**Where the peak is comes from `promo-calendar`.** That skill builds the register of the year's
windows first, one row per window with its occasion, dates, audience scope and depth, and the
channel calendar is laid out around it. A channel cannot work out where demand peaks; it can only
read it off the register. An anchor of this skill is a row of that register, and a program that
lays anchors from its own sense of the season will fit the year around its own rhythm and meet the
peak late.

## Send types

- **Campaign.** Assembled by a person, addressed to a segment, scheduled.
- **Automated.** Fired by a customer event or by the absence of one. `triggered-messages` owns
  it. It appears here because it consumes touch load.
- **Service.** The consequence of a transaction: confirmations, status, receipts. Check the
  purpose, basis and permitted route separately. Keep promotions out. Under CAN-SPAM the test
  for mixed commercial and transactional content is the primary purpose of the message. Check
  the subject line and the beginning of the body. **Who this does
  not bind:** the other three regimes, which draw the line between service and marketing in their
  own terms (`legal-regimes.md`, and `consent-and-preferences` for the basis behind either class).
- **Mandatory notice.** What you owe somebody by law or by contract: a recall or safety notice, a
  change of terms, points about to expire, a balance statement. Verify the obligation first.
  Count the notice toward load and the cap. A full cap does not delay a required notice on
  a permitted route. The next lower-priority message yields if the cap is full.
  A technical block or a prohibition covering this notice still
  rules out that route. Alert the notice owner immediately. The send classes and their precedence are
  `contact-orchestration`'s: service, mandatory notice, perishable and personal, automated flow,
  campaign. This skill uses those. Its own three-way split of campaign, automated and service says
  who assembles a send, not which of them yields.

## Suppression

Two kinds, and the difference is whether you may ever override the rule.

- **Hard suppression.** Legal or technical, enforced by the platform: no valid consent where
  consent is required, unsubscribed, hard-bounced, on the suppression list. Never overridden.
  A pause the person asked for belongs here too and behaves differently from the rest: it carries
  an end date, it releases itself, and the resume lands in the tier's cadence rather than in the
  queue that piled up during it. `consent-and-preferences` records the instruction and its end
  date; applying it to an audience, and resuming into the rhythm, is this skill's.
- **Program suppression.** Rules the program sets for itself: minimum gap between touches, recent
  purchase, higher-priority flow in progress, open support incident. Tunable, reviewed once per
  cycle. None of them reaches a mandatory notice: a rule written to space out promotions has no
  business holding back a recall or a change of terms.

**Suppression scope.** How far one prohibition reaches: the address or channel, the sender as a
whole, one brand, one message type, or one program. Apply a refusal at the scope the person
specified. A hard bounce follows the address across brands; program suppression stops at its own
program. The scope belongs to the prohibition, not to the list it sits on. The five scopes and
their precedence are in `send-selection-and-suppression.md` step 2.

**Sender.** Check the named parties, including anyone on whose behalf the message went out,
against the permission record and the From identity. Use the actual withdrawal wording to set
scope with `consent-and-preferences`. A sender-wide email withdrawal covers every brand
sharing that From identity, even across separate lists.

## Active core

Among reachable people outside the program-wide holdout, divide unique people with a verified response
inside the engagement window by all such reachable people. The denominator starts with
the reachable base in the channel as `metric-definitions` states it, the people you can get a
message to: a basis that still holds, an address that works, not suppressed. It is not
`list-building`'s active base, which is the wider tier the sending systems read from. It moves for reasons that have nothing to do with
the program, so the count goes next to the share every time, or a cleanup reads as a collapse.
Report an empty denominator as undefined. Flag incomplete coverage and count recent arrivals
separately. A verified click can count here before the person has enough history for a tier.
Compare cycles under the same window and tracking rules. Check changes in reach and mix
before interpreting a change in share. For warmup and recovery use `deliverability`'s
audience and volume checks.

## Channel revenue share

The channel's contribution to total revenue, always stated with the attribution method next to
it. Two systems attributing the same period will disagree, sometimes by a wide margin, and a
share quoted without its method compares to nothing, including its own value from last cycle if
the method changed in between.

## Revenue per recipient, the control metric

**What it measures.** Revenue attributed to a cycle's sends, divided by the people who received at
least one of them.

- **Numerator:** revenue credited to the cycle's sends. Match records by order ID. Apply one
  credit rule across sends and cycles so that the total credit for an order never exceeds its value.
- **Denominator:** combine the delivery lists for the cycle and count each person once, whether
  they opened the messages or not. For revenue per delivered message, count every delivered copy
  instead. If a denominator is zero, report that measure as undefined.
- **Window:** keep the attribution window fixed and shorter than a program cycle. Even a short
  window can cover the same order for sends on either side of a cycle boundary. Apply the credit
  rule across that boundary and wait for every send's window to close before comparing cycles.

**Count both ways.** In this made-up example, two sends each reach the same 10,000 people once
and earn 20,000 in credited revenue. That gives 20,000 / 10,000 = 2.00 per person and
20,000 / 20,000 = 1.00 per delivered message.

In the next made-up cycle, repeat both sends to the same people, deliver a third to 8,000 of
them and record 24,000 in credited revenue. Reach stays at 10,000. Deliveries total
10,000 + 10,000 + 8,000 = 28,000. Revenue per person rises to 24,000 / 10,000 = 2.40.
Revenue per delivered message falls to 24,000 / 28,000, about 0.86. Use the first measure for
the program. The comparison alone cannot tell you how much the third send added.

**How to read it.** Per cycle, next to total channel revenue, and against a holdout where you have
one, otherwise against the program's own history. Check reach too: if you drop low-revenue
recipients, the average can rise while the channel earns less.

**Against a holdout the metric changes shape.** A control group received nothing, so there is
nothing to attribute to it and a credited numerator is zero there by construction. Read revenue per
person assigned in each group over the same window, in any channel, with no credit rule, and take
the difference. That is a control drawn from the base and rotated, which is the global control of
`experiments-and-holdouts`, not the send-level holdout reserved for testing one send.

**Holdout membership survives the tier recalculation.** Freeze the tier at assignment for
analysis. Exclude the program-wide control from both sides of the active core. For a local
holdout, keep unrelated eligible deliveries and responses in scope. A withheld treatment
supplies no evidence of silence. Honor later withdrawals immediately.

**This library has no citable benchmark for this metric.** Say so when asked, then build a
self-baseline: take eight to twelve completed cycles that closed before the first cycle you read
against them, since a band that takes in a cycle can never flag it. When someone asks about a fall already under
way, the first cycle you read is the first one they ask about, and you read the cycles since
against the band in order. Compute the median and the spread, the band from the lowest to the highest of them. Eight to twelve is a starting point rather
than a computed minimum, and a cycle whose attribution window has not closed is not one of them. A
baseline built this way belongs to the person who built it. It is not a market number and it does
not travel to anyone else's program.

When you read a new cycle against that band once its attribution window has closed, use the signal
rule of `metric-definitions`: a cycle inside it is noise, one cycle outside it is a flag that sends
you to rule out a measurement, delivery or list cause (steps 1 to 3 of `declining-returns.md`), and two cycles in a row beyond the same edge,
both read against the band in force at the first of them, are a signal. With n cycles in the band
and nothing changed, a flag fires in 2/(n + 1) of cycles and a signal in 4/((n + 1)(n + 2)). With
twelve cycles, that is 2 in 13 and 4 in 182, about 1 in 45; one edge alone halves both.
These averages assume independent values from the same continuous distribution. Report the
rate for the rule that triggers action, using the actual n and the edge or edges you watch. With no cycles
in hand, give the rule and formula only. For a seasonal series, compare ratios to the same
period one season earlier. Ratios can share a cycle, so state that actual rates can fall on
either side of the estimate. A missing ratio breaks the pair. See `declining-returns.md`,
Entry conditions, for the low edge and the additional checks on revenue and volume.
