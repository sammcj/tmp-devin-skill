# Testing skill triggering

Trigger evals measure the activation decision: realistic queries, each labelled with whether the skill should activate, run against the live description. Use them to tune a description when over- or under-triggering is a risk.

## The eval set

An array of cases at `evals/<set>.json` beside the skill:

```json
[
  {"query": "a realistic request the skill should handle", "should_trigger": true},
  {"query": "a near-miss that shares keywords but needs something else", "should_trigger": false}
]
```

Write queries that are self-contained and substantive:

- Put any sample content (a sensitive snippet, a data row) inline - a query that only references an artifact ("here is the PDF") makes the agent go looking for it rather than do the work, so it never reaches the point of consulting a skill.
- The most valuable negatives are near-misses that a naive keyword match would trip on.
- Aim for writing between 4 and 6 queries per skill, however more than 6 is fine if they already exist and add genuine value.

## Running the eval

The bundled runner measures Claude Code only. In an environment with an authenticated `claude` CLI and network access, run:

```bash
<skill-creator-primer>/scripts/eval_triggering.py \
  --skill-path <skill-dir> --eval-set <skill-dir>/evals/trigger.json
```

Record the command in the skill's maintainer instructions (e.g. `CLAUDE.md`), with `<skill-creator-primer>` resolved to the real path.

For Devin, reuse the query cases in fresh sessions without explicitly invoking the skill and check whether it loads. Do not treat Claude Code scores as Devin results; this bundle has no automated Devin runner.

While tuning:

- Done when a full run passes every query; after two rounds short of that, stop and report the residual failures.
- Re-run only the affected queries with `--only`, then confirm with a full run at the end.
- If real positives never fire, the description is likely under-triggering - usually because it reads as passive reference ("facts you may want") rather than naming the action or check to perform.

### Auto-optimising the description

If the optional upstream `skill-creator` is available, its Claude Code `run_loop.py` rewrites and re-scores descriptions. It checks a thin command proxy's first action, so confirm tool-using skills with `eval_triggering.py`.
