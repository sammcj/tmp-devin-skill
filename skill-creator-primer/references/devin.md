# Authoring skills for Devin

Use [Agent Skills](https://agentskills.io/specification) fields by default. Add the following [Devin extensions](https://docs.devin.ai/product-guides/skills) only when the skill needs them:

- `triggers`: List of `user` and/or `model`; omitted means both. Use `[user]` for explicit invocation only. `disable-model-invocation: true` also works in cloud Devin and Claude Code, but is not in the spec or universal.
- `permissions`: Inline skill permission lists. `allow` auto-approves, `deny` blocks, and `ask` prompts. Match tools or scopes, e.g. `Exec(git)` or `Read(src/**)`. Use `deny` to restrict tools; a skill cannot override a higher-level denial.
- `argument-hint`: Display a usage hint such as `"<file>"`. Put `$ARGUMENTS` in the body to receive the invocation arguments.
- CLI/Desktop only: `model` overrides the model using a CLI alias (e.g. `sonnet`); `subagent: true` runs the skill in a subagent; `agent:` selects a named profile and takes precedence. Subagent skills take tool access from the profile, not the skill's permission lists. See [CLI skill frontmatter](https://docs.devin.ai/cli/extensibility/skills/creating-skills).

`allowed-tools` is a standard field; Devin CLI/Desktop accept a list of names such as `read`, `edit`, `grep`, `glob`, `exec` or `mcp__server__tool`. It auto-approves listed tools without restricting unlisted tools.

- Repository: `.agents/skills/<name>/SKILL.md` or `.devin/skills/<name>/SKILL.md`.
- Local global (Linux/macOS CLI/Desktop): `~/.config/devin/skills/` or `~/.agents/skills/`. See [CLI discovery](https://docs.devin.ai/cli/extensibility/skills/overview).
- Cloud: [Plugins](https://docs.devin.ai/product-guides/plugins) at personal, organisation or enterprise (account) scope. Put `.devin-plugin/plugin.json` at the root and `skills/<name>/SKILL.md` beside its supporting files. Plugin-root `hooks.json` registers session-wide [lifecycle hooks](https://docs.devin.ai/cli/extensibility/plugins/overview), not skill-scoped hooks. Cloud supports command hooks, not prompt hooks or `SessionEnd`.

Run the validator with `--target devin` for extension shape checks. This does not test invocation, tool matching or whether a configured model or profile is available.
