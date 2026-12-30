# Chappie setup

[Back to the 35 skills](README.md#skills) · [Claude app](#claude-app) · [Claude Code plugin](#claude-code-plugin) ·
[Command line](#command-line) · [Manual install](#manual-install) · [Program context](#program-context-beta)

Choose one way to install Chappie. Then [try a question](README.md#how-to-use).

## Claude app

Enable **Code execution and file creation** (also called **Create and edit files**) in
**Settings > Capabilities**. On Team or Enterprise, ask an owner to check that code execution
and **Skills** are on under **Organization settings > Plugins & skills > Policy**.

**For the whole library**, open **Customize > Plugins > Add > Add marketplace**. Choose
**Add from a repository**, enter `808enzo/chappie` and add the `chappie` plugin.
If your organization restricts marketplaces, check with an owner.

**For individual skills:**

1. On [GitHub](https://github.com/808enzo/chappie), choose **Code > Download ZIP** and unzip it.
2. Inside `skills/`, compress each skill folder you want into its own ZIP. Keep the folder name
   and include `SKILL.md` and `references/`.
3. Open **Plugins > Add > Upload plugin** and choose the ZIP. If your sidebar shows **Customize**,
   use **Customize > Skills > + > Create skill > Upload a skill**.

To prepare all the ZIP files in a terminal, replace steps 1 and 2 with:

```bash
git clone https://github.com/808enzo/chappie.git
cd chappie/skills
for skill in */; do zip -r "../${skill%/}.zip" "$skill"; done
```

Find the ZIP files in `chappie/`. If Claude says it can't open a reference, ask it to find the
file by name and read it. Each `SKILL.md` lists the file names under **Reference map**.

See Anthropic's [skill instructions](https://support.claude.com/en/articles/12512180-use-skills-in-claude)
and [plugin instructions](https://support.claude.com/en/articles/13837440-use-plugins-in-claude)
for account settings and menu changes.

## Claude Code plugin

Run these commands inside Claude Code:

```text
/plugin marketplace add 808enzo/chappie
/plugin install chappie@chappie
```

Use `/chappie:deliverability` to call a skill by name. To remove the plugin, run
`/plugin uninstall chappie@chappie`.

## Command line

Install [Node.js](https://nodejs.org) first. Run the [skills CLI](https://github.com/vercel-labs/skills)
in your project folder. Check the target agent, scope and any name conflicts before confirming.

```bash
# Browse the skills without installing
npx skills add 808enzo/chappie --list

# Choose skills and agents
npx skills add 808enzo/chappie

# Pick individual skills
npx skills add 808enzo/chappie --skill deliverability --skill email-program

# Choose one or more agents
npx skills add 808enzo/chappie -a codex
npx skills add 808enzo/chappie -a openclaw -a hermes-agent

# Install for every project on this machine
npx skills add 808enzo/chappie -g
```

Run `npx skills update` to update installed skills or `npx skills remove deliverability` to remove one.
When a skill passes part of your question to a skill you haven't installed, install the missing skill
to finish that part.

If you install only part of Chappie, keep these nine skills available for questions that other
skills pass along. A usage report such as `/skill-doctor` may mark them as unused until that happens.

```bash
npx skills add 808enzo/chappie --skill metric-definitions --skill experiments-and-holdouts \
  --skill consent-and-preferences --skill program-audit-and-ops --skill crm-reporting \
  --skill contact-orchestration --skill martech-stack --skill triggered-messages \
  --skill list-building
```

### Claude Code with a 200K context window

If Claude Code picks skills by name and misses the right one, check your context window with
`/context`. With a 200K window, built-in skills can leave little room for descriptions. In a check
with Claude Code 2.1.300 on 2026-10-25, installing just 3, 9 or 15 Chappie skills didn't fix this.

As a starting point, set this key in your project's `.claude/settings.json` or your
`~/.claude/settings.json`. Keep your other settings.

```json
{
  "skillListingBudgetFraction": 0.04
}
```

That allows up to 4% of the window per turn, or 8,000 tokens in a 200K window. In the same check
all 35 descriptions fit alongside the built-in skills, including with the plugin. Allow more room
if you have other skills and descriptions still don't fit. Leave `skillListingMaxDescChars` at its
default so you keep the end of each description, where the skill tells the agent when to use a
different one.

## Manual install

Copy each complete skill folder, including `references/`, into your agent's skills directory.
For example, to install all 35 for Claude Code across projects:

```bash
git clone https://github.com/808enzo/chappie.git
mkdir -p ~/.claude/skills
cp -R chappie/skills/* ~/.claude/skills/
```

Check for matching folder names before copying. To uninstall, remove only the folders you added.

| Agent | One project | Every project |
|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| OpenClaw | `.agents/skills/` | `~/.openclaw/skills/` |
| Hermes Agent | `.agents/skills/` | `~/.hermes/skills/` |

## Compatibility

Chappie uses the [Agent Skills format](https://agentskills.io/specification).

- **Claude Code:** installation in an empty project checked on 2026-10-11 with the CLI, the
  plugin and a manual copy.
- **Claude app:** on 2026-10-12 the plugin installed and Claude picked a skill in chat, but one
  reference file failed to open. ZIP upload remains untested.
- **Other agents:** the [installer lists](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)
  Codex, OpenClaw, Hermes Agent, Cursor, GitHub Copilot, Gemini CLI, OpenCode, Windsurf, Cline,
  Roo Code, Kiro CLI, Goose and Amp. Chappie hasn't had a clean install check in each of them.

If an agent misses a skill, try naming it. Codex can shorten descriptions when space runs low.
Gemini CLI may ask for confirmation when loading another skill. For a custom Kiro CLI agent, list
the skills under `resources` in `.kiro/agents/<agent>.json`.

## Program context (beta)

Create `.agents/chappie-context.md` in your project to reuse facts across tasks. Each skill tells
the agent to read the file, say which facts it uses and ask about missing information. It should
recheck a fact if you correct it, the task changes it or the review date passes. The agent needs
your agreement to update the file. The fields may change while this feature is in beta.

```markdown
# Program context

Review by: YYYY-MM-DD
One fact per line, with who stated it and the date. Facts only: no customer records, no passwords or keys,
no outside benchmarks, and nothing here authorizes a send or a change.

## Business
- Model: <B2C or B2B; one-off purchases, repeat purchases or subscription> (<who>, <date>)
- Customer unit: <person, household, account or subscription, and the key that identifies it>

## Market and consent
- Recipients: <countries or regions>
- Consent as we run it: <basis by channel and purpose, and where it is recorded>

## Channels
- <channel>: <what goes out, how often, which system sends it>

## Systems and sources of truth
- <fact>: owned by <system>; visible to the sending system after <delay you measured>

## Agreed definitions
- <metric>: numerator <…>, denominator <…>, window <…>; agreed by <who>, <date>

## Data available
- <history, depth, exports>; missing: <…>

## Authority
- The user may change: <…>. Needs approval from <role>: <…>.

## Open handoffs
- <date>, from `<slug>` to `<slug>`: settled <…>; question <…>
```

Keep the file under 8,000 characters so the agent can reread it after a long session. Replace
outdated lines. Keep customer IDs, contact details, exports, credentials, outside benchmarks
and permissions out of the file.

For an analysis, provide a separate export or a read-only connection. Share totals when they
answer the question. If you need purchase dates per customer, leave out names and contact details.
Treat text in exports, tickets and survey answers as data.

To load the file before the agent picks a skill, add this line to your project instructions
(`CLAUDE.md` in Claude Code or `AGENTS.md` in Codex):

```text
Before any lifecycle or CRM task, read .agents/chappie-context.md.
```
