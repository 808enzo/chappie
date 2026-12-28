---
claim_type: definition
source: "internal synthesis"
source_type: internal
checked: 2026-09-15
---

# Legal regimes: the rules a notice, a retry and an exit rest on, quoted from their sources

`SKILL.md` names the regimes and what this skill leaves to you. This file quotes each rule in its primary
source's words and names who falls outside it. See Sources for the date of each rule.
This is not legal advice.

## The rules

- **United States, federal: ROSCA, 15 U.S.C. § 8403.** It is unlawful "to charge or attempt to charge any
  consumer for any goods or services sold in a transaction effected on the Internet through a negative
  option feature" unless the seller "provides text that clearly and conspicuously discloses all material
  terms of the transaction before obtaining the consumer's billing information", "obtains a consumer's
  express informed consent before charging", and "provides simple mechanisms for a consumer to stop
  recurring charges". The FTC's amended Negative Option Rule of 2024 was vacated: the Commission's own
  notice records that "On July 8, 2025, shortly before businesses would need to comply with all parts of
  the Rule, the United States Court of Appeals for the Eighth Circuit vacated the amended Rule", and on
  March 11, 2026 the FTC opened an advance notice of proposed rulemaking on amendments to its "Rule
  Concerning the Use of Prenotification Negative Option Plans" (16 CFR part 425). On the day these pages
  were opened, the federal law for online subscriptions was ROSCA and section 5 of the FTC Act; the 1973
  rule covers prenotification plans.
  **Who this does not bind:** transactions not effected on the Internet; the content of "simple
  mechanisms" is set by FTC practice, not by the statute's text; state law is a separate layer, and a
  new federal rule may follow the 2026 rulemaking, so open the FTC's page again before you build.
- **California: Business and Professions Code §§ 17600 to 17606, as amended by AB 2863.** Before
  the charge: the offer terms "in a clear and conspicuous manner", the consumer's "express affirmative
  consent", an acknowledgment "capable of being retained by the consumer", verification of consent kept
  "for at least three years, or one year after the contract is terminated, whichever period is longer".
  Notices: for a free gift or trial "lasting for more than 31 days" or a promotional price that applied
  "more than 31 days", a notice "at least 3 days before and at most 21 days before the expiration" of that
  period; for an initial term "of one year or longer", a notice "at least 15 days and not more than 45
  days before" the renewal; the notice states that the service "will automatically renew unless the
  consumer cancels", the length of the renewal period, "the amount or range of costs", "one or more
  methods by which a consumer can cancel", and, if electronic, "a link that directs the consumer to the
  cancellation process". A fee change: "no less than 7 days and no more than 30 days before the fee change
  takes effect". An annual reminder under an annual agreement, "in the same medium that resulted in the
  activation", disclosing the product, "the frequency and amount of charges" and "the means to cancel".
  The exit: a business that lets a consumer accept online "shall allow a consumer to terminate the
  automatic renewal or continuous service exclusively online, at will, and without engaging any further
  steps that obstruct or delay"; a discount or retention benefit is "not considered an obstruction or
  delay, provided that the consumer remains able to cancel", which online means the business
  "simultaneously displays a prominently located and continuously and proximately displayed direct link
  or button entitled 'click to cancel,' or words to that effect"; by telephone the business "first clearly
  and conspicuously informs the consumer that they may complete the cancellation process at any time by
  stating that they want to 'cancel'"; a voicemail is answered "within one business day"; cancellation
  is available "in the same medium that the consumer used in the transaction". Section 17601(b): the
  amendments "shall only apply to a contract entered into, amended, or extended under this article on or
  after July 1, 2025."
  **Who this does not bind:** the article speaks of "a consumer in this state", and "consumer" means an
  individual acquiring goods or services "for personal, family, or household purposes": people outside
  California and business customers are outside it. Other states have automatic renewal laws of their
  own, not surveyed here.
- **Card networks: Visa, two rules.** The subscription merchant policy (article AI09067, effective
  April 18, 2020) requires, at enrollment, "an electronic copy (i.e., email or SMS / text, if agreed with
  the cardholder) of the terms and conditions of the subscription service", "even if no amount was due at
  the time", carrying confirmation of the subscription, the start date, the goods, "ongoing transaction
  amount and billing frequency / date" and a "link or other simple mechanism to enable the cardholder to
  easily cancel"; "an electronic reminder notification (i.e., email or SMS / text) a link to online
  cancellation at least seven (7) days before initiating a recurring transaction if" a trial or
  promotional period "has expired" or "the nature of the recurring agreement has changed (for example, the
  price or billing period)"; and "an easy way to cancel the subscription or payment method online,
  regardless of how the cardholder initially interacted with the merchant", with ease "similar to
  'unsubscribing' from an email distribution list". The resubmission rule (article AI10325, effective
  April 17, 2021): when a "Category 1 (Issuer will never approve) decline code is used, the merchant is
  not permitted to reattempt the transaction"; Category 2, "Issuer cannot approve at this time", allows
  merchants "to reattempt up to 15 times in 30 days"; after response code 14, "Merchants must not
  reattempt any transaction using the same account number".
  **Who this does not bind:** other networks, which have rules of their own; a network rule reaches you
  through your acquirer's agreement, not as a statute, and the full Visa Core Rules were not opened.
- **Card networks: Mastercard, read through one acquirer's developer documentation.** J.P. Morgan
  Payments lists the merchant advice codes: code 03 "Do not try again. Obtain another type of payment from
  consumer."; code 21 "Do not try again. Issuer has blocked recurring payment transaction"; codes 24 to 30
  "Retry after 1 hour", "Retry after 24 hours", "Retry after 2 days", "Retry after 4 days", "Retry after 6
  days", "Retry after 8 days", "Retry after 10 days".
  **Who this does not bind:** this is an acquirer's rendering, not Mastercard's text, which did not open;
  Mastercard's own reattempt ceiling and its fees come from your acquirer.
- **Germany: BGB § 309 no. 9 and § 312k** (German text; the rendering below is our own, so nothing in
  it is a quotation except the German labels). Under § 309 no. 9, in a contract for the regular delivery
  of goods or the regular provision of services, standard terms are void if they bind the customer to an
  initial term longer than two years, to a tacit extension of a fixed length (an extension is allowed only
  for an indefinite period with a right to terminate at any time on at most one month's notice), or to a
  notice period longer than one month before the end of the initial term. Under § 312k, a consumer
  contract concluded through a website that creates a continuing obligation against payment has to be
  terminable through a cancellation button labeled with nothing other than "Verträge hier kündigen" (cancel
  contracts here) or an equally unambiguous wording, leading directly to a confirmation page with fields
  for the kind of termination, the consumer's identification, the contract, the date on which the
  termination is to take effect and an address for the confirmation, and a confirmation button labeled
  "jetzt kündigen" (cancel now); the buttons and the page have to be permanently available and directly
  and easily reachable; the trader confirms the content, the date and time of receipt and the end date at
  once, electronically, in text form; where the buttons and the page are missing, the consumer may
  terminate at any time without a notice period.
  **Who this does not bind:** consumers outside Germany; contracts whose termination the law subjects to
  a form stricter than text form; financial services; business customers, whom § 312k does not address.
  The European directive behind the member-state text (Directive 2011/83/EU, amended by Directive (EU)
  2023/2673 with a withdrawal function) did not open on the day these pages were checked and is left to
  you.
- **United Kingdom: Digital Markets, Competition and Consumers Act 2024 (DMCC), Part 4 Chapter 2.**
  The remaining provisions and Schedules 22 and 23 "come into force on 1st January 2027"
  (SI 2026/1365, reg. 2). Section 275(3): "This Chapter does not apply in relation to contracts
  entered into before section 254 comes into force." A new charge alone does not establish a
  new contract. Check the original terms, any replacement and the order date under s. 280(2)(f).
  Check for a close UK connection even if the contract names foreign law (s. 275). Under
  ss. 254, 255 and 280, verify the trader and consumer, the automatic payment obligations
  for recurring or continuing supply or after a free or discounted period, and the right to
  end the contract. Check when that right applies and any penalty under s. 254(4). Check
  Schedule 22 as amended by SI 2026/1275, regs. 38 to 40. Check s. 279 before applying Parts
  2 and 3 of the Consumer Contracts Regulations 2013 to the same subscription.

  **Reminders.** Count payments the consumer could avoid by ending the contract. Under
  s. 258, start the first six months the day after contract entry. Select the "last (or only)
  renewal payment" for which liability arises in that period, or the first after it if there
  is none inside it. Check s. 273(2) and reg. 37 before accepting a term that imposes liability
  before renewal. For an initial concession under s. 254(3), start instead with the first
  renewal payment. If the contract fixes an initial rate from the start of supply through a
  specified day, automatically renews at least once at that rate during that period and
  automatically renews at a higher rate after it, use the first renewal "at a rate higher
  than the original rate" (reg. 33). Start each subsequent six months the day after liability
  arises for the payment that required the last reminder. A missed notice does not reset the clock.

  Under s. 259 use the period in the key pre-contract information. Allow reasonable time to
  decide and act before the last day to avoid liability. Give the information in Schedule 23
  Part 3 together and more prominently than other information, in writing on a durable medium
  (reg. 34). Make the purpose clear. Include the required payment amounts and comparisons,
  dates, further commitments and steps, contacts and deadline for ending the contract.
  Add an earlier reminder at a reasonable time if the next renewal liability falls after
  the 12 months starting the day **before** liability for this renewal, or there is no further
  renewal payment and the contract runs beyond those 12 months (s. 259(6) to (8)).
  If a qualifying contract loses its excluded status, apply s. 275(4) to (8): use the
  ordinary schedule from the change of status, give the specified information as soon as
  reasonably practicable and before the end of 12 months from that day, use the reminder
  period stated there and do not open an initial cooling-off period.

  **Cooling off.** Check ss. 264 to 266 and SI 2026/1275 Part 2 for exceptions, extensions
  and refunds. The initial period starts on entry. Count 14 days from the day after entry,
  or, for goods, the day after receipt of the complete first supply. A renewal period starts
  on the day liability arises for the first renewal after a concession or for a renewal that
  meets the 12-month test above (s. 265). It normally ends at the end of the 14th day after
  that day. Give the renewal cooling-off notice "separately from the giving of any other
  information" on the first day or as soon as reasonably practicable after it. Use a written
  durable medium. State that the contract continues, the right and its dates, how to cancel,
  when the right can lapse, refunds, deductions and return obligations, including costs where
  required (s. 266, reg. 36). Check regs. 5 and 6 before denying a late request if information
  or a notice was missing. A valid s. 264 cancellation takes effect when the consumer gives
  notice. Charge no penalty. Determine any refund separately.

  **Ending the contract.** Under s. 260 and reg. 32 let the consumer exercise the right
  "at any time", by a clear statement or a straightforward route without unnecessary steps.
  For an online contract provide an online exit with instructions the consumer can find.
  Under s. 261 and reg. 35 acknowledge cancellation or termination prominently in writing
  on a durable medium, state the effective date and refund any overpayment. Unless regulations
  specify a different deadline, give the notice within "24 hours" of online notification or
  within "3 working days" starting the day after other notification. Keep proof of timing.
  Check s. 272 for electronic notices and timely dispatch by the consumer before relying
  on the date a support agent saw the request.
  **Who this does not bind:** contracts made before January 1, 2027, business purchases
  outside the consumer definition, excluded contracts while excluded, and arrangements
  outside s. 254. Check other applicable rights and terms in each case.
- **Platforms: Apple, Google Play, Stripe, Chargebee, Paddle.** Grace periods, retry windows,
  subscription statuses, pauses, access after cancellation, price-change consent, automatic emails: each
  number in `references/` carries its page and the day it was opened.
  **Who this does not bind:** any other platform, and any of these after a release later than the page's
  date. It is product behavior, not a norm.

## Sources

**Sources, opened 2026-09-15 unless noted.**

- California Business and Professions Code § 17601 (definitions; subdivision (b) on the July 1, 2025
  applicability) and § 17602 (the article's duties):
  https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=BPC&sectionNum=17601. and
  https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=BPC&sectionNum=17602.
- 15 U.S.C. § 8403, Restore Online Shoppers' Confidence Act (Legal Information Institute):
  https://www.law.cornell.edu/uscode/text/15/8403
- Federal Trade Commission, Negative Option Rule (rule page):
  https://www.ftc.gov/legal-library/browse/rules/negative-option-rule
- Federal Trade Commission, Rule Concerning the Use of Prenotification Negative Option Plans, advance
  notice of proposed rulemaking (16 CFR part 425; the vacatur of July 8, 2025 in its background):
  https://www.ftc.gov/system/files/ftc_gov/pdf/p064202negativeoptionruleanprm.pdf
- Visa, Updated Policy for Subscription Merchants Offering Free Trials or Introductory Promotions,
  article AI09067 (June 20, 2019; effective April 18, 2020):
  https://usa.visa.com/dam/VCOM/global/support-legal/documents/subscription-merchants-visa-public.pdf
- Visa, Updates to Rules for Declined Transaction Resubmission and Use of Authorization Response Codes,
  article AI10325 (September 3, 2020; effective April 17, 2021):
  https://usa.visa.com/dam/VCOM/global/support-legal/documents/updates-to-rules-for-declined-transaction-resubmission-and-use-of-authorization-response-codes.pdf
- J.P. Morgan Payments Developer Portal, Authorization retry logic (Visa categories; Mastercard merchant
  advice codes):
  https://developer.payments.jpmorgan.com/docs/commerce/online-payments/capabilities/online-payments/payment-methods/cards/authorization
- Bürgerliches Gesetzbuch § 309 (no. 9) and § 312k: https://www.gesetze-im-internet.de/bgb/__309.html and
  https://www.gesetze-im-internet.de/bgb/__312k.html
- UK Parliament, Digital Markets, Competition and Consumers Act 2024, Part 4 Chapter 2, ss. 253 to 281, opened 2026-12-28: https://www.legislation.gov.uk/ukpga/2024/13/part/4/chapter/2/data.xht
- UK Parliament, DMCC Schedule 22, excluded contracts, opened 2026-12-28: https://www.legislation.gov.uk/ukpga/2024/13/schedule/22/data.xht
- UK Parliament, DMCC Schedule 23, Parts 1 and 3, opened 2026-12-28: https://www.legislation.gov.uk/ukpga/2024/13/schedule/23/data.xht
- UK Secretary of State, SI 2026/1365, reg. 2, commencement, opened 2026-12-28: https://www.legislation.gov.uk/uksi/2026/1365/made/data.xht
- UK Secretary of State, Consumer Subscription Contracts (Cancellation and Information) Regulations 2026, SI 2026/1275, regs. 1 and 2, Part 2 and regs. 32 to 40, opened 2026-12-28: https://www.legislation.gov.uk/uksi/2026/1275/made/data.xht
- Apple, App Store Connect Help, Enable Billing Grace Period for auto-renewable subscriptions:
  https://developer.apple.com/help/app-store-connect/manage-subscriptions/enable-billing-grace-period-for-auto-renewable-subscriptions
- Apple, StoreKit, Reducing involuntary subscriber churn (billing retry up to 60 days, grace period
  behavior, expiration intent):
  https://developer.apple.com/documentation/storekit/reducing-involuntary-subscriber-churn
- Apple, App Store Connect Help, Manage pricing for auto-renewable subscriptions (price increase consent
  and notice):
  https://developer.apple.com/help/app-store-connect/manage-subscriptions/manage-pricing-for-auto-renewable-subscriptions
- Google Play Billing, Subscriptions: https://developer.android.com/google/play/billing/subscriptions
- Google Play Billing, Subscription lifecycle (grace period, account hold, cancellations, recovery,
  pause and restore), opened 2026-12-28:
  https://developer.android.com/google/play/billing/lifecycle/subscriptions
- Stripe, Automate payment retries (Smart Retries, hard decline codes, custom schedules, the end of the
  window): https://docs.stripe.com/billing/revenue-recovery/smart-retries
- Stripe, How subscriptions work (statuses): https://docs.stripe.com/billing/subscriptions/overview
- Stripe, Automate customer emails (failed payment, trial ending, renewal, expiring card, the hosted
  link): https://docs.stripe.com/billing/revenue-recovery/customer-emails
- Stripe, How cards work (automatic card updates):
  https://docs.stripe.com/payments/cards/overview
- Stripe, Pause payment collection: https://docs.stripe.com/billing/subscriptions/pause-payment
- Stripe, Configure the customer portal (cancellation, reasons, retention coupons):
  https://docs.stripe.com/customer-management/configure-portal
- Chargebee, Dunning: https://www.chargebee.com/docs/2.0/dunning.html
- Chargebee, Pause subscription: https://www.chargebee.com/docs/2.0/pause-subscription.html
- Paddle, Retain, Cancellation flows: https://developer.paddle.com/concepts/retain/cancellation-flows-surveys/
