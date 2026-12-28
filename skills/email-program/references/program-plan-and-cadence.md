---
claim_type: mechanic
source: "internal synthesis"
checked: 2026-09-04
---

# Program plan and cadence

A program is a repeating cycle in which every send has a slot, a tier of recipients, and an
owner. Without those three, the channel is a queue someone fills on Monday morning, and its
volume drifts upward until the audience pushes back.

## Entry conditions

Start the inventory even if history, the channel owner or evidence of permission is missing.
Before proposing an audience, verify the basis, address and exclusions for that purpose.
With no history use step 9. With partial history report coverage and only classify people
with enough evidence under step 3.

## Exit conditions

For the first review, return the inventory and a row the team can use:
`stream | eligible audience and exclusions | proposed slot or hold | evidence | missing field and source | owner | review date or event`.
Use known facts first. For each gap ask only for the missing fact, who owns it and when it
will arrive. If the owner or date is unknown, name the role to ask and the event that
unblocks the decision. A draft does not authorize a send or change to a live program.

For a complete plan add tiers, rhythm and minimum gap per tier, slots, suppression rules and
a calendar for one cycle. Reserve a review before the next cycle's calendar.

## Sequence

**1. Inventory what already goes out.** List automated flows, campaigns and service messages
over the last complete cycle, or the available span if shorter. For sends, deliveries, human
responses, orders, cancellations, opt-outs and suppressions, record the source, person key,
event and message keys, timestamp, coverage and reporting lag. Mark missing feeds unknown.
Deduplicate events, retain distinct deliveries and count touches per person before grouping
by tier. If returns are falling and tiers are missing, run the first three diagnostic steps
in `declining-returns.md` alongside steps 1 to 3 here. Do not wait for tiers to check tracking,
delivery and list composition.

**2. Set the planning unit.** One program cycle is the median interval between purchases in the
category, the billing period for a subscription, the deal cycle for B2B. Plan in cycles, not in
calendar months. A month means nothing in a category people buy from twice a year, and it
over-plans a category they buy from weekly.

**3. Sort the list into engagement tiers.** Use `program-vocabulary.md`, Engagement window
and Engagement tiers. Keep verified human clicks and human opens separate from prefetches,
scanner traffic and uncertain events. A purchase alone does not count. Confirm the cycle,
the observation horizon, the share of late responses the team accepts missing, the boundaries
for dormant and sunset, and the rhythm and gap for each tier. Show how many people move at
each candidate cutoff and the later responses, complaints and opt-outs in comparable closed
periods. If the team has no cutoff yet, return the counts and the open decision. Do not
assign a date for stopping mail, change cadence or create an active audience by assumption.
Revisit when follow-up and reporting have closed for the last delivery in the window,
then before each cycle's calendar. See `program-vocabulary.md`, Silence and sunset.

**4. Assign a rhythm per tier.** The base rhythm belongs to the active tier. The occasional tier
gets a smaller schedule. Record which slots it keeps and the minimum gap on the person,
subject to the signup promise and cross-channel cap. Compare candidate schedules by test
under step 8. The dormant tier gets anchors only until sunset. Apply hard exclusions before
any tier, including anchors. Check service and mandatory notices separately on their own basis.

**The rhythm yields to a delivery ceiling.** While `deliverability` runs a warmup or a placement
recovery, the volume ceiling it sets outranks the planned rhythm, and the rhythm holds still for
the length of each of its steps instead of moving one step per cycle. Change both at once and you
can read neither the provider's reaction nor the program's. One rhythm for the whole list is a starting state: it is what a program
looks like before you have enough data to tell the tiers apart, and you leave it behind as soon
as you do.

**5. Define the slots.** Every recurring send gets one: purpose, recipient tier, frequency,
owner, and what happens when there is no material for it. Keep a reserve of subjects that are
not tied to an occasion. A slot you cannot fill is what breaks the rhythm, and once the rhythm
breaks, people stop expecting the mail.

**6. Write the suppression rules.** You execute them in `send-selection-and-suppression.md`, but
you decide them here. They belong to the program, not to whoever assembles a given send.

**7. Lay out the calendar for one cycle.** Anchors first: the rows of `promo-calendar`'s register
that fall inside the cycle, product events, anything that cannot move. The register is built before
the channel calendar and the anchors are read off it, because where demand peaks is a fact about
the category rather than something a channel can work out; a calendar laid out first will fit the
year around its own rhythm and meet the peak late. Slots fill what remains. Leave one slot unassigned as
reserve. Split the calendar into two groups, sends that go on a fixed date and sends that can
float to a better day. Only the first group blocks anything.

**8. Change rhythm only by test.** One step per tier per cycle, one variable at a time. Change
rhythm and content in the same cycle and you get a result nobody can read. Test design belongs
to `experiments-and-holdouts`.

**9. Separate a first send from a restart.** With no sending history, draft one slot for
eligible recent subscribers or buyers. Agree on a recency cutoff from the signup promise
and the relationship cycle. Record this as a temporary proxy. A purchase gives no permission
to send. Check exclusions, controls, gaps and the delivery ceiling. Replace the proxy after
the first complete observation window with reliable data. If timing or eligibility is unknown,
return the inventory and a hold. On restart use recent verified responses to mail. If the
history is stale or missing, check delivery and tracking before widening. In both cases
`deliverability` sets the ramp. Tell people at signup how often to expect mail and honor it.

## Thresholds and timings

None of them is a market norm. The windows you compute from the program's own data; the counts are
starting points this skill chose, and they are marked as such.

- **Engagement window:** at least one program cycle. Use the first-response calculation
  in `program-vocabulary.md` with the agreed observation horizon and acceptable late share.
- **Sunset:** the agreed count of complete silent windows with real opportunities to respond.
  Check exclusions first. Stopping standing email does not establish customer lapse.
- **Rhythm change step:** one send per tier per cycle, in either direction. A starting point.
- **Reading a change:** no conclusion before two full cycles have run under the new rhythm. A
  starting point, and the one to revisit first in a category with long cycles, where two cycles can
  be a year.
- **Subject reserve:** at least one slot's worth, held at all times. A starting point.
- **Tier recalculation:** once per cycle, before you lay out the calendar.
- **Ramp step when starting from zero:** set by delivery state, not by a volume target.

## Edge cases

- **The list is too small to tell tiers apart.** Keep one agreed rhythm for eligible people
  only. Compare like periods and revisit when the team can distinguish the schedules under
  its test plan. Keep suppressions, controls and the delivery ceiling in force.
- **No purchase history**, because the business is new or the product is bought once. Derive the
  cycle from product events instead: signup, activation, usage milestones.
- **Seasonal category with no interval between purchases.** Replace rhythm with season windows:
  dense inside the window, anchors only outside it.
- **The list is growing fast.** Recalculate tiers every cycle. Keep new arrivals unclassified
  until they have a full observable window. An address that has never received mail cannot
  supply evidence of silence.
- **Low-frequency, high-consideration category**, bought once in several years. Content carries
  the program, the selling slots hang off anchors, and you read the control metric per cycle
  rather than per send, because single sends will show nothing.
- **B2B.** The cycle is the deal cycle, the mix leans to content over offers, and the calendar
  respects the buying organization's dead periods: end of quarter, end of financial year,
  holiday shutdowns. Those periods move response itself, not only how much you send.
  Lifecycle work before the deal belongs to `b2b-lifecycle`. After the deal, `b2b-retention` gives
  each stage of the contract term an ownership class, and the class decides whether this program
  may send at all: under an account manager's class it sends only from the allowed set that skill
  names, and a stage with no class has no right to send. Read the class before the tier. The rhythm
  changes here, the reasoning does not.
- **Two brands or two markets on one platform.** They are two programs with two calendars, even
  when they share a template. Merge them and you lose track of which one carries the number.

## Failure modes

How you see that the mechanic is not working, and what you do about it.

- **Revenue per recipient closes below the low edge of its band in two cycles in a row while volume
  rises** (entry condition (a) of `declining-returns.md` without its revenue condition; that file
  gives the false-alarm rate). Separate the two
  kinds of volume before you act, because the metric answers them differently. More touches to the
  same people leave the denominator where it was, so a fall means the extra sends earned nothing:
  the program is buying revenue with load. Wider reach adds people to the denominator, and a fall
  there is arithmetic rather than fatigue, which is why total channel revenue is read next to it: if
  the channel earns more in total, reach is working. Freeze volume and switch to
  `declining-returns.md` in the first case, and in the second when total channel revenue did not
  rise; when it rose, decide whether the reach is worth its cost and record the decision.
- **Unsubscribes and complaints rise in a tier right after its rhythm went up.** Roll that tier
  back one step. This is the only change you revert without waiting for the cycle to finish,
  because you pay for the wait in list damage.
- **Slots sit empty and sends get assembled at the last minute.** The slot count exceeds what the
  team can carry. Cut slots until the calendar is executable. Trying harder does not fix it: the
  rhythm is the asset, and the rhythm fails first.
- **Tiers do not differ in response after two cycles.** Recency of response carries no
  information for this audience. Return to one rhythm and look for a different signal.
  `segmentation` owns that search.
- **Nobody can say who owns a slot.** You have a habit, not a plan. Restart at step 1.
