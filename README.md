# Hero's Journey Writing

English | [简体中文](README.zh-CN.md)

An Agent Skill for outlining, drafting, and revising screenplays, fiction, speeches, and narrative proposals using Christopher Vogler's adaptation of the Hero's Journey. Use it to develop an entire work, shape one character's arc, or fix a turning point in a single scene. The twelve stages can be combined, omitted, or reordered to suit the story.

## Install from GitHub

Run the installation commands from the project where you want to use the skill.

### OpenSkills

Install `hero-journey-writing` and its reference files into `.agent/skills/`, then register it in the project's `AGENTS.md`. [OpenSkills documentation](https://github.com/numman-ali/openskills#readme)

```bash
npx openskills install bot-duan/heros-journey-skill --universal
npx openskills sync
```

Run `npx openskills read hero-journey-writing` to check that OpenSkills can load the skill.

### Skills CLI

[Skills CLI installation reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add)

```bash
npx skills add bot-duan/heros-journey-skill --skill hero-journey-writing
```

The CLI installs to the current project by default. Add `-g` to install for your user account across projects, or use `-a` to select clients. The next command selects Codex, Claude Code, and GitHub Copilot. [Supported agents and installation paths](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)

```bash
npx skills add bot-duan/heros-journey-skill --skill hero-journey-writing -a codex -a claude-code -a github-copilot
```

## Install from a local checkout

Replace `/path/to/heros-journey-skill` with the absolute path to this checkout. From your target project, run these commands for OpenSkills.

```bash
npx openskills install /path/to/heros-journey-skill --universal
npx openskills sync
```

For the Skills CLI, use `--list` to preview the available skill before installing it.

```bash
npx skills add /path/to/heros-journey-skill --list
npx skills add /path/to/heros-journey-skill --skill hero-journey-writing
```

For a manual installation, copy the entire skill directory into your client's skills directory, including the `references/` folder. [Skill directory](skills/hero-journey-writing/)

## Use the skill

Ask your agent to use `hero-journey-writing` and give it the source material, audience, and desired deliverable. The skill can write in the language you request.

> Use hero-journey-writing to draft a three-minute speech for community event organizers. Our book club canceled a reading after learning the venue had stairs and no step-free entrance. Use that incident to lead to one thing the audience can do before booking its next venue.

> Use hero-journey-writing to review this chapter. Identify the choice that needs stronger motivation, explain where the reader loses the causal thread, and suggest a revision that preserves the point of view and voice.

## Files and sources

- The core workflow for outlining, drafting, and structural revision. [SKILL.md](skills/hero-journey-writing/SKILL.md)
- What each stage does, how to identify it in a draft, and when to combine it with another. [Vogler's twelve stages](skills/hero-journey-writing/references/vogler-stages.md)
- Examples of the same turning point in a screenplay, a novel, a speech, and a proposal. [Format adaptations](skills/hero-journey-writing/references/format-adaptations.md)

The skill draws on Christopher Vogler's *A Practical Guide to Joseph Campbell's The Hero with a Thousand Faces* and uses the open Agent Skills format. [Vogler's original memo](https://www.ilchiefs.org/vogler-7-page-memo) · [Agent Skills specification](https://agentskills.io/specification)
