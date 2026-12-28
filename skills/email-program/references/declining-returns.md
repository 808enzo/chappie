---
claim_type: mechanic
source: "internal synthesis"
checked: 2026-09-04
---

# Declining returns: diagnosis and recovery

A falling channel has a short list of causes. The order below is not a ranking by what a check
costs: it runs by dependency, because each step can invalidate the reading of every step after it.
A broken attribution makes the load number meaningless, mail that does not arrive makes every
response number a shadow, and a base that stopped growing changes the mix the later steps read.
Work it out of order and you rewrite copy for a problem that turns out to be an attribution change.
Where two steps do not depend on each other, take the cheaper one first.

## Entry conditions

When tiers are missing, start steps 1 to 3 of `program-plan-and-cadence.md` alongside
diagnostic steps 1 to 3 below on the first sign of a fall. Do this even without a baseline
or with just one flag. Report gaps in coverage before interpreting the active share. Keep
recovery changes on hold until the entry and diagnosis checks pass.

- Enter on either of two conditions. (a) The control metric, revenue per recipient per cycle,
  closes below the low edge of its self-baseline band (the lowest value among the baseline's cycles)
  in two completed cycles in a row, both read against the band in force at the first of them,
  **while total channel revenue did not rise**. (b) The channel's share of revenue closes below the
  low edge of its own band in two completed cycles in a row, read the same way, while send volume
  stays flat. A metric falling because the program reached more people while the channel earned
  more is arithmetic, not decline, and it does not open the mechanic.
- One cycle below the band is a flag, not an entry: run steps 1 to 3 on it and wait for the next
  cycle. By chance a flag fires in 1/(n + 1) of cycles, and every entry changes the program and the
  cycles you read after it. Enter on one cycle only where a late catch costs more than a false
  alarm, and state that rate (Limits in `SKILL.md`).
- Each condition is the signal rule of `metric-definitions`, applied to the low edge only. With n
  cycles in the band and nothing changed in the program, two cycles in a row fall below the band by
  chance in 2/((n + 1)(n + 2)) of cycles: with twelve cycles, 2 in 182, or 1 in 91. The second half
  of each condition (revenue not rising, volume flat) can only lower that rate for its branch; the
  two branches together can reach up to the sum of the two bands' rates, each for its own n: twice
  it where both bands have the same n. These rank rates assume independent values from the same
  continuous distribution. When you report entry, state the assumption and calculate the
  false-alarm rate of the rule you used for each band at its own n. For a two-cycle decision,
  give the pair rate even if you have already reported the flag rate. If the denominator
  falls below the smallest in the band, note the change in volume beside the flag.
- In a seasonal program, divide each cycle's value by the value for the same period one season
  earlier. Build the band from earlier ratios. If either value is missing or the divisor is zero,
  leave that ratio out and break the pair. For each new pair, check whether a source cycle
  appears in more than one ratio across the band and the pair. Even a short band can share a
  cycle with a later pair. Treat the rates and their sum as approximations: the actual rates
  can be higher or lower.
- Keep the band fixed between scheduled
  rebuilds rather than rebuilding it at each cycle's review of the plan, and never rebuild it while
  a flag waits for its second cycle or over a signal's cycles: a band rebuilt every cycle takes in
  the shifted cycles and moves its low edge toward them, so a fall that does not produce a pair at
  once can be caught later or not at all, and a band rebuilt over a signal reads a fall that stays
  at the signal's level as noise. For the next band use only the run from the first cycle of
  the signal. Wait for eight usable observations and the first review that permits a rebuild
  (`metric-definitions`). More cycles beyond the same edge do not restart that count.
- With no band yet (fewer than eight completed cycles that closed before the first cycle you read
  and after the metric's definition, attribution window or method last changed, or, in a seasonal
  program, fewer than eight such ratios to the same period of the previous seasonal cycle), say that
  the entry conditions cannot be checked yet and give the date the eighth closes, and say so plainly
  where that date is years away. Steps 1 to 3 check the measurement, the delivery and the list, not
  the program, so they do not wait for an entry condition: run them on any fall that worries you.
- Your comparison is like for like: same definition, same attribution, and in a seasonal program
  the same season. Establish that before you enter, or step 1 will establish it for you.

## Exit conditions

The metric that opened the mechanic closes at or above the low edge of the band in force at entry
in two completed cycles in a row, and you have either walked volume back up to plan in steps or left
it below plan on purpose. Leaving it below plan is a legitimate exit: a
smaller program that earns beats a large one that does not.

## Sequence, and the order is the mechanic

**1. Rule out a measurement artifact.** Did attribution change? Did link tagging break? Did the
report window or the denominator change? Did the way you count opens change? Opens are the softest
number here. A mailbox provider that prefetches records opens no human made, and when your sending
platform changes what it filters out of those, the reported figure moves in either direction with
nothing happening in the program. Image blocking works the other way and removes opens that did
happen. Read a move in opens as a reason to check the counting method, not as a reading of the
program.
Restore comparability first. When the drop lives here, stop: there is nothing to fix in
the program.

**2. Rule out delivery.** Check inbox placement, bounces and complaints by provider.
Investigate a concentrated fall with `deliverability`. Check tracking and audience mix too.
Hold demotions based on suspect silence until you can verify delivery and measurement.

**3. Rule out list composition.** Is the active share shrinking? Has the inflow of new
subscribers dropped? A channel fed by a capture surface that stopped converting decays for
months while the program itself stays unchanged. That belongs to `onsite-capture` and
`list-building`, not here.

**4. Check load.** Have touches per person risen, counting automated flows and counting the other
channels the same person is on? When load has risen, **reduce before you add**. Teams skip this
step, because the intuitive answer to a falling channel is more sends, and more sends is what
deepens the decline when fatigue is the cause.

**5. Check program composition.** The share of selling slots against the rest, how often the same
subject repeats, how much volume goes to the dormant tier. A program drifts to promotion-only one
urgent request at a time, and you see the drift only when you list the slots side by side.

**6. Only now, offer and content.** When steps 1 to 5 come back clean, the problem is what you
say or what you offer, which puts it in `email-copy` and `offer-design`. Reaching this step with
the earlier ones ruled out is a useful result: it tells the copy team the problem is theirs.

## Recovery

Run these in order once you have the cause:

1. **Freeze volume.** No new slots until the metric closes a cycle at or above the low edge of the
   band in force at entry. The freeze is what makes every later change readable.
2. **Restrict mass sends to the verified active tier.** Leave occasional and unclassified
   people out of those sends. If you cannot identify that tier, hold the narrowing decision
   and any changes that depend on it. Restore hard exclusions immediately in either case.
   Dormant people get eligible anchors only until sunset. Email silence alone does not
   trigger a return attempt.
3. **Restore suppression rules** switched off during the push that preceded the decline. Check
   each rule against the plan rather than asking whether anyone changed one.
4. **Move rhythm one step per cycle**, in the direction the diagnosis pointed.
5. **Walk volume back up in steps** once the metric meets the stability threshold (Thresholds and
   timings). A step is one widening of the
   audience by recency of response, and it is authorized by signal rather than by the calendar:
   refusals, complaints, the provider's reputation reading and response itself, all of them read
   per provider (`deliverability`, which owns the ladder and whose ceiling outranks the plan while
   it runs). Stop at the step where any of them moves the wrong way, and treat the step below it as
   this audience's ceiling.

## Thresholds and timings

- **Entry:** two completed cycles in a row below the low edge of the self-baseline band, either of
  revenue per recipient with total channel revenue not rising, or of the channel's share of revenue
  with send volume flat (the full rule and its false-alarm rate: Entry conditions).
- **Measurement after any change:** not before the end of the cycle in which you made it.
- **Variables changed at once:** one.
- **Comparison basis:** the self-baseline band of the metric's current definition; in a seasonal
  program, a band built from ratios to the same period of the previous seasonal cycle, never the
  previous month alone.
- **Stability, for exit:** two completed cycles in a row at or above the low edge of the band in
  force at entry, for the metric that opened the mechanic.
- **Ceiling:** the volume step at which complaints move. One step below it is your working
  ceiling.

## Edge cases

- **The decline coincides with a season.** Compare year over year. Month-over-month comparison in
  a seasonal category gives you a false diagnosis every time the season turns.
- **The decline follows a list cleanup.** Absolute totals fall while rates rise, which is what
  removing the least responsive addresses does to the arithmetic. Read revenue per recipient and
  total channel revenue separately: a higher rate does not mean the cleanup cost nothing. Whether rates rose or fell, the pattern does not show whether the
  cleanup caused the fall: that stays open until a holdout settles it (`experiments-and-holdouts`).
- **One large segment explains the whole drop.** Fix the segment. Do not restructure the program
  around one cohort's behavior.
- **A platform migration or a change of measurement method sits inside the window.** The series
  does not compare across it. Build a new baseline and start the clock again. There is no honest
  diagnosis across that seam.
- **A promotional peak masks the decline.** Peak weeks flatter everything. Exclude them from the
  comparison, then check whether the program outside the peak has been decaying for cycles.
- **The channel falls because another channel took the same demand.** Total customer revenue
  stays flat while email's share drops. Read it on the person across channels, as
  `contact-orchestration` reads revenue per reachable person, not as a program failure, and it is the case where fixing email hardest does the most damage.
- **Sends were paused for a period.** Response after a gap does not compare to response during a
  steady rhythm. Treat the restart as a ramp, per `program-plan-and-cadence.md`.

## Failure modes

- **You ran the full sequence, two cycles passed, delivery and list are clean, and the metric has
  not recovered.** The cause sits outside the channel: the offer, the assortment, the price. You
  cannot repair the channel from inside it. Escalate, and say which of steps 1 to 5 you cleared,
  so the next owner does not repeat them.
- **Every step returns "not confirmed" and you have no holdout.** Your conclusions are not
  trustworthy. Without a control group, a flat metric during a market-wide decline looks
  identical to a program doing nothing. The one that answers this is a control drawn from the base
  and rotated, reading revenue per person assigned rather than attributed revenue, since there is
  nothing to attribute in a group that received nothing. Put it in place before you continue
  (`experiments-and-holdouts`).
- **The metric recovers only through cuts, and total channel revenue keeps falling.** You are
  holding rates at the cost of reach. Record the volume floor below which the channel stops
  contributing, and take the trade-off to whoever owns the channel's target instead of settling
  it alone.
- **You run this diagnosis every cycle.** You are managing the program by rescue. Stop
  diagnosing and rebuild the plan.
