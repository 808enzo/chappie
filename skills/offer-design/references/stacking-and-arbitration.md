---
claim_type: mechanic
source: "internal synthesis"
checked: 2026-09-07
---

# When several offers land on one order

Offers are designed one at a time and redeemed all at once. A person who qualifies for a seasonal
promotion, a personal offer, and a loyalty accrual meets all three at checkout, and something has
to decide what applies, in what order, and where it stops.

That something is arbitration, and the unit it works on is **the order**. Not the person and not
the message: the frequency cap in `contact-orchestration` counts a person over a period, and this
counts one order at the moment it is placed. Skipping the decision does not avoid it: it delegates
it to whichever system happens to run first.

## Entry conditions

More than one offer is live at the same time, and at least one person can qualify for several.

## Exit conditions

Relations between groups of offers; the order in which forms apply; a floor on total benefit; and
the whole thing written down so that a new offer joins an existing group instead of starting a new
rule.

## Steps

**1. Build the register of live offers.** Public and personal, yours and external, running inside
your system and outside it. This is not the register of mechanics that `scenario-map` keeps: a row
there lives for quarters and describes a mechanic, a row here lives for days and describes one
promise that is currently redeemable.

**2. Create groups and set relations on groups, not on individual offers.** Offers reach dozens;
groups stay in single figures. A relation set once for a group survives every new offer added to
it, and adding an offer becomes filing rather than rule-writing. Three relations are enough:
compatible, incompatible, and one outranks the other.

**3. Recover the terms the customer received.** Keep the version, eligibility conditions, price
base, exclusions, redemption window and any promise to combine benefits. Check them against the
current basket and live prices, whichever offer started first. A group rule cannot undo a promise
already issued.

Honor any explicit promise to combine benefits in the stated order. For example, apply an extra
discount on the sale price to that price. Otherwise compare the final prices the customer
qualifies for and give them the lowest one. A personal code alone
does not authorize stacking. If terms conflict or you cannot verify them, pause before charging
the customer or consuming the code. Give the offer owner the terms, basket and competing prices
to resolve the conflict.

**4. Fix the order in which forms apply.** An accrual is computed **after** a price reduction.
Otherwise points are earned on a price nobody paid, and the cost of the obligation is higher than
the one you designed by exactly the depth of the discount. This is the one ordering rule that is
not a preference: it follows from what the two forms are computed on.

**5. Check the floor on the whole order.** Set a cap on total benefit or a minimum margin before
launch. Reduce a second benefit to the remaining allowance only if the disclosed terms permit it.
For example, a reduction may leave less room for a points payment under a stated combined cap.
If the floor conflicts with a promised price or combination, hold the transaction for the offer
owner before payment. Do not silently charge more, drop the benefit or consume the code.
See `issuing-and-honoring.md` for settling the promise.

**6. Compare like with like.** To find the lowest price, calculate the amount
due on this basket under each eligible option. A fixed amount and a percentage can change places
as the basket changes. Recheck thresholds, exclusions and the floor for each option. If the
prices tie, follow the tie rule the customer received. If either option is allowed, use the
sale and keep the code available. If you cannot establish which options are allowed, pause
before payment and ask the offer owner. Check the checkout record and the code balance:

- If the code applied, record its actual contribution, even when the sale price was identical.
- Record a tie with the code retained only if the code did not apply and remains available
  under its original terms.
- If the records disagree or the code disappeared without a benefit, keep the attempt open.
  Before payment, stop the charge and refer the discrepancy to the offer owner. Resume only
  after verifying the price, the benefit and the code balance. If you discover the problem
  after payment, reopen the original attempt, refer it immediately and reconcile the charge
  and the code with the holder. Close the record only after the owner confirms the remedy.

Record a lower eligible price only if the code still qualifies and the alternative costs less.
If the revised basket falls below the threshold, record the unmet condition instead.
Save the chosen price and the outcome for each offer.

**7. Match the wording of the promise to the order of application.** Two benefits applied in
sequence do not add up, and a person reads a sum. A message that promised the sum, and a checkout
that applied the sequence, produce a complaint about honesty while the arbitration is working
exactly as designed. Check the wording against the order of application before the send;
`email-copy` writes the sentence, and this is the constraint it needs.

**8. Recheck at checkout.** Honor any price guarantee you gave at issue. Recalculate the
eligible options if the basket or a price changes before payment. Verify the terms and the
amount due at the till, including when it runs offline. If the till cannot do that, follow the
hold in step 3. Keep the attempt open during a hold or dispute. Update that same record when
the customer checks out or abandons the order. Resolve any discrepancy in step 6 before
closing the record. See `control-metric.md` for how to count retries.

What separates arbitration from the frequency cap in `contact-orchestration` is the unit, not the
moment: one counts a person over a period, the other counts one order. The moments differ because
the units do. Keep track of which of the two carries the split: the unit is a property of the
problem, the moment is a decision you are making here.

## Thresholds and timings

| Quantity | How it is derived |
|---|---|
| Margin floor per order | from the order's costs and required margin; check the combined benefit and route conflicts before payment (step 5) |
| Cap on total benefit | a share of order value, set against the same margin |
| Moment of computation | checkout, except an offer quoted to the person as a final figure, which is computed at send and held |
| Number of relations needed | three: compatible, incompatible, outranks |

## Edge cases

- **An offer that lives outside your system.** Two unlike things get filed here, and they take
  opposite fixes. A benefit computed by somebody else, such as cashback on a payment method, an
  affiliate network, or a rebate service, is invisible to arbitration and always will be; the only
  lever is limiting issuance (`issuing-and-honoring.md`, step 3). A promotion of your own that is
  applied somewhere you do not control at that moment, such as a till running without a
  connection, is a different case: you know it exists, you can put it in a group, and the fix is
  to make current terms and the price comparison available offline or hold the order. Record both in the
  register as their own rows, so that nobody spends a week looking for the cause of a margin gap
  in rules that had nothing to do with it.
- **A return on an order that carried several benefits.** What goes back to the person and what
  goes back to the fund is a decision made once and written down; left undecided, it gets made by
  whoever is on the phone, differently each time.
- **There are only three offers.** Write the rule anyway. The fourth arrives next week, and a rule
  derived after the fact has to be checked against all three that preceded it.
- **A threshold inside a stack.** Whether the minimum order value is measured before or after
  somebody else's reduction is a decision, not a detail: it decides whether the order qualifies
  for the second offer at all. Both answers are defensible; only one of them is what your system
  currently does, and it is worth finding out which.

## Failure modes

- **Stacking below the floor.** The signature is direct: orders exist with a margin below the
  floor. It means the floor is either absent or set on a group rather than on the order, which is
  the common version: a cap per promotion caps nothing when three promotions apply.
- **The personal offer is devalued.** Check attempts closed for a lower eligible price and
  those closed for a tie with the code retained separately. Compare the amount charged with
  the eligible prices and any promised combination. Investigate any shortfall even if the
  code applied. Stop issuing redundant offers and resolve existing claims under the terms
  each holder received.
