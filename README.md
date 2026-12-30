# ![Chappie](.github/chappie-banner.png)

Chappie is a set of **[35 AI agent skills](#skills) for lifecycle marketing, CRM and customer retention.**
Each skill gives your agent step-by-step instructions for a task, like deciding who should get a
message, when to stop sending or how to tell if a campaign led to extra sales.

> **Try asking:** Why did our win-back email go to someone who bought in our store yesterday?
>
> **What to check:** Make sure store purchases count, even if the customer never clicked an email.
> Check all sales channels again right before each send. If the customer has already bought,
> stop the remaining messages. [See the win-back rule](skills/lapse-and-winback/references/return-attempt.md#steps).

<a name="quick-start"></a>

## Install

**Claude app:** Open **Customize > Plugins > Add > Add marketplace**. Choose
**Add from a repository**, enter `808enzo/chappie`, then add the `chappie` plugin.

<a name="with-npx-skills-for-any-agent"></a>

**Terminal:** With [Node.js](https://nodejs.org) installed, run this in your project folder.
Choose your agent and skills when prompted.

```bash
npx skills add 808enzo/chappie
```

<a name="other-ways-to-install"></a>

**Claude Code** ([2.1.275 or later](https://code.claude.com/docs/en/plugins/publish)):
`/plugin install chappie --marketplace 808enzo/chappie`

[Older Claude Code versions](SETUP.md#claude-code-plugin) · [ZIP upload](SETUP.md#claude-app) ·
[Agent compatibility](SETUP.md#compatibility) · [More install options](SETUP.md#command-line)

## How to use

Ask the question above or try one of these. Your agent can choose a skill from the problem you describe.

- **Email:** Our emails stopped reaching customers at one mailbox provider. What should we check first?
- **B2B:** Sales says our leads are poor. Marketing says nobody follows up. How do we tell which it is?
- **Reporting:** Did our refill reminders bring in orders that customers wouldn't have placed anyway?

To pick a skill yourself, type `/deliverability` in Claude Code, `/chappie:deliverability` with the
plugin or `$deliverability` in Codex. You can also name the skill in your question.

Install the full set to let your agent pass an open question to another skill along with what
you've already decided. If the agent skips a step, name the skill you want. If Claude Code keeps
picking the wrong skill, check the [setting for a 200K context window](SETUP.md#claude-code-with-a-200k-context-window).

## Skills

Open a group to find a task. Each link takes you to the instructions your agent reads.

<details>
<summary><strong>Customer lifecycle</strong> · Welcome, repeat purchases, win-back and loyalty</summary>

| Skill | Use it to |
|---|---|
| [welcome-and-activation](skills/welcome-and-activation/SKILL.md) | Guide a new contact to a first purchase or first use |
| [triggered-messages](skills/triggered-messages/SKILL.md) | Set the trigger, delay and stop rule for a message sequence |
| [repeat-purchase](skills/repeat-purchase/SKILL.md) | Estimate when a customer will need a refill |
| [lapse-and-winback](skills/lapse-and-winback/SKILL.md) | Decide when a customer has lapsed and when to stop trying to win them back |
| [offer-design](skills/offer-design/SKILL.md) | Set discount limits and rules for combining offers |
| [promo-calendar](skills/promo-calendar/SKILL.md) | Plan a sale and check for purchases that moved into it from nearby weeks |
| [loyalty-program-design](skills/loyalty-program-design/SKILL.md) | Set rewards, tiers and expiration rules |
| [loyalty-program-launch](skills/loyalty-program-launch/SKILL.md) | Pilot a program, enroll members and move existing balances |
| [personalization](skills/personalization/SKILL.md) | Choose what to show when customer data is missing |

</details>

<details>
<summary><strong>Email and messaging</strong> · Email, SMS, push, chat and in-app messages</summary>

| Skill | Use it to |
|---|---|
| [email-program](skills/email-program/SKILL.md) | Set email frequency and decide who skips a send |
| [email-copy](skills/email-copy/SKILL.md) | Write and review a subject line, offer and call to action |
| [email-design](skills/email-design/SKILL.md) | Check a template on mobile, in dark mode and with images off |
| [deliverability](skills/deliverability/SKILL.md) | Diagnose why a mailbox provider blocks your mail |
| [onsite-capture](skills/onsite-capture/SKILL.md) | Choose where and when to show signup forms |
| [push-notifications](skills/push-notifications/SKILL.md) | Decide when to ask for push permission and track who you can reach |
| [in-product-messaging](skills/in-product-messaging/SKILL.md) | Pick which in-app message appears when several qualify |
| [chat-and-bots](skills/chat-and-bots/SKILL.md) | Decide when a person should take over a chat |
| [messaging-channels](skills/messaging-channels/SKILL.md) | Plan SMS and messaging campaigns and handle replies |
| [transactional-messaging](skills/transactional-messaging/SKILL.md) | Set deadlines and backup channels for order and account updates |

</details>

<details>
<summary><strong>Segmentation and data</strong> · CRM planning, audiences and customer records</summary>

| Skill | Use it to |
|---|---|
| [crm-program-design](skills/crm-program-design/SKILL.md) | Agree on a goal, a metric and who owns it |
| [scenario-map](skills/scenario-map/SKILL.md) | Choose which campaigns to build first or retire |
| [segmentation](skills/segmentation/SKILL.md) | Define audiences and resolve overlaps |
| [rfm-segments](skills/rfm-segments/SKILL.md) | Group customers by purchase recency, frequency and spend |
| [list-building](skills/list-building/SKILL.md) | Trace signups, merge duplicates and retire old records |
| [martech-stack](skills/martech-stack/SKILL.md) | Find which system owns a field and how late updates arrive |

</details>

<details>
<summary><strong>Contact rules</strong> · Consent, unsubscribes and frequency limits</summary>

| Skill | Use it to |
|---|---|
| [consent-and-preferences](skills/consent-and-preferences/SKILL.md) | Check permission by channel and trace an unsubscribe across systems |
| [contact-orchestration](skills/contact-orchestration/SKILL.md) | Limit total messages per person and prioritize competing sends |

</details>

<details>
<summary><strong>B2B and subscriptions</strong> · Sales handoffs, renewals and cancellations</summary>

| Skill | Use it to |
|---|---|
| [b2b-lifecycle](skills/b2b-lifecycle/SKILL.md) | Trace a stalled deal from the first contact to the buying decision |
| [b2b-retention](skills/b2b-retention/SKILL.md) | Plan a contract renewal and follow up on unpaid invoices |
| [subscription-retention](skills/subscription-retention/SKILL.md) | Handle failed payments and review the cancellation process |

</details>

<details>
<summary><strong>Measurement and audits</strong> · Reports, experiments, incidents and feedback</summary>

| Skill | Use it to |
|---|---|
| [metric-definitions](skills/metric-definitions/SKILL.md) | Reconcile two dashboards that disagree |
| [experiments-and-holdouts](skills/experiments-and-holdouts/SKILL.md) | Test whether a campaign caused extra purchases |
| [crm-reporting](skills/crm-reporting/SKILL.md) | Compare cohorts and explain how a report assigns credit for sales |
| [program-audit-and-ops](skills/program-audit-and-ops/SKILL.md) | Find a broken campaign and decide which incident to fix first |
| [voice-of-customer](skills/voice-of-customer/SKILL.md) | Design a survey and assign follow-up on low scores |

</details>

## Program context (beta)

The skills are Markdown instructions. They run no commands and need no network access or API keys
of their own. Your agent uses its own tools and permissions to read files, check sources or connect to a CRM.

Save your channels, systems and metric definitions in [`.agents/chappie-context.md`](SETUP.md#program-context-beta)
so you don't have to repeat them. Keep customer records and credentials out. For analysis, share
totals where possible and use read-only access.

## How the skills read numbers

For a win-back campaign, start with the median time between purchases in the same category.
Compare [possible cutoffs](skills/lapse-and-winback/references/defining-lapse.md#steps) using your
own orders. Leave the cutoff open until your team agrees on a rule.

To measure the return rate, count [everyone who crossed that cutoff](skills/lapse-and-winback/SKILL.md#control-metric)
in the period, including people you couldn't reach and the control group. Calculate the share of
those customers who bought again during the campaign window. To estimate the campaign's effect,
[compare customers assigned to the campaign with the control group](skills/experiments-and-holdouts/references/control-groups-and-holdouts.md).

## What a skill won't do

- **Supply industry benchmarks.** Chappie tells your agent to build a baseline from your own data.
  Models sometimes quote an outside figure anyway. Check what it counts, what it divides by and
  the time period. [How to check a number](ROADMAP.md#on-numbers).
- **Authorize a send.** Asking for an analysis gives no permission to contact customers or edit
  a live campaign. The skills tell the agent to get your approval before sending to a list,
  updating records in bulk or changing a live program.
- **Give legal advice.** Check the dated sources in the skill before relying on a law or platform
  rule. [Report a changed rule](https://github.com/808enzo/chappie/issues/new?template=1-rule-changed.yml).

## Help and contributing

[Ask a question](https://github.com/808enzo/chappie/discussions/new?category=q-a) ·
[Report a problem](https://github.com/808enzo/chappie/issues/new/choose) ·
[Support](SUPPORT.md) · [Contribute](CONTRIBUTING.md) · [Scope](ROADMAP.md#not-in-version-1) ·
[Changelog](CHANGELOG.md) · [MIT license](LICENSE) © 2026 [808enzo](https://github.com/808enzo)
