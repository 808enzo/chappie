---
claim_type: definition
source: "internal synthesis"
source_type: internal
checked: 2026-09-12
---

# Legal regimes: the envelope, quoted and dated

`SKILL.md` names the regimes and what this skill leaves to you. This file states each rule, ends it with
the people it does not bind, and lists every source it rests on at the end. This is not legal advice.

## The rules

- **United States.** Header information in From, To, Reply-To and the routing must be accurate, the
  subject line must reflect the content, the commercial nature of the message must be disclosed
  clearly and conspicuously, and the message must carry a valid physical postal address. The
  message must explain how to opt out; the opt-out mechanism must be able to process requests for
  at least thirty days after the message goes out, and an opt-out is honored within ten business
  days from receipt. Hiring somebody to run your email does not move the legal responsibility onto them. The
  CAN-SPAM Act sets all of this.
  **Who this does not bind:** the narrow categories of transactional and relationship message,
  which sit outside most of the requirements.
- **United Kingdom.** You must not disguise or hide your identity in a marketing message, and you
  must give a valid contact address for opting out. PECR regulations 22 and 23 apply both rules to
  individual and corporate subscribers, and whether the message was asked for makes no difference.
  **Who this does not bind:** these are not the consent rules. Whether you may send at all, and to
  whom, is a separate question that belongs to `consent-and-preferences`.
- **Google, for personal Gmail accounts.** Every sender needs SPF or DKIM, valid forward and
  reverse DNS records, TLS, messages formatted to RFC 5322, and spam rates in Postmaster Tools
  below 0.30%. The FAQ counts "close to 5,000 messages or more" to personal Gmail accounts in
  24 hours across one primary domain, including its subdomains. Its example includes exactly
  5,000. A slightly lower count does not establish an exemption. Once assigned, bulk status
  persists even if volume falls. A bulk sender also needs SPF and DKIM and
  DMARC with a policy of at least none, the From domain aligned with either the SPF or the DKIM
  domain, one-click unsubscribe on marketing and subscribed messages and a visible link in
  the body. The FAQ excludes transactional messages from the one-click requirement. Google
  recommends honoring requests within 48 hours and can withhold delivery support if you miss
  that window. Aim below 0.10% spam and avoid reaching 0.30%.
  **Who this does not bind:** this is a platform rule enforced by a company, not a statute, and it
  covers mail to personal Gmail accounts.
- **Yahoo.** Every sender needs SPF or DKIM, valid forward and reverse DNS, compliance with RFC
  5321 and RFC 5322, and a spam rate below 0.3%. A bulk sender needs SPF and DKIM, a DMARC policy
  of at least none that passes, From alignment with SPF or DKIM, a list-unsubscribe header
  supporting one click, a visible unsubscribe link in the body, and unsubscribes honored within two
  days. Yahoo computes the spam rate on mail delivered to the inbox, which is not how your own
  system computes it.
  **Who this does not bind:** a platform rule, and Yahoo publishes no volume figure defining a bulk
  sender.
- **Microsoft, for consumer Outlook.com domains.** The Postmaster announcement effective
  May 5, 2025 says "over 5,000 emails per day". Microsoft Support says "5,000 or more" for
  the same domain in `5322.From` across Microsoft consumer services and gives no time window
  there. At exactly 5,000 apply the full checks as a precaution. Check prior sender status
  before relying on a lower count. Verify that SPF and DKIM both pass, that the domain
  publishes DMARC and that DMARC passes through alignment with at least one of them.
  `550 5.7.515` is a possible rejection for insufficient authentication. Check the message
  headers before changing DNS.
  **Who this does not bind:** a platform rule, scoped to the consumer domains Outlook.com, Hotmail
  and Live.
- **One-click unsubscribe, RFC 8058.** The mechanism is a `List-Unsubscribe-Post:
  List-Unsubscribe=One-Click` header alongside a `List-Unsubscribe` header carrying an HTTPS
  address, both covered by the DKIM signature. The address must carry enough information for the
  unsubscribe to complete automatically, and the recipient is asked for no further confirmation.
  **Who this does not bind:** the specification describes a mechanism and imposes no obligation. It
  is the platform rules above that make it mandatory.
- **Public blocklists.** These are private organizations, and their operators publish their own
  removal rules. For the IP list, only the network or hosting company responsible for the address
  can request removal, so an ordinary sender goes through their provider. For the domain list, most
  listings expire on their own once the behavior stops, and a removal is requested through the
  operator's own checker; an approved request is processed within minutes, though local systems can
  lag up to a day. No listing removal ever costs money, and an offer to remove one for a fee is a
  fraud.
  **Who this does not bind:** a blocklist decision is not a legal finding, and nothing obliges a
  mailbox provider to use any particular list.

## Where the law and the platforms disagree

**Apply the earliest applicable deadline.** Suppress immediately, including queued mail.
The US commercial email rule allows ten business days from receipt. Yahoo requires bulk senders
to honor unsubscribes within two days. Google recommends 48 hours. A weekly refresh can miss
both providers' windows. Verify the last update in every sending system.

## Sources

**Sources, each opened 2026-09-12 unless its line gives another date.**

- FTC, *CAN-SPAM Act: A Compliance Guide for Business*:
  https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business
- ICO, *How do we comply with the PECR electronic mail marketing rules?* (regulations 22 and 23):
  https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guidance-on-direct-marketing-using-electronic-mail/how-do-we-comply-with-the-pecr-electronic-mail-marketing-rules/
- US House of Representatives, 15 USC 7704(a)(3) and (4), opened 2026-12-28: https://uscode.house.gov/us/usc/t15/s7704/
- Google, *Email sender guidelines*, authentication and unsubscribe, opened 2026-12-28: https://support.google.com/a/answer/81126?hl=en
- Google, *Email sender guidelines FAQ*, bulk status, spam and opt-out timing, opened 2026-12-28: https://support.google.com/a/answer/14229414?hl=en
- Google, *Postmaster Tools dashboards*: https://support.google.com/a/answer/14668346
- Yahoo, *Sender Requirements and Recommendations*, bulk senders, opened 2026-12-28: https://senders.yahooinc.com/best-practices/
- Microsoft Support, *Fix NDR error 550 5.7.515 in Outlook.com*, high volume sender definition and authentication, opened 2026-12-28: https://support.microsoft.com/outlook/fix-ndr-error-550-5-7-515-in-outlook-com
- Microsoft, Outlook Postmaster, *Requirements for High-Volume Senders*, opened 2026-12-28:
  https://sendersupport.olc.protection.outlook.com/pm/policies.aspx
- IETF, RFC 8058, *Signaling One-Click Functionality for List Email Headers*:
  https://www.rfc-editor.org/rfc/rfc8058.txt
- IETF, RFC 7208, *Sender Policy Framework (SPF) for Authorizing Use of Domains in Email, Version 1*,
  sections 4.6.2 to 4.6.4, evaluation and DNS lookup limits, opened 2026-12-28: https://www.rfc-editor.org/rfc/rfc7208.txt
- Spamhaus, *Spamhaus Blocklist (SBL)*, listing removal:
  https://www.spamhaus.org/blocklists/spamhaus-blocklist/
- Spamhaus, *Domain Blocklist (DBL)*, removal:
  https://www.spamhaus.org/blocklists/domain-blocklist/
