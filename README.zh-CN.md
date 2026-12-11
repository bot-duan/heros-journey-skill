# 英雄之旅写作

[English](README.md) | 简体中文

这是一个基于克里斯托弗·沃格勒改编的「英雄之旅」框架的 Agent Skill，用于构思、起草和修改剧本、小说、演讲稿和叙事型提案。你可以用它规划整部作品、塑造某个角色的成长弧线，或调整单场戏里的转折。十二个阶段可以根据故事需要合并、省略或调整顺序。

## 从 GitHub 安装

在你打算使用此技能的项目目录中运行安装命令。

### OpenSkills

将 `hero-journey-writing` 连同参考文件安装到 `.agent/skills/`，再将技能同步到项目的 `AGENTS.md`。[OpenSkills 文档](https://github.com/numman-ali/openskills#readme)

```bash
npx openskills install bot-duan/heros-journey-skill --universal
npx openskills sync
```

运行 `npx openskills read hero-journey-writing`，确认 OpenSkills 能加载此技能。

### Skills CLI

[Skills CLI 安装文档](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add)

```bash
npx skills add bot-duan/heros-journey-skill --skill hero-journey-writing
```

默认安装到当前项目。加上 `-g` 可为当前用户全局安装，或用 `-a` 指定客户端。下面的命令会选择 Codex、Claude Code 和 GitHub Copilot。[支持的客户端和安装路径](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)

```bash
npx skills add bot-duan/heros-journey-skill --skill hero-journey-writing -a codex -a claude-code -a github-copilot
```

## 从本地仓库安装

将 `/path/to/heros-journey-skill` 换成本仓库在你电脑上的绝对路径。在目标项目中运行以下 OpenSkills 命令。

```bash
npx openskills install /path/to/heros-journey-skill --universal
npx openskills sync
```

使用 Skills CLI 时，可先用 `--list` 查看可安装的技能，再执行安装。

```bash
npx skills add /path/to/heros-journey-skill --list
npx skills add /path/to/heros-journey-skill --skill hero-journey-writing
```

手动安装时，将整个技能目录复制到客户端的技能目录中，包括其中的 `references/` 文件夹。[技能目录](skills/hero-journey-writing/)

## 使用技能

请你的助手使用 `hero-journey-writing`，并提供素材、目标受众和你希望得到的成果。它可以用你指定的语言写作。

> 使用 hero-journey-writing，为社区活动组织者写一篇三分钟的演讲稿。我们读书会发现活动场地要走楼梯，而且没有无台阶入口，于是取消了原定的朗读活动。请以这件事为切入点，引出听众在下次预订场地前可以采取的一项具体行动。

> 使用 hero-journey-writing 审阅这一章。指出哪个选择需要更充分的动机，解释读者会在哪里看不清前因后果，并给出一个保留原有叙事视角和语气的修改建议。

## 文件与参考资料

- 构思提纲、起草和调整叙事结构的核心流程。[SKILL.md](skills/hero-journey-writing/SKILL.md)
- 每个阶段的作用、如何在草稿里识别它，以及何时可以和其他阶段合并。[沃格勒的十二个阶段](skills/hero-journey-writing/references/vogler-stages.md)
- 同一个转折在剧本、小说、演讲和提案中的写法示例。[不同文体的改写示例](skills/hero-journey-writing/references/format-adaptations.md)

本技能参考了克里斯托弗·沃格勒的《约瑟夫·坎贝尔〈千面英雄〉实用指南》，并采用开放的 Agent Skills 格式。[沃格勒的原始备忘录](https://www.ilchiefs.org/vogler-7-page-memo) · [Agent Skills 规范](https://agentskills.io/specification)
