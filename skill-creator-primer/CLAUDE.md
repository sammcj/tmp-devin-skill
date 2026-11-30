# skill-creator-primer Rules

- Content in this skill should be concise / terse and direct in nature.

## Use of references within this primer skill

- With this skill creator primer skill, it's actually somewhat expected that it's own SKILL.md may be a bit larger than other skills, as we want to ensure as much of the information that is almost always certainly needed is always available in context so the agent doesn't have to make decisions about what references to read, and so it places value on the content of this skills instruction over those of the ones it's reviewing.
- Any pointers to ./references/*.md must have clear instructions as to when the consuming agent MUST read them (e.g. the scenario when they apply).
- You do NOT need to add items that were changes to other items within the same date (e.g. if you add "added skill description ..." you don't need to also add "improved skill scription ..." if you did so on the same date)

## Token reports

The Devin port registers no hooks. Follow the explicit post-edit report step in `SKILL.md`.

## Tests for the bundled scripts

`tests/` holds stdlib `unittest` tests for the scripts in `scripts/`. They are development tooling for this repo - the skill never invokes them, and they stay out of `SKILL.md` so they cost the consuming agent nothing.

After changing any Python under `scripts/`, before you report the work done:

- Run them from the skill directory: `uv run --python 3.11 --with pyyaml --with 'skills-ref @ git+https://github.com/agentskills/agentskills.git#subdirectory=skills-ref' python3 -m unittest discover -s tests`. All must pass.
- Add a test for the behaviour you changed, and update the tests an intentional change invalidates. A changed threshold or report string with no test touched means the coverage was thin, not that the change was safe.
- Assert on behaviour an agent reading the report depends on (exit codes, which section a finding lands in, what the rating gates), not on incidental wording.
- Verify a new test actually fails without the fix. A test that passes against the old code is measuring nothing.
- Keep them runnable with plain `python3`: stdlib only, and skip rather than fail when PyYAML is absent, matching the `--report-only` path's constraint.

## Running this skill's trigger evals

`evals/trigger.json` contains cases for this skill's description. Run this Claude Code-only check from the skill directory after changing the description, with an authenticated `claude` CLI and network access:

```bash
python3 scripts/eval_triggering.py --skill-path . --eval-set evals/trigger.json
```

## Update CHANGELOG.md after changes

After making any change to this skill (SKILL.md, references, scripts, evals etc.): You MUST update `CHANGELOG.md`:
- Add a concise TLDR of the change(s) in a bullet point(s) under today's date heading (`## YYYY-MM-DD`, newest first), creating the heading if it doesn't exist. No versioning is required.
- Update the `version` metadata in `SKILL.md` to the current date (YYYY-MM-DD) to reflect the change.
- Squash changes within the same day (do not add changes to changes).
