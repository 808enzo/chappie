# Changelog

This file records every release of Chappie. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and version numbers follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

All 35 skills share one version number. No skill has a version of its own.

## How the version number changes

- **Major.** A skill is renamed, merged or removed. Anything that calls it by its old name stops
  working, starting with commands such as `/chappie:deliverability`.
- **Minor.** A new skill, a new file in `references/`, or a new mechanic inside an existing skill.
- **Patch.** A correction inside a skill: a legal or channel rule updated to match its current
  source, or a step rewritten to read more clearly.

## [1.5.0] - 2026-12-30

This release updates 19 skills. All 35 keep their names and descriptions. The commands
and installation steps are unchanged.

### Added

Six skills now tell your agent how to prepare a first plan or record when you have little
or no history. Each lists the checks to make before you act.

- `email-program`: map sends, deliveries and responses before setting a cadence. Keep prefetched
  opens separate from human responses and allow time for late responses.
- `push-notifications`: list endpoints by person. Losing one device can leave a customer
  reachable on another.
- `contact-orchestration`: count prior messages across channels before testing a lower cap.
  Check who falls exactly on the limit and which notices still have to go out.
- `subscription-retention`: start with one subscription term or a blank template. For each
  gap, record who will check which source and when. Check notice deadlines now. Verify
  payment and access before retrying a charge or changing access.
- `b2b-retention`: track the owner, notice deadline and signature for each contract, even
  when several contracts on one account expire together.
- `crm-program-design`: agree on the business decision, unit, metric and owner. When two
  proposals serve the goal equally well, compare when you can first read a reliable result.

### Fixed

- `welcome-and-activation` checks the gap between the last welcome and the first regular
  message. It distinguishes a drop in frequency from an increase in the time between sends.
- `email-program` counts each person once per cycle and each delivered copy separately.
  `metric-definitions` explains when the two revenue measures can move in opposite directions.
- `loyalty-program-design` calculates rebates from each tier's eligible sales or margin
  and counts each benefit once. To check a sales rebate at a single rate, multiply average
  eligible sales per member by the member count and the rate.
- `offer-design` compares eligible checkout prices against the terms you promised. If the
  prices tie, check whether the customer used the code or can still redeem it.
  `program-audit-and-ops` separates faulty issuance from valid claims and disputed attempts.
- `metric-definitions`, `email-program` and `program-audit-and-ops` distinguish a single
  flag from a confirmed signal. Check for shared months in seasonal comparisons, missing
  observations and changes in the denominator before quoting a false alarm rate.
- `email-design` accounts for the share of messages in each email client and checks tracking
  before attributing a drop in clicks to rendering or placement.
- `subscription-retention` checks which charge attempts a failure rate covers before
  estimating case volume. Verify that a decline qualifies before opening a case.
  Retries stay with the original payment. `b2b-retention` counts contract renewals
  separately from recovery cases for individual installments.
- `metric-definitions` and `subscription-retention` keep overdue payments with an unknown
  outcome separate from confirmed departures. If the original payment settles without a
  break in service, correct the original period and record no churn or reactivation.
- `program-audit-and-ops` checks amendment dates and renewal rights against the signed
  terms. An agreed separate end date needs no correction. Keep independent renewal
  decisions separate even when the dates match. If the terms are missing, flag the gap
  and ask the account manager to retrieve them. Leave the dates and rights unchanged
  until you verify them. Escalate any notice at risk immediately.

### Changed

- `list-building` checks inactivity cutoffs against late returns and rechecks opt-outs and
  holdouts before a queued message leaves. `voice-of-customer` separates invitation coverage
  from response rate and distinguishes survey policy from public review rules.
- `consent-and-preferences`, `transactional-messaging` and `email-program` separate permission,
  sender identification and unsubscribe requirements. The changes cover requested quotes
  in Canada, withdrawal dates, blocked notices and California privacy thresholds.
- `deliverability` checks bulk sender requirements by provider, SPF by sending path and
  alignment with the visible sender. `messaging-channels` separates WhatsApp reply windows,
  charges and sending limits. `chat-and-bots` rechecks permission when a delayed reply is due
  and assigns the next check if support still cannot answer.
- `subscription-retention` checks when a UK consumer contract began before applying renewal
  and cancellation rules. It distinguishes legal and network requirements from contractual
  promises and internal reminders. `b2b-retention` checks the scope and date of EU cloud
  switching charges and keeps required transition service separate from renewal.
- The README explains which thresholds your team needs to choose. The lapse example shows
  how to compare cutoffs before you settle on one.

## [1.4.0] - 2026-12-18

The handoff between skills now fires only when your request asks for a part another skill owns,
every neighbor table sends one question to one neighbor, and eight descriptions name the words you
would type. No skill is renamed, so commands such as `/chappie:deliverability` keep working.

### Changed

- The handoff block in all 35 skills asks for a narrower trigger. A skill hands part of a question
  to a neighbor only when the request itself asks for that part and the skill's own part cannot
  answer it. When the skill answers the request itself, it adds no handoff and points to no
  neighbor. The handoff form has three lines: the `Installed:` line is gone, and a skill no longer
  gives the command that installs a missing neighbor. It says which skill is missing and leaves
  that part unanswered.
- Neighbor tables in all 35 skills: 591 rows, against 584 before. Fifteen rows that passed no
  routing, confusion or hub test were cut, 22 were reworded (10 in the wording a hub takes
  everywhere, 12 narrowed to what the skill actually hands over), and 18 rows naming several
  skills became 40 rows of one question each.
- Descriptions of eight skills, to name the symptoms in the words users type:
  `program-audit-and-ops` (which incident goes first, a send gone out late or twice, another
  person's name in a message), `voice-of-customer` (reading answers into themes, objections in
  replies), `onsite-capture` (keyboard focus, contacts that never buy), `experiments-and-holdouts`
  (what alpha, beta, confidence and power each mean), `email-design` (a clipped long message),
  `triggered-messages` (a published cart rate that beats yours), `martech-stack` (a CDP segment),
  `lapse-and-winback` (churned, a failed renewal charge).
- `messaging-channels`: the platform figures in `references/messaging-vocabulary.md` now point to
  the Sources block in `references/legal-regimes.md`, where the page and date of each one stand.
- Four skills have tighter wording where a sentence repeated itself:
  `consent-and-preferences`, `push-notifications`, `b2b-retention` and `transactional-messaging`.
  No step, threshold or timing changed.
- README and `AGENTS.md`: what was checked about installation, which files sit outside `skills/`,
  and how to validate the plugin manifest. `claude plugin validate` is run without `--strict`,
  because `--strict` fails on the known `CLAUDE.md` warning at the plugin root (Claude Code
  2.1.334, 2026-12-16).

### Fixed

- `onsite-capture`: the worked example says in its first sentence that its numbers are made up.
- `consent-and-preferences` and `push-notifications`: a sentence whose shortened wording lost the
  noun it pointed at now names it.

## [1.3.0] - 2026-11-24

### Changed

- `lapse-and-winback`: Compare purchase-gap cutoffs using your own repeat buyers' history. For each cutoff, see who would enter today's review list and whether there is time for a win-back attempt before cleanup. If your team has not chosen a rule, keep the cutoff open and revisit the options when more purchase gaps close.
- `crm-reporting`: Compare seasonal change with earlier changes measured the same way. If you have too few prior ratios, report the values and the change without calling it unusual. The spread of raw monthly values cannot stand in for that history.
- `push-notifications`: For an existing audience, distinguish a lost device from a person losing push or losing every channel. Measure push loss among people you tried to reach by push, and total loss among people you tried to reach by any channel. Leave unchecked channels unknown. The metric for new installs still uses the original install cohort.

## [1.2.1] - 2026-11-22

### Fixed

- Updated `consent-and-preferences` and `messaging-channels` for the US FCC rule on revoking
  consent to covered calls and texts (FCC 26-67, effective November 25, 2026). A valid opt-out in
  response to advertising or telemarketing covers all such calls and texts from that caller. An
  opt-out in response to an informational message can be narrower. The skills explain how to check
  the request's scope and method and when the caller may send a confirmation text.
- `subscription-retention` and `transactional-messaging` keep the original deadline for a required
  notice when the planned channel is no longer permitted. Check quiet hours and delivery time on
  each permitted route. Tell the owner as soon as no route can meet the deadline, and report an
  actual miss separately. After an outage, keep each notice still owed to its own recipient.
- `messaging-channels` counts delivery in the week of channel handoff, including when the receipt
  arrives the following week. If a device cannot receive a promised RCS access code, the screen
  offers a permitted alternative at the deadline instead of sending the code by SMS automatically.
- `program-audit-and-ops` counts each notice due once, even if a copy went out on another channel.
  A period with no expected sends has no send rate. A notice that was due but never sent on an
  available, permitted route still counts as missed.

## [1.2.0] - 2026-10-26

This release gives the measurement skills one rule for telling a real change from noise in your own
periods, and corrects two seams: section 6(6) of Canada's anti-spam law (CASL), and a form
submitted with an address already in your base. No skill is renamed, so commands such as
`/chappie:deliverability` keep working.

### Added

- A signal rule for reading a metric against its own baseline, in `metric-definitions`. The band
  runs from the lowest to the highest of your completed periods. A period inside it is noise, one
  period outside it is a flag to check, and two periods in a row beyond the same edge are a signal.
  The skill gives the false-alarm rate of a flag and of a signal as formulas of the number of
  periods in the band, so the agent computes the rate for your own history instead of quoting one.
  The rule also covers seasonal metrics, read as a ratio to the same period of the previous season;
  long periods, where the band takes the longest run you hold; what to publish before the eighth
  period; and how long a band holds after a signal. It is step 7 of
  `references/the-metric-set.md`, and the worked example at the end of that file now runs it.
- `email-program`, `program-audit-and-ops` and `crm-reporting` read change by the same rule:
  `email-program` enters its decline diagnosis on a signal, `program-audit-and-ops` reads value
  alerts with it, and `crm-reporting` reads cohorts at equal age with it.

### Changed

- `email-program` anchors the band of a fall that is already under way, runs the first three steps
  of the decline diagnosis before a band exists, freezes volume when more reach did not lift
  revenue, rebuilds the band on schedule, and leaves the question of whether a list cleanup caused
  a fall to a holdout.
- `program-audit-and-ops` leaves out of the band every period a failure window touches, even in
  part, closes an explained flag only on its criterion, and closes a signal with no fault behind it
  as accepted.
- An upgrade, extra seats or more volume on a subscription with no contract and no account manager
  is now outside this library in `welcome-and-activation`, `subscription-retention`,
  `b2b-retention`, `triggered-messages` and `in-product-messaging`. `b2b-retention` takes expansion
  only where an account manager holds a contract, and `b2b-lifecycle` and `lapse-and-winback` hand
  it over on the same terms. Before, the question went from skill to skill and came back with no
  owner.
- [README.md](README.md) says where every threshold, timing and rate in a skill comes from, how to
  give the agent your platform's data with the least personal data, and that laws and platform
  rules can change after the date a skill opened them, with the form to report a change.
- The 200K advice in [README.md](README.md#with-npx-skills-for-any-agent) no longer suggests
  installing fewer skills, since that did not bring the descriptions back. It gives the setting's
  size in tokens and asks you to leave `skillListingMaxDescChars` at its default.
- [AGENTS.md](AGENTS.md) classes a number by asking, in order, where it comes from, and asks you to
  find every quotation you add in the text the site itself returns.
- `scripts/validate` also warns on a missing newline at the end of a file, a relative link or a
  `references/` path that leads to no file, a dash outside a quotation, and a quantity written in
  words where a step needs a threshold, a window or a count.

### Fixed

- `consent-and-preferences` no longer groups CASL section 6(6) with the messages that
  section 6 leaves out altogether. Section 6(6) removes only the consent requirement: the message
  still sets out the unsubscribe mechanism, and both periods of section 11(2) and (3) bind it.
  `references/legal-regimes.md` quotes sections 6(5), 6(6), 6(7.1) and 6(8).
- When a form arrives with an address already in your base, `consent-and-preferences` and
  `list-building` widen, fill or overwrite nothing on the record until a confirmation click from
  that address. A withdrawal the form carries applies at once.

## [1.1.1] - 2026-10-12

This release corrects two skills against their sources and makes the README and ROADMAP promise only
what has been checked. No skill is renamed and no mechanic is added.

### Fixed

- `email-program` now gives Canada's unsubscribe deadlines instead of saying they differ from the
  United States: act on the request without delay and within ten business days at most, and keep
  the unsubscribe mechanism valid for at least sixty days after the send. `references/legal-regimes.md`
  quotes CASL sections 11(2) and 11(3) and says which messages the two periods do not bind.
- `deliverability` cites RFC 7208, section 4.6.4, for the limit of ten DNS lookups and counts them
  across the whole SPF check, including the lookups inside nested `include:` records.
- [README.md](README.md#install) says which agents have been checked and which are compatible by
  format only, and adds what Gemini CLI, Codex, Windsurf and Kiro CLI do differently.
- The Claude app instructions name the right settings menu for Team and Enterprise plans, add
  installing the plugin from the marketplace, and say what to do when a reference file does not open.
- [README.md](README.md#with-npx-skills-for-any-agent) asks you to keep on the nine skills that
  others hand questions to, even when a usage report suggests turning them off.
- Calls and voice, and AI inside the program, are no longer promised for a later release.
  [ROADMAP.md](ROADMAP.md#not-in-version-1) says neither is planned and names the three things that
  would bring a topic back.

## [1.1.0] - 2026-10-11

Each skill now takes less of the agent's context: a short description in the list the agent picks
skills from, the rules that must hold at the top, and a body short enough to come back whole after
a long session is compacted. No skill is renamed, so commands such as `/chappie:deliverability`
keep working.

### Added

- A program context file, in beta. Every skill reads `.agents/chappie-context.md` in your project
  before its first step, takes what it records as given, and asks only for what it lacks.
  [README.md](README.md#program-context-beta) has the template and what never goes in the file.
- `references/control-metric.md` in every skill, and `references/legal-regimes.md` in every skill
  that quotes a legal rule.
- Worked examples on made-up numbers in five reference files, for `metric-definitions`,
  `experiments-and-holdouts`, `lapse-and-winback`, `rfm-segments` and `contact-orchestration`:
  the input fields, sample rows, the steps in order, and what the procedure returns when there is
  too little data.
- Advice for Claude Code with a 200K context window, where the agent sees skill names without
  descriptions. [README.md](README.md#with-npx-skills-for-any-agent) has the setting.

### Changed

- `Limits` is now the first section of every `SKILL.md`, right after the opening.
- Every description is 350 characters or less, in three parts: what the skill decides, when to
  use it, and which neighbor takes a nearby question.
- Where a skill quotes a legal rule, the quotation, the people the rule does not bind and the
  source addresses moved from `SKILL.md` to `references/legal-regimes.md`. Details of the control metric moved to
  `references/control-metric.md`. `SKILL.md` keeps the metric's definition, the answer to "what is
  normal", and why this metric and not a nearby one.
- A skill hands part of a question to a neighbor in one form: what it settled, the question it
  passes on, and whether the neighbor is installed. If the neighbor is not installed, the skill
  leaves that part unanswered and gives the command that installs it. Each row in the neighbor
  tables now routes a question the skill's own work leads to, one that users bring to the wrong
  skill, or a question that belongs to one of the skills most others hand work to.
- The first block of `Limits` also rules out quoting a figure that circulates as a norm, even to
  reject it. Where the agent would refer to such a figure, the block tells it to write X% in place of
  the number.

### Fixed

- Reference files in `triggered-messages`, `metric-definitions` and `crm-program-design` allowed a
  market figure if it came with its source, which contradicted each skill's `Limits`. They now say
  what `Limits` says: the library carries no market benchmark, with a source or without one.
- `welcome-and-activation` no longer names a number of days for the welcome window, even to reject
  it: the window is your own median time to first purchase.
- `voice-of-customer` now gives the recipe for a route's promised time: a late point of your own
  time from an answer to the first substantive reply on that route.

## [1.0.0] - 2026-09-17

First public release.

### Added

- 35 skills in six blocks:
  - **Program, data and segments:** `crm-program-design`, `scenario-map`, `segmentation`,
    `rfm-segments`, `list-building`, `martech-stack`
  - **Lifecycle mechanics:** `welcome-and-activation`, `triggered-messages`, `repeat-purchase`,
    `lapse-and-winback`, `offer-design`, `promo-calendar`, `loyalty-program-design`,
    `loyalty-program-launch`, `personalization`
  - **Channels:** `email-program`, `email-copy`, `email-design`, `deliverability`,
    `onsite-capture`, `push-notifications`, `in-product-messaging`, `chat-and-bots`,
    `messaging-channels`, `transactional-messaging`
  - **Orchestration and consent:** `contact-orchestration`, `consent-and-preferences`
  - **Measurement and customer voice:** `metric-definitions`, `experiments-and-holdouts`,
    `crm-reporting`, `program-audit-and-ops`, `voice-of-customer`
  - **B2B and subscription:** `b2b-lifecycle`, `b2b-retention`, `subscription-retention`
- The same six sections in every `SKILL.md`: When to use this, When to use something else,
  Reference map, Control metric, Legal regime this skill assumes, and Limits.
- 146 reference files in the skills' `references/` folders. The agent loads one only when the
  task needs it.
- Four ways to install: `npx skills` for any supported agent, the Claude Code plugin, a ZIP upload
  in the Claude app, or copying the folders by hand.
  [README.md](README.md#install) has the commands.
- [ROADMAP.md](ROADMAP.md): what version 1 leaves out, and why the library carries no market
  benchmarks.
- The [MIT license](LICENSE).

Version 2 takes two topics this release leaves out: calls and voice, and AI inside the program.
[ROADMAP.md](ROADMAP.md#not-in-version-1) gives the reason for each.

[1.5.0]: https://github.com/808enzo/chappie/releases/tag/v1.5.0
[1.4.0]: https://github.com/808enzo/chappie/releases/tag/v1.4.0
[1.3.0]: https://github.com/808enzo/chappie/releases/tag/v1.3.0
[1.2.1]: https://github.com/808enzo/chappie/releases/tag/v1.2.1
[1.2.0]: https://github.com/808enzo/chappie/releases/tag/v1.2.0
[1.1.1]: https://github.com/808enzo/chappie/releases/tag/v1.1.1
[1.1.0]: https://github.com/808enzo/chappie/releases/tag/v1.1.0
[1.0.0]: https://github.com/808enzo/chappie/releases/tag/v1.0.0
