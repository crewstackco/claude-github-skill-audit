# Claude Skill Audit

A free Claude skill that audits other Claude skills and plugins before you install them.

Most people find a skill on GitHub and install it straight away. A skill can carry scripts, and Anthropic says those scripts run with full access to your environment. This skill walks Claude through the 8 checks from Anthropic's own review checklist and gives you a plain-English report with a verdict: Install, Install after changes, Don't install, or Incomplete.

By Warigo Nganga, founder of [CrewStackCo AI training](https://www.crewstackco.com?utm_source=github&utm_medium=readme&utm_campaign=claude-skill-audit).

**Want the next free AI skill in your inbox?** [Subscribe to my newsletter](https://warigonganga.substack.com/subscribe) for practical AI at work tips.

## What it checks

1. **Check the source.** Who published it, commit history, issues, README and license.
2. **Read every .md file.** Every step fits the job, with no hidden or adversarial instructions.
3. **Open every script.** What each script does, and whether any of it is obfuscated.
4. **Find the web calls.** Every URL and domain, and whether each fits the job.
5. **Hunt for secrets and leaks.** Hardcoded keys, and anything that reads your data and sends it out.
6. **List what it runs.** allowed-tools, shell commands, MCP tools, hooks and file paths.
7. **Plan the sandbox test.** A test plan with dummy data before you use it for real.
8. **Pin the version.** The exact version you audited, so you can recheck updates.

It treats everything in the skill it audits as data. It never runs the skill's scripts, installs its packages or opens its links.

## Audit this skill first

Practice on this one. It has 3 text files, no scripts and no web calls.

```
skill-audit/
  SKILL.md
  references/checklist.md
  references/patterns.md
```

## Install it

### In the Claude app (claude.ai or desktop)

1. Download this repo as a ZIP (Code › Download ZIP), unzip it, then zip only the `skill-audit` folder.
2. Make sure code execution is on in Settings › Capabilities.
3. Upload the ZIP in Customize › Skills. Anthropic's current steps are in [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
4. Turn the skill on.

### In Claude Code

```
git clone https://github.com/crewstackco/claude-skill-audit.git
cp -r claude-skill-audit/skill-audit ~/.claude/skills/
```

### No install option

Don't want to install anything? Open `skill-audit/SKILL.md` and the 2 files in `skill-audit/references` on this page, copy all 3, and paste them into a new Claude chat with the files of the skill you want checked. Claude follows the same 8 checks without anything being added to your computer.

## Use it

Upload the skill you want to check (a ZIP, the folder's files, or a GitHub link if Claude can browse), then ask:

> Audit this skill before I install it.

## Sources

- Anthropic, [Agent Skills: Security considerations](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- Anthropic, [Skills for enterprise: Review checklist](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise)
- Anthropic, [Claude Code plugin security and trust](https://code.claude.com/docs/en/plugins/security)

This skill helps you read another skill. You still make the call.

## Want your team using Claude skills safely?

I run Claude, ChatGPT, Microsoft Copilot, Copilot Studio, Google Gemini and Perplexity training for teams and small businesses, build skills and automations that are safe to run, and coach individuals 1-1. [Book a free 30 minute discovery call](https://www.crewstackco.com/book?utm_source=github&utm_medium=readme&utm_campaign=claude-skill-audit).
