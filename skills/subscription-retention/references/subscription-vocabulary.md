---
claim_type: definition
source: "internal synthesis"
source_type: internal
checked: 2026-09-15
---

# Vocabulary for subscription-retention

The terms all three mechanics assume. The last section lists the words this skill shares with its
neighbors, several of them under other meanings.

## What sets this work apart

Three properties set it apart from the rest of the library.

1. **The end arrives by the calendar, not by behavior.** `lapse-and-winback` defines a departure as an
   absence inside a window derived from the purchase interval. At term end, check for payment,
   decline, cancellation or pause. If the event is missing, check the reporting window and
   the source before assigning an outcome.
2. **A payment system, and sometimes an app store, stands between the program and the person.** The
   bank answers with a code, the card networks limit how often a declined charge may be retried, and the
   app store runs its own retries and grace period and only sends notifications. Part of the work is out
   of the program's hands; it reads the result.
3. **The law dictates the content and timing of notices and the form of the exit.** A notice before the
   charge, a cancel button beside any offer to stay, a cancellation available in the same medium as the
   signup. On the cancel screen a statute says what a button must look like and where it must stay.

## The units

**Term.** One billing period of one subscription: its start, its end date, its price, its length, and
what falls due at the end (a charge, a trial's conversion, a price change). The unit of the term mechanic.
The billing system writes its events; the program writes its notices.

**Recovery case.** A qualifying decline or a store report of a failed renewal opens the case.
Payment, the person's decision or confirmed exhaustion of retries closes it. Reconcile any
pending attempt before recording an outcome. Use the case as the unit of recovery. Record
when it opened, the decline class, the deadline set that day, the access history and the
message count.

**Exit request.** The person's expressed intent to stop, from whichever door: the cancel screen, a
message, the store, the bank, a dispute; or the store's request for consent to a higher price, without
which the subscription stops. The unit of the exit mechanic. It closes as kept, canceled or abandoned,
and a price consent can also close as ended on a price not accepted.

## The term

**Term class.** What the end of the term is: a trial converting to paid; a promotional price converting
to the full price; a term of one year or longer; a short term; a price or terms change scheduled. The
notice calendar follows from it.

**Notice calendar.** The notices a term owes and their deadlines, taken from the class and from the
regimes that apply: the pre-charge notice before a trial or promotional price ends, the notice before an
annual renewal, the notice of a price change, the annual reminder, the notice before a retention discount
ends and any statutory reminders. Record each required notice in the service register. Where UK
rules require a renewal cooling-off notice, keep it separate from the reminder. See
`legal-regimes.md` for the scope of each rule. The notice before
a resume after a pause is a row of the same register by the library's rule, since no law or network rule
opened here names it.

**Pre-charge notice.** The notice that a charge is coming: what renews, for how long, at what amount and
frequency, on which date, and how to cancel, with a link to the cancellation where the notice is
electronic. It carries no offer.

**Charge event timer.** The timer set on the end date: the billing system has to produce paid, declined,
canceled or paused inside the platform's collection window. A term past the window with no event is a
**"no event" term**, a silent object for `program-audit-and-ops`, and it is not "active".

**Term outcome.** One of: renewed on the date; renewed through recovery, on the recovery date; canceled
with an effective date; ended without decision; paused; ended on a price not accepted.

## The recovery case

**Decline.** The issuer's refusal of a charge, returned as a code. Read into one of five classes before
any retry or message: **hard** (the issuer will never approve; no retry; a new payment method is
needed), **soft** (the issuer cannot approve now; retries run), **stopped at the bank** (the person
blocked the recurring charge at their bank; on a term's first decline an exit request decided outside
the program, not a case; inside an open case, that case's close by decision), **authentication
required** (the person has to confirm on the same card; a retry does not help), **new card available**
(the network holds a replacement; the update comes before the person is asked).

**Retry.** A repeated charge request for the same term. The platforms count it as `attempt_count`;
this library keeps "attempt" for `lapse-and-winback`.

**Retry window.** The span in which retries may run. On a store it is the store's. On your own platform
it is bounded by the card network's ceiling, the platform's schedule and the term's length, so that the
next term's invoice does not fall inside an open case. It is not the access given without payment: that
is the grace.

**Deadline.** The end of the retry window, written into the case on the day it opens. Before it the
subscription is in recovery. On confirmed exhaustion without payment or a decision, the
deadline is the departure date. Flag unresolved status separately for reconciliation
(`failed-charge-recovery.md`, step 6).

**Account updater.** The card networks' service that replaces a stored card's details when the issuer
reissues the card. Runs before the person is asked; its success is the network's work, read beside the
control metric as a payment route.

**Access class.** What the person keeps at a stage of the case: **full** (the grace period), **restricted**
(read-only, export, no new work), **closed**. Each stage carries its class and the date it changes.

**Grace.** The stage of full access without payment while retries run. Apply the store's
actual rules and the contract. Cap discretionary grace at the term where you control it.
Stripe uses "grace period" loosely for a pause of payment collection; that use is
not this one.

**In recovery.** The state of a live subscription with an open recovery case; the platforms call it
`past_due` or "in billing retry". It has a ceiling, the deadline, and inside it the subscription counts
as live for every retention denominator. Read the count in recovery on the end date, by access class,
beside retention: a longer window raises retention by construction.

**Ended without decision.** Confirm exhaustion with no payment, pending attempt or
decision. Use the deadline as the departure date. A pending attempt requires reconciliation.

**Payment route.** How a case that paid got there: updated by the network; a retry with no message; the
card updated after message N; paid by hand.

## The exit request

**Source.** The door the request came through: screen, message, store, bank, dispute, price consent.
Each source has an owner of the stage and a script.

**Ownership class.** Who writes on a stage of the request: the program alone; the assignee working from
the program's script; the store alone, with the program reading. A stage with no class has no right to
send, and its silence is read as a miss.

**Reason.** The person's stated cause, chosen once from entries of the theme list `voice-of-customer`
keeps by identifier. A subscription needs at least: price; not using it; a missing feature; switching;
temporary; a bad experience; other or no answer.

**Alternative.** The one thing offered per reason before any offer: a cheaper plan on price; a pause on
temporary or not using it; nothing on the others. Neither lowers the price of a plan: the person pays the
list price of the plan they are on.

**Retention offer.** The one discount, made only on the reason "price" and only after the alternative
was declined. Its depth is `offer-design`'s. Its **window** per person is the offer's length plus one term
at full price; a second exit request inside the window gets no offer.

**Pause.** The subscription's pause: billing stops and, by platform, access stops, until a resume date.
A pause is a term: the resume is a charge with its timer and its notice. Not the pause of marketing
messages that `consent-and-preferences` records as an instruction.

**Effective date.** The date a cancellation takes effect: by default the end of the paid term, with
access kept until then and one button to restore. Check for an earlier end under a cooling-off
right or your policy. Determine any refund separately.

**Restore.** Reversing a cancellation before its effective date; the subscription continues as if never
canceled.

**Abandoned.** An exit request opened with no decision recorded: the screen closed mid-flow; a message
whose promised reply time passed with no closing entry. Not "kept".

**Kept.** An exit request closed by the person's recorded choice to stay: "keep my plan" pressed on a
screen where the cancel button stands on the same step, a pause with a date, a plan change, an accepted
offer, consent to a new price.

**Ended on a price not accepted.** The close of a price consent when the cycle ends without consent. The
store records refusal and silence as one outcome, so do not read the close as a decision.

**Exit decided outside the program.** A cancellation made in the store, a block placed at the bank, or a
dispute: decided before the program saw it, kept out of the control metric's denominator and read beside
it.

**Cooling-off.** A statutory right to cancel during an initial period or, under some regimes,
after a qualifying renewal. Check when the period starts and ends, including any extension.
Check payments received and the applicable rules before promising a refund or naming an amount.

**The store as payer.** For a subscription bought through Apple's or Google's store, the store holds the
payment method, runs the retries and the grace period, and reports by notification; the program reads,
sets the grace length in the store's console, and messages inside the product.

## Seams with neighbors

Seven seams get crossed by accident, so state them outright.

- **A person in a recovery case is not gone.** The state is "in recovery", it belongs to a live
  subscription, and it has a ceiling: the case's deadline, written on the day the case opens. Until that
  day the subscription is live for every retention denominator. A payment can close a case
  without a departure. Reconcile pending attempts before recording an end. The rule has a
  price. On every day of the window, a subscription that does not pay, and after the grace is not
  served, still counts as retained, so a longer window or hold raises retention by construction. Read
  the count of subscriptions in recovery on the end date, by access class, beside the retention line.
- **The renewal date splits by billing method, not by who pays.** A subscription charged to a card, a
  direct debit or an app store belongs here whether a person or a company pays. A contract billed by
  invoice and held by an account manager, including the collection of an unpaid invoice, is
  `b2b-retention`. The billing method assigns the charge and the contract assigns the decision. The one
  split term is a contract with an account manager that is paid by card: its term, its notices and its
  recovery case stay here, its decision point and renewal case are `b2b-retention`'s, and both registers
  carry the contract's identifier (`references/term-end-and-notices.md`, edge cases).
- **The trial is the neighbor's; the trial's first charge is ours.** `welcome-and-activation` owns the
  trial period and the conversion. The notice before the trial's first charge, and that charge's failure,
  open here: the recovery case gets the class "first charge", because the person entered the card for the
  trial and no charge has succeeded on it yet.
- **A notice carries no offer.** "Renew at a discount" inside a pre-charge notice makes the row marketing
  with the law, with the messaging platform's gatekeeper and with the consent record at the same time. The
  offer goes as its own message on its own basis.
- **The cancel screen is a consequence of the person's action, not a touch.** It sits outside the
  session budget of `in-product-messaging` and outside the cap of `contact-orchestration`; its content and
  order sit here.
- **One reason list.** The cancel screen asks the reason once, from the theme list that
  `voice-of-customer` versions and keeps by identifier, and keeps no list of its own. The
  post-cancellation survey goes only to people who gave no reason.
- **A retry is not an attempt.** `lapse-and-winback` uses "attempt" for its one finite try to bring a
  person back. A repeated charge is a retry, and the platforms' `attempt_count` is their field.

## Words shared with neighbors

- **attempt**: `lapse-and-winback`'s unit, its one finite try to bring a person back. Not used here; a
  repeated charge is a retry.
- **pause**: `consent-and-preferences` records a pause of marketing as an instruction, and
  `messaging-channels` uses the word for a platform's suspension of a template; here the pause is the
  subscription's. The marketing pause and this one live on the person's record as separate fields.
- **grace**: Apple's and Google's term for full access while retries run, used here in that sense. Stripe
  applies "grace period" to a pause of collection, and in `b2b-lifecycle` grace is the time after an event
  a customer promised, past which a step counts as missed. Neither is this.
- **deadline**: in `transactional-messaging`, the moment by which a row has to arrive; here, the end of a
  recovery case's retry window. A message of the case carries both: its own row deadline, and the case
  deadline it names.
- **kept**: `consent-and-preferences` reads a kept share of instructions that chose a preference over a
  withdrawal; here, an exit request closed by a choice to stay.
- **held / hold**: `contact-orchestration` and `messaging-channels` hold a send; here "account hold" is
  Google's name for the closed-access stage and is quoted as theirs.
- **churn**: `metric-definitions` owns the general forms. Here, distinguish a case that
  "ended without decision" from one closed by payment. Payment on the original attempt
  with uninterrupted service leaves the subscription live.
- **gone / lapsed**: `lapse-and-winback`; use the effective date of cancellation or the
  deadline after confirmed exhaustion. An unresolved payment does not establish departure.
- **service row, promise**: `transactional-messaging` registers the notices of the term and
  the messages of the case. Mark a row "required by law or by the network" only when a
  verified rule requires it. Record contractual duties and internal policy separately.
- **basis record, instruction**: `consent-and-preferences`; referenced only.
- **reason, theme**: `voice-of-customer`; the cancel reason is the same list, by identifier.
- **offer**: `offer-design` owns its content and depth; here its place and its window per person.
- **trial**: `welcome-and-activation` owns the period and the activation; here the trial is a term class
  and its first charge a case class.
- **renewal**: `b2b-retention` owns the renewal of a contract held by an account manager; here the renewal is
  the end of a term charged to a card, a debit or a store. The billing method assigns the charge and the
  contract assigns the decision: a contract with an account manager that is paid by card keeps its term and
  its recovery case here and its decision point and renewal case at the neighbor (the edge case "An
  organization paying by card" in `term-end-and-notices.md`).
- **contract term**: `b2b-retention`'s phrase, always two words, for the period a contract commits both
  parties to; invoices split it into billing periods. A term here is one billing period, and the two are
  not interchangeable.
- **cohort**: `crm-reporting`, by entry event; here the entry event is the subscription's start, and a
  term start moved by a recovery changes no cohort.
- **assignee**: `chat-and-bots`; the person who takes an exit request written in a conversation.
