---
claim_type: mechanic
source: "internal synthesis"
source_type: internal
checked: 2026-09-15
---

# The send: category, window, form, price, status

The unit here is **the send**: one message to one phone number from one origin, in one class. A
neighboring skill has already decided that the message goes and to whom: `transactional-messaging`
for a service line, `contact-orchestration` for a touch under the cap, `triggered-messages` for a step
of a cascade. This file decides what the gatekeeper will accept, in which regime, at what price, and
what it will say afterward.

## Entry conditions

A neighbor requested the send with its class. The person has a number on record and a basis for this
class in this channel (`consent-and-preferences`). The origin exists and its standing is read
(`references/origin-and-standing.md`).

## Exit conditions

Named for the send: the gatekeeper's category; the regime, window or template; the reachability
check; a template approved and not paused, with every substitution given a fallback; the segment
budget for a text; the expiry; the price before the send; the outcome to report to the cascade,
whether it comes from the provider or your own send log.

## Steps

**1. Map the class onto the gatekeeper's category.** A template is marketing, utility, for what the person's own
action set in motion, or authentication, for codes; a free-form reply inside a window carries no
template category. The class is the neighbors' word and the category the platform's, and the map is not free. Mixed content
is marketing: the platform's categorization page treats "an order update with a promo or a feedback
survey with promotional content" as marketing, and the carriers' principles say that "adding a
call-to-action (e.g., a coupon code to an informational text) may place the message in the promotional
category". Recheck platform category and legal purpose separately when adding promotional
content (`transactional-messaging`, `consent-and-preferences`). The platform also runs "a
recurring process to identify and update approved templates that should be of a different category",
with notice before the change; when a utility template becomes marketing, its price, its per-user
limit and its opt-in requirement change with it.

**2. Check the reply window at send time.** On WhatsApp, each user message opens or resets
the 24-hour customer service window. Check any qualifying call under Meta's separate calling
rules. Inside the window you can use a non-template message if the other checks pass. At
expiry use only an approved template of the right category. A business reply, an agent's
working hours and a pricing exemption do not extend the window. SMS has no such window. Check
the keyword table (`references/keywords-and-replies.md`). Marketing inside an open window still stands
on an opt-in for marketing: the platform's opt-in covers categories, and a reply that carries a
promotional block is a touch for `contact-orchestration`, as `chat-and-bots` already counts it.

**3. Check the basis, channel rules, and reachability before sending.** Check whether a valid
withdrawal in the person's `consent-and-preferences` record covers this send. If it does, stop the
send on the withdrawn basis, including any matching sends still in the queue. If it does not,
continue the checks only if the basis still holds and the channel rules allow the send.

For Twilio, verify consent for the sender and subject, including proof of prior express
written consent for promotions. Check sender identification and the initial opt-out wording
in `legal-regimes.md`. A registered origin, a phone number on an order or permission to email
does not authorize a promotional text. A request for an access code covers no promotion.

Log a send you stop for lack of a basis as not sent, with the reason. If the program already handed
the send to the channel layer and you stop it before submitting it to the provider, log the outcome
as **canceled for lack of a basis**. Keep the handoff in the log and count the person as addressed
if the send qualifies under `SKILL.md`. A stop before handoff adds no one to that population. Do not
mark the number unreachable or record a provider refusal, delivery failure, or missing receipt for
the cancellation.

Check reachability before requesting a send where the platform lets you. If the RCS capability check
returns a 404, skip RCS for this device. It does not select SMS. WhatsApp: where
your provider returns an error for a number with no account, record the number as unreachable in this
channel, with the date, and stop requesting it here until the person writes to you there or a new basis
for this channel is recorded. SMS: check that the number is mobile and has not appeared in a
deactivation file. Check the provider's block separately. Do not send on a blocked route or switch
origins to get around the block. Lifting a block does not establish a basis to send.

If the check rules out the number before handoff, skip the request on this channel. For marketing,
use the next permitted channel in `triggered-messages`' order, if there is one. For service, use
`transactional-messaging`'s `deadline-channel-and-failover.md`, steps 4 and 5. In particular, if
the screen promised a code by RCS, do not send it by SMS on a 404. At the original deadline, offer
a permitted alternative on screen if one exists; send there only if the person chooses it.
Read the pool kept out by the reachability check beside the control metric in `SKILL.md`. Keep stops
for lack of a basis out of that pool.

A message goes to one number of the person: the one the record marks as the number for this channel.
A person with two numbers is one person with two addresses, and a message sent to both is two sends
against one touch of `contact-orchestration`'s cap. A number with no link to a record is an anonymous
address, and for the cap it counts as a separate person.

**4. Run the template lifecycle ahead of the campaign.** Submit early; templates are reviewed on
creation and after every edit, and an edit to the text starts a new review. Give the template the
category its content earns: a mismatch is a rejection or a later recategorization. A new template's
quality is UNKNOWN until the platform has usage, feedback and engagement signals, so the first sends
with it are part of the ramp, not the campaign. Substitutions are resolved at send time and get no second chance, so every
substituted value has a fallback (`personalization` owns the fallback ladder). Buttons: quick replies, a link,
and, in every marketing template, an exit: a stop button or a "reply STOP" line. One template does one
job; the rule that a statement without a fact behind it gets cut applies to a template as it applies
to a subject line (`email-copy`).

**5. Budget the segments of a text.** One segment holds 160 characters in GSM-7 or 70 in UCS-2; a
concatenated message holds 153 or 67 per part, because each part carries a header; a single character
outside the GSM-7 set, an emoji, a curly quote, a letter outside the set, switches the whole message to
UCS-2; each part is billed as a message. Count segments on the final text after substitution, not on
the template: a long name or a long product title can add a part. Aim for one segment; a link on
your own domain, so that the name in the link matches the name in the registration and the person can
tell who is writing.

**6. Set the expiry from the content, never from the default.** On WhatsApp the default time-to-live
is 10 minutes for authentication templates (30 days for authentication templates created before
October 23, 2024) and 30 days for utility and marketing; you can set authentication to between 30
seconds and 15 minutes, utility to between 30 seconds and 12 hours, marketing to between 12 hours
and 30 days. A marketing template left at its default delivers an offer to a phone that comes back
online three weeks after the offer ended. If no delivered status arrives for a submitted WhatsApp
message before the expiry, assume it was dropped. A text has the provider's validity period, under
the same rule: the moment the content stops being true, as `push-notifications` sets it.

**7. Price the send before it leaves.** For SMS billed on submission, multiply the segment
price by the number of parts, including submitted texts that fail to arrive. For WhatsApp,
use Meta's rate card for the delivery date in the messaging account's time zone. Match the
recipient's country calling code, category and applicable volume tier. Reconcile estimates
with delivery status and the pricing record. Add any separate provider fees.

- Since October 1, 2026, an open customer service window alone does not make utility or service
  messages free. Check any free entry point first. For service messages, check the remaining
  monthly allowance for that business phone number. Do not apply it to utility templates.
- For an eligible click-to-WhatsApp ad in the Android or iOS app, a qualifying response during
  the customer service window starts a free entry point window at the response. It can last
  up to seven days. Verify that it is still open. Meta waives charges for marketing, utility,
  authentication and service messages there, including the qualifying reply. Meta Business
  Agent messages remain chargeable. Recheck format and permission separately. Recheck the
  applicable rate card for deliveries from January 1, 2027, in the account's time zone.
- A paused template is rejected without a Meta delivery charge. Hold dependent sends until the
  template is active and the audience, basis and expiry still pass.

A refusal with code 131049 means the
person has reached the marketing template limit the platform applies across all businesses: do not
retry for at least 24 hours, and hand the send to the cascade as held. The price decides where a
pitch whose only outside channel is a text shows first: inside the product for people who open the
product more often than the pitch's window lasts, and by text only for those who did not appear by its
cut-off (`in-product-messaging`).

**8. Hand the cascade a status it can act on.** The statuses a provider reports run queued, sending,
sent, delivered, undelivered, failed, and read; read exists only on RCS and WhatsApp with receipts on.
**Sent means the carrier accepted the message; it is not delivery.** Delivered means the carrier
confirmed it, and, where available, the handset did; receipts are not returned on every route. Give
the cascade outcomes from the provider and from your own send log:

| Class | Evidence | What the cascade does |
|---|---|---|
| reached | delivered, read | the message landed. For marketing, use the response condition in `triggered-messages`; for a service exception that requires action, use the checkpoint in `transactional-messaging`'s `deadline-channel-and-failover.md`, step 5 |
| failed | undelivered, failed; on WhatsApp, no delivered status for a submitted message before the time-to-live | use the next permitted channel in the order. For service, follow the failover and access rules in `transactional-messaging`'s `deadline-channel-and-failover.md`, step 5 |
| held | refused or never submitted for the state of your own channel: a paused template, the limit, code 131049 | for marketing, follow the order: the next permitted channel or the same one after the required wait (131049: at least 24 hours). For service, apply the deadline and access rules in step 3; do not retry before the channel allows it |
| canceled for lack of a basis | your log records this outcome after handoff to the channel layer and before submission to the provider | carry the logged reason with the outcome. Stop this send without a retry or technical failover. For a required service notice, pass the reason and original deadline to `transactional-messaging` to check for a permitted route without waiting for a provider event |
| no receipt | sent, on a route that returns no delivery receipts | delivery unknown. A marketing cascade uses its response condition. For service, a missing receipt alone triggers nothing; apply `transactional-messaging`'s `deadline-channel-and-failover.md`, step 5, for a confirmed failure or a required action still missing at its checkpoint |

A send still at sent on a route that returns receipts is not in a class yet: it waits for its receipt,
and the requester's deadline, not the validity period, sets the wait for a service failover decision.
Use `transactional-messaging`'s `deadline-channel-and-failover.md`, step 5, including its access exception. With
no deadline, the wait ends at the expiry, and the send counts as failed, as the platform tells you to
assume on WhatsApp.

A cascade condition of "did not open" does not exist for texts: nothing reports an open. On the
platforms that report read, a read receipt is a setting the person controls, so its absence is not a
fact about the person either.

**9. Pace the send.** WhatsApp counts unique recipients outside a window in a moving 24 hour period
against the portfolio's limit, and every number in the portfolio spends the same limit: pace marketing
so that the service lines' daily peak still fits under it (`references/origin-and-standing.md`, step 3). A carrier's throughput is a property of the origin type and your
provider states it. Send in the recipient's local time; the quiet hours belong to
`contact-orchestration`, together with the federal solicitation window it records.

## Thresholds and timings

| Quantity | Value | Where it comes from |
|---|---|---|
| Reply window | 24 hours from the latest qualifying user event; check the current status before sending | platform rule, Meta |
| Free entry point window | up to 7 days from the qualifying reply in step 7; separate from the 24-hour reply window | platform rule, Meta |
| Segment | 160 GSM-7 or 70 UCS-2; concatenated 153 or 67 per part; one character outside GSM-7 switches the whole message | platform rule, Twilio and Vonage |
| Concatenation ceiling | the provider's; Twilio states 1,600 GSM-7 or 700 UCS-2 characters | platform rule, Twilio |
| Default time-to-live, WhatsApp | authentication 10 minutes (30 days if created before October 23, 2024); utility and marketing 30 days | platform rule, Meta |
| Time-to-live ranges, WhatsApp | authentication 30 seconds to 15 minutes; utility 30 seconds to 12 hours; marketing 12 hours to 30 days | platform rule, Meta |
| Pricing, WhatsApp | per delivered message by category and market since July 1, 2025; check the October 1, 2026 changes in step 7 | platform rule, Meta |
| Service allowance | first 1,000 delivered service messages per business phone number each month from October 1, 2026; no rollover. Check for charges from the 1,001st and verify a payment method before relying on delivery beyond the allowance | platform rule, Meta |
| Per-user marketing limit | code 131049; no retry for at least 24 hours | platform rule, Meta |
| Expiry | the moment the content stops being true | yours |
| Segments per marketing text | counted on the final text; the aim is one | yours |

The platform rows are class 2 and carry their sources below. The last two are yours.

## Edge cases

- **The platform recategorized a template.** A utility template is now marketing: reprice it,
  the per-user limit applies, and the person needs an opt-in for marketing on record. The service line
  that used it is no longer a service line. Remove the promotional element and submit a new utility
  template; do not keep sending the old one to people with a service basis only.
- **The person replied, and a neighbor wants the answer to carry an offer.** Check the price
  under step 7. Marketing requires a marketing opt-in, and the reply with an offer is a touch
  under the cap.
- **An authentication code.** The default expiry is 10 minutes. The code does not fail over on its
  own: at its deadline the screen offers the other channel and the person chooses
  (`transactional-messaging`), and "sent" moves nothing.
- **A rich message with a text fallback.** If step 3 selects SMS in place of an RCS card or an MMS,
  use a text version written to fit the segment budget without the image or buttons. Do not truncate
  the rich version.

## Failure modes

**An emoji doubled the bill.** The sign: two or more segments per message on texts shorter than 160
characters. One character switched the encoding.

**"Sent" was read as delivered.** The sign: the cascade never moves to the next channel for people
whose texts were undelivered or dropped; on a route without receipts, the no-receipt share reads zero
because nobody defined the class.

**A dead offer three weeks late.** The sign: deliveries of a marketing template dated after the
offer's end. The time-to-live was left at its 30 day default.

**A recategorized template that nobody noticed.** The sign: the price of a service template became a
marketing price; refusals with code 131049 on a service line; a person with a service basis only
receiving what the platform now calls marketing.

**Sources for the platform rules in this file, opened 2026-09-15 unless noted.**

- Meta, WhatsApp Business Platform, Pricing, Customer service window, Free entry point window, Free tier of monthly service messages and Effective October 1, 2026, opened 2026-12-28: https://developers.facebook.com/docs/whatsapp/pricing
- Meta, Template categorization (mixed content, recategorization with notice):
  https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-categorization
- Meta, Template fundamentals (review on creation and after editing, statuses):
  https://developers.facebook.com/docs/whatsapp/message-templates/guidelines
- Meta, Template quality rating (UNKNOWN on a new template):
  https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-quality
- Meta, Template pausing (attempts rejected and not charged):
  https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-pausing
- Meta, Per-user marketing template message limits (code 131049, 24 hours, sends inside a window do
  not count):
  https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/marketing-templates/per-user-limits
- Meta, Time-to-live (defaults, ranges, "assume the message was dropped"):
  https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/time-to-live
- Meta, WhatsApp Business Platform, Messaging limits (moving 24 hour period, unique recipients, one
  limit per portfolio shared by its numbers):
  https://developers.facebook.com/docs/whatsapp/messaging-limits
- Twilio, What is the SMS character limit (160 and 70, 153 and 67, the encoding switch, billing per
  segment, 1,600 and 700): https://www.twilio.com/docs/glossary/what-sms-character-limit
- Vonage, SMS concatenation and encoding (160 and 70, the header, all characters in UCS-2, billed per
  part): https://developer.vonage.com/en/messaging/sms/guides/concatenation-and-encoding
- Twilio, Message resource (status values; "sent" as carrier acceptance; receipts "where
  available"): https://www.twilio.com/docs/messaging/api/message-resource
- Google, RCS for Business, How it works (capability check, 404, fallback to SMS):
  https://developers.google.com/business-communications/rcs-business-messaging/guides/get-started/how-it-works
- CTIA, Messaging Principles and Best Practices, May 2023, Exhibit II (a coupon code in an
  informational text):
  https://api.ctia.org/wp-content/uploads/2023/05/230523-CTIA-Messaging-Principles-and-Best-Practices-FINAL.pdf
