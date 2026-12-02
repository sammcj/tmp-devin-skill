# Skill Creator Primer for Devin

A Devin port of [sammcj/agentic-coding's Skill Creator Primer](https://github.com/sammcj/agentic-coding/tree/644bf8feaa94db1578caa242ca6bff1a6c25a4f4/Skills/skill-creator-primer) for creating, editing and reviewing Agent Skills. It works without the companion `skill-creator` skill and runs token reports explicitly rather than registering a hook.

## Install

- **Personal plugin:** In [Customize > Plugins](https://docs.devin.ai/product-guides/plugins), select **Personal**, then **Add plugin > From repository** and enter `sammcj/tmp-devin-skill`. Start a new session to use it.
- **Devin CLI:** Run `devin plugins install sammcj/tmp-devin-skill`. This installs to your personal scope.
- **Copy the skill:** Copy the entire `skills/skill-creator-primer/` folder into a repository's `.agents/skills/` directory or, for local CLI/Desktop on Linux or macOS, into `~/.config/devin/skills/`. Keep the supporting scripts, references and assets with `SKILL.md`.

See the [Devin authoring reference](skills/skill-creator-primer/references/devin.md) for extensions and the opt-in validator profile.
