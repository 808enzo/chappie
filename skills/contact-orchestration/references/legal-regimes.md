---
claim_type: definition
source: "internal synthesis"
source_type: internal
checked: 2026-09-16
---

# Legal regimes: consent, exemptions and delivery windows, stated and dated

`SKILL.md` names the baseline this skill assumes and the rules, and says which skill owns consent
capture. This file states each rule, names who a rule does not bind where it has an exemption, and
lists every source with its date at the end. This is not legal advice.

## The rules

- **EU.** Marketing email needs prior consent. The exemption for your own customers is narrow and
  carries its own conditions: you took the address in the course of a sale, you market your own similar
  goods, and you give a free and simple way to refuse both at collection and in every message after it.
  The directive runs through national law, so the shape of that exemption is not the same in every
  member state. **Who this does not bind:** a message that is not direct marketing; service and
  transactional mail stands on its own footing.
- **UK.** A separate regime, and it turns on the type of subscriber. An individual needs consent or the
  soft opt-in, and the soft opt-in carries five conditions that all have to hold: you collected the
  address yourself, you collected it during a sale or negotiations for one, you market your own similar
  goods, you offered the refusal at the point of collection, and you offer it in every message after
  that. Browsing a catalog is not a negotiation, and a refusal placed only in the order confirmation
  does not close the last two conditions. **Who this does not bind:** a corporate subscriber, for the
  consent rule only: you may send them unsolicited marketing email with neither consent nor the soft
  opt-in. Not for the rest of the regime. The ICO asks you not to hide your identity in messages to
  either type of subscriber, to give a valid contact address for opting out, and to comply with a
  corporate subscriber's opt-out request; a named work address is also personal data, and the person's
  right to object stands where PECR asks for no consent (`b2b-lifecycle` holds the quotes).
- **Frequency policy.** Honor the promise made when you collected the address. A weekly
  digest does not authorize daily campaigns or messages in a different channel. Check
  local requirements and any stricter preference separately.
- **United States, email.** Commercial email runs on an opt-out model: honor the unsubscribe within the
  statutory window and carry a physical postal address. **Who this does not bind:** a message whose
  primary purpose is one of the five narrow categories of transactional and relationship message, which
  sit outside most of those requirements, and a message with neither commercial nor transactional
  content. Membership and a subscription are not on their own among the five: those categories cover
  notice about such a relationship rather than marketing to somebody who holds one. Primary purpose is
  read from the subject line and from what opens the body, so a service message with a promotional block
  can turn commercial on either.
- **United States, phone.** For covered residential telephone solicitation, check the
  federal window of 8:00 to 21:00 local time under 47 CFR § 64.1200(c)(1). Check (e) for
  wireless numbers and (f) for definitions. Verify the scope of any prior express
  permission or established business relationship before relying on an exclusion.
  Check do-not-call obligations, technology, purpose and state law independently.
  Florida § 501.616(6) bars covered commercial telephone solicitation calls "before
  8 a.m. or after 8 p.m. local time in the called person’s time zone". Check the separate
  limit on calls about the same subject and the identification requirements in (6) and (7).
  In a made-up example where both windows apply, a call at 20:30 is too late.
  **Who this does not bind:** these phone windows do not set email or push hours.
  A federal exclusion does not establish a state exclusion. Verify state definitions
  and exceptions before applying a call rule to a text. Time alone never authorizes contact.
- **Canada.** Check the basis for the particular commercial electronic message, any
  withdrawal and the underlying event and dates with `consent-and-preferences`. An
  inquiry, purchase and written contract have different tests. Verify identification,
  unsubscribe requirements and evidence before scheduling. A cap cannot extend consent.
  **Who this does not bind:** a time limit tied to one implied basis does not set the
  duration of express consent or establish whether an exemption applies.
- **Everywhere.** A service message with a promotional block added to it can stop counting as a service
  message, which costs it both the consent exemption and the exemption from the cap. Settle that before
  the banner goes in, not after the complaint.

## Sources

**Sources, with the date each was last opened.**

- FTC, *CAN-SPAM Act: A Compliance Guide for Business*, opened 2026-09-16:
  https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business
- FCC, 47 CFR § 64.1200, restriction at (c)(1) and definition at (f), opened 2026-09-16:
  https://www.ecfr.gov/current/title-47/chapter-I/subchapter-B/part-64/subpart-L/section-64.1200
- Florida Senate, Florida Statutes § 501.616(6) and (7), opened 2026-12-28:
  https://www.flsenate.gov/Laws/Statutes/2026/501.616
- CRTC, *Guidance on Implied Consent*, opened 2026-09-07: https://crtc.gc.ca/eng/com500/guide.htm
- Directive 2002/58/EC as amended in 2009, article 13, opened 2026-09-07:
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02002L0058-20091219
- ICO, *Guidance on direct marketing using electronic mail*, opened 2026-09-16:
  https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guidance-on-direct-marketing-using-electronic-mail/how-do-we-comply-with-the-pecr-electronic-mail-marketing-rules/
