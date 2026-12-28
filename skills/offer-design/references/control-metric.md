---
claim_type: definition
source: "internal synthesis"
source_type: internal
checked: 2026-09-07
---

# Control metric: what realized depth leaves out, and what to read beside it

`SKILL.md` defines realized depth: the benefit actually given over the pre-benefit value of the orders
that carried it, read per offer and only on those orders. It says why this is the number the three
mechanics move, and what to answer when someone asks what is normal. This file holds what the metric
leaves out (a promise that did not apply, and the outcome every redemption attempt gets) and the two
numbers to read beside it.

## A promise that did not apply

**Record every redemption attempt.** Open a record when someone enters a code or when a holder
places an order within the redemption window. For a shared code, count only code entries. Link
the entry, any retries and the resulting order to the same attempt for that offer and checkout.

Show open attempts separately. If a price, benefit or code balance is in dispute, hold payment
and refer it to the offer owner. For a discrepancy found after payment, reopen the same record.
Keep it open until the owner confirms the remedy. Otherwise close it on checkout, a final
refusal or confirmed abandonment. Record one outcome: applied in full,
reduced under a disclosed cap, or not applied. For the last outcome, record why: a limit, expiry,
an unmet condition, an exclusion, lack of stock, a failed carrier, a lower eligible price,
a tie with the code retained or abandonment. Record any other reason in its own words.
Distinguish abandonment from refusal. Closing an attempt does not cancel a promise.

For each offer, divide attempts closed without the benefit by all closed attempts that started
in the reporting period. Break the numerator down by reason. If none have closed, the share is
undefined. Mark it provisional while attempts remain open and update the original period as
they close. Only orders that received this benefit enter its realized depth.

## Read beside it

Read two more numbers beside it and promote neither. **The share of orders carrying a benefit** is
the ballast measure: rising while revenue per order sits still is the signature of price
anchoring, and the skill's slowest failure. **Incremental share**, how many of those orders would
not have happened without the benefit, belongs to `experiments-and-holdouts` and cannot be
computed at all without an exclusion test. Requiring that test is this skill's obligation;
designing it is not.
