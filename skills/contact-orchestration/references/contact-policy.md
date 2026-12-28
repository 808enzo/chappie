---
claim_type: mechanic
source: "internal synthesis"
checked: 2026-09-05
---

# The policy: classes, precedence, the cap, quiet hours

The policy is the written rule: how much one person may receive, in what order messages yield to
each other, when they may not arrive at all, and what is exempt. It is short. Deriving the cap is
the part that takes the time, because the number has to come out of your own base.

## Entry conditions

For a numerical proposal, check that every sending system contributes to a complete load
window in `contact-load-inventory.md`. Otherwise return that inventory, current restrictions
and the next review. Do not infer a total cap from a promise in one channel.

## Exit conditions

A written policy that names: the cap per person per period in total and by channel, the message
classes and their precedence, quiet hours, what is exempt from the cap and where the exemption
ends, the owner of the policy, and how an exception is granted.

## Steps

**1. Sort messages into classes.** Precedence runs top to bottom:

1. **Service.** A direct consequence of the person's own action, which they are waiting for: order
   confirmation, delivery status, a login code. Exempt from the cap. Verify purpose,
   route and deadline separately.
2. **Mandatory notice.** What you are obliged to tell them by contract or by law: points about to
   expire, terms changing, a product recall. Verify the obligation and its deadline.
   Count the notice toward load and the cap. The cap cannot block a required notice.
   Use a permitted route and let lower classes yield. Escalate if no route qualifies.
3. **Perishable and personal.** Available to this person and only now: a slot for tomorrow, the
   last item in their size, a price drop on what sits in their cart.
4. **Automated flow.** A reaction to an event. It has a shelf life, but a longer one.
5. **Campaign.** Addressed to many, and it will run again.

The rule underneath the order: **whatever perishes faster and is addressed more precisely wins.**
Not business importance, which sorts everything into the top tier within one meeting. A recurring
promotion yields to a personal occasion because the person will hear about the promotion next time
around. A reminder about the item someone viewed outranks a roundup of the category they browsed,
because the signal is more specific.

**2. Derive the cap from your own data.** Do not adopt someone else's number: whoever
measured it did so on another category, another purchase frequency and another base composition.

- Take the load distribution from the inventory.
- For each load bucket, read reachability loss and revenue per person over the window, both under
  their own denominators: people addressed for the loss, every person in the bucket for the
  revenue.
- Compare relative changes in loss rate and revenue per person across adjacent buckets.
  Flag a possible knee where loss starts growing faster. If the preceding value is zero
  or either estimate is missing, report that comparison as undefined. A pattern across
  buckets cannot tell you what changing the cap will do.
- **Propose the 90th percentile as a starting point** for the relevant channel or total,
  using deliveries that count under step 1. Count people at the boundary and strictly
  above it separately. If nobody exceeds it, keep the current policy and show the tie.
  Reducing a limit of one by one would stop marketing. Treat that as a separate decision.
  Do not substitute a percentage cut. Check promises and stricter limits before any test.
- **Plan the comparison before changing a limit.** Define the eligible population using
  the prior full window. For a test of the tail, include only people strictly above the
  proposed boundary. For a wider test, specify who qualifies, including how to handle
  ties. Assign people at random to the current policy or the candidate before exposure.
  Keep early opt-outs, held sends and nonrecipients in their original groups. Record the
  prior settings, owner, dates, acceptable loss of reach and revenue, required improvement
  and rollback rule. If any decision is missing, return the plan without changing the cap.
  Review all assigned people over the same full observation period, including delayed
  opt-outs. Compare revenue per person reachable at assignment and losses per assigned
  person. Alongside them show the usual loss rates per addressed person, held counts
  and reach. Restore the previous policy if an agreed limit is breached, subject to current
  restrictions. Adopt only if the agreed test passes. Otherwise keep the prior policy.
  Do not generalize a tail result to the whole base. Test each further step separately.
- **Check engagement tiers.** A tier belongs to a channel: `email-program` computes email's, and
  someone dormant in email can be active on push. So the email cap follows email's tier, and the
  total cap needs a tier on the person, which no neighbor holds: compute it by the same rule, from
  recency of response in any channel, and keep someone whose history is shorter than one window on
  the base cap until the window passes.

**3. Set a separate cap per channel.** An expensive, intrusive channel gets a tighter ceiling than
a cheap, mild one. The total cap survives alongside it: three messages in three channels is three
messages, not one in each.

**4. Set quiet hours.** In the recipient's local time, not yours. Exclude the night for every channel
that puts a sound on a device. Apply the window by class. A service message the person can act on now (a
login code, access, an exception whose deadline falls inside the night) and a mandatory notice whose
deadline falls inside the night go at once only on a permitted route. Escalate any blocked
obligation. The service rows are in `transactional-messaging`'s
register. Everything else waits for morning, and a perishable message whose shelf life ends before
morning is dropped rather than held (`collisions-and-enforcement.md`, step 2). For US phone
contacts verify the recipient's local time, the federal definition, state coverage,
do-not-call rules and channel restrictions separately in `legal-regimes.md`. Use the
intersection of applicable windows and your own policy. Hold marketing if the time zone,
scope or permission is unknown. To set your own quiet hours, compare activity by local
time for the same channel and audience over complete planning cycles. Keep the existing
restriction until the owner agrees on a window within the applicable limits.

**5. Name what is exempt, and where the exemption ends.** Exempt what the person is waiting for as
a consequence of their own action. The boundary: the moment a promotional block goes into a
service message, that message stops being a service message in several legal regimes, and it comes
back under both consent and the cap. This is the most common way a policy gets bypassed, and it is
never malicious. It reads as "the email is going out anyway, let us add a banner."

**6. Name the owner and the exception route.** The policy has one owner who can tell a requester
no. Grant an exception (peak season, a program launch, a clearance) for a fixed term with its price
named in advance: how far the cap rises, until what date, and which number you read
afterward.

## Thresholds and timings

- First candidate: the 90th percentile of load that counts toward the cap. Test a step
  down of one message per period only under step 2.
- The window for checking a cap change runs no shorter than the median interpurchase interval.
- Policy review: once per planning cycle, and on signal.
- Night window: apply step 4 and the rules for the specific channel, purpose and market.
  Check technical limits separately (`collisions-and-enforcement.md`).
- Exclude new subscribers from mass sends while the welcome series runs. Otherwise the regular
  program lands on top of the series, and people can leave before they know the company.
- The 90th percentile, the one-message step and the planning cycle for review are starting points we
  chose, not values read out of anyone's data. Keep them until your own history contradicts them,
  then write down what replaced them and why.

## Edge cases

- **The time zone is unknown.** Check the person's stated zone or a verified location
  that maps to one zone on the send date. A country spanning several zones is insufficient.
  Hold marketing until the zone is clear and recheck step 4 before sending. Drop expired
  messages. Escalate a required notice if the deadline is at risk.
- **The person chose their own frequency.** Their choice outranks the cap when it is lower, and
  does not lift the cap when it is higher. Collecting that preference belongs to
  `consent-and-preferences`.
- **The person paused marketing until a date.** Read the pause as a cap of zero on the marketing
  classes (perishable and personal, automated flow, campaign) until the end date. Messages it stops
  are dropped, not deferred, so the person resumes into the normal cadence rather than into a
  backlog. Check service and mandatory notices separately under step 1. `consent-and-preferences` writes the
  pause.
- **Peak season.** Raise the cap in advance, for a named term, and let it fall back automatically.
  Suspending the cap for the season removes the policy instead of making an exception to it.
- **A small base.** If the percentile is unstable, retain existing constraints, report
  the complete counts and set a review with the owner after the next full window.
- **A transactional spike.** Someone placed five orders today and will get fifteen service
  messages, which is correct. Service messages stay outside the cap, but keep them in the timing
  chart: count all earlier touches before adding a campaign.
- **B2B.** Run a cap on the person and a second cap on the account. The cap on the person is checked here,
  first; the value of the account cap and the rule over it, one sequence per account with the salesperson's
  touches in the same queue, are `b2b-lifecycle`'s before the deal and `b2b-retention`'s after it, in the
  same form. Look for the account cadence of a customer in `b2b-retention`: `b2b-lifecycle` stops its
  sequences at the win.
- **Switching the cap on.** Prior deliveries can fill the new allowance on day one.
  Simulate holds on marketing separately from service and required notices. Keep the
  history required by existing limits and promises. Agree on the transition for the
  experimental cap and read the held share per stream across the first window.

## Failure modes

- **The policy lives inside one channel.** Every system respects its own ceiling and the sum
  respects nothing. The symptom: add up sends per person across systems for one period, and the
  total sits above the stated cap.
- **A precedence table where everything is top priority.** The symptom: the policy suppressed
  nothing all quarter. A rule that forbids nothing is not a rule.
- **The cap was set once.** The base ages, the set of flows changes, and the threshold expires
  quietly.
- **The cap is written in campaigns.** "No more than two sends a week" says nothing about a
  person: two campaigns plus four flows is six messages.

## Worked example (made-up numbers)

This section runs step 2 for the email cap of one engagement tier, and every number in this worked
example is made up. The same run repeats for each tier, each channel and the total cap, on its own
load and its own loss.

**Input schema.** One row per load bucket, built from the contact log over the load window and the
outcomes over the observation period.

| Field | Type | What it holds | Where it comes from |
|---|---|---|---|
| `load` | count | emails one person received that count toward the cap in the 30-day window | the contact log, delivered state and class |
| `people` | count | messaged people in the tier with that load, all of them addressed in email | the contact log, joined to the tier `email-program` computes |
| `lost` | count | of those, people who lost email in the observation period, one loss per person | the contact log and the platform's unsubscribes, complaints and hard bounces |
| `loss_rate` | percent, two decimals | `lost` over `people` | computed per bucket |
| `revenue_per_person` | multiple, two decimals | revenue in the observation period over `people`, divided by the tier's average order value | the order export, joined on the customer key |

**Data.** In this worked example the tier is email's active tier, the load window is 2026-08-01 to
2026-08-30, and the observation period runs 45 days from 2026-08-01, longer than the median
interpurchase interval of 38 days.

| `load` | `people` | `lost` | `loss_rate` | `revenue_per_person` |
|---|---|---|---|---|
| 1 | 3,000 | 12 | 0.40% | 0.30 |
| 2 | 4,200 | 18 | 0.43% | 0.47 |
| 3 | 5,400 | 24 | 0.44% | 0.62 |
| 4 | 6,600 | 31 | 0.47% | 0.75 |
| 5 | 7,800 | 39 | 0.50% | 0.87 |
| 6 | 8,400 | 44 | 0.52% | 0.97 |
| 7 | 7,200 | 40 | 0.56% | 1.05 |
| 8 | 5,400 | 35 | 0.65% | 1.06 |
| 9 | 4,200 | 32 | 0.76% | 1.06 |
| 10 | 3,000 | 27 | 0.90% | 1.06 |
| 11 | 1,800 | 20 | 1.11% | 1.06 |
| 12 | 1,200 | 16 | 1.33% | 1.05 |
| 13 or more | 1,800 | 31 | 1.72% | 1.03 |

**Steps on the worked example:**

1. People with at least one counted email in the tier: 60,000. Report people with no
   counted deliveries separately. Include failed attempts when computing channel loss.
2. The knee. Up to 7, revenue per person grows faster than the loss rate: from 6 to 7 revenue gains
   8.2% and loss 6.1% (computed on the counts), each against the bucket before. From 8 on, revenue
   per person stays flat, between 1.03 and 1.06 times the average order value, while the loss rate
   keeps rising, from 0.65% to 1.72%. The knee is at 8.
3. The 90th percentile: the cumulative count reaches 52,200 people at load 9, 87.0%, and 55,200 at
   load 10, 92.0%. The first candidate is 10 emails per 30 days.
4. Count above the candidate: loads 11, 12 and 13 or more hold 4,800 people, 8.0%
   of the people in the table. The 3,000 exactly on 10 are outside this tail.

**What it returns in this worked example:** email, active tier, first candidate 10 per 30
days from the 90th percentile, 4,800 above it, possible knee at 8. Check current eligibility
before assigning anyone. The table alone cannot justify a change. Compare the candidate
with the current policy under step 2. A later test of 9 needs its own prior window,
assignment and review.

**When the data is too little.** Less than one full load window in the contact log is too little:
the 30-day window is the starting point under Thresholds and timings in `contact-load-inventory.md`.
Return no numerical cap. Use the first review in `contact-load-inventory.md`: list the
streams, systems, dates covered, existing limits and promises, gaps, sources, owners and
next checks. Count from the first reliable day in the contact log. In this worked
example, a log that starts on 2026-09-01 gives the first load window on 2026-09-30; read the knee
once the observation period closes on 2026-10-15.
