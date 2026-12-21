# regression-eval-miner

Turns your repository's own prompt failures (issues, merged PRs, commits, incident notes) into draft regression eval cases. Each case links to its source and quotes the failure verbatim, and it is checked against that source before you see it.

- Read-only. It writes one drafts file (`evals/drafts/regression-<date>.yaml`) and nothing else.
- The output uses promptfoo-style YAML assertions, so it works with promptfoo. Prompt Optimizer has no YAML import yet: to use these cases there, add them to a dataset by hand (one test case and its assertions at a time) until an import exists.
- With fewer than 5 evidenced failures, it interviews you about your last incident instead of guessing.

Install: copy `SKILL.md` to `.claude/skills/regression-eval-miner/SKILL.md`. MIT licensed.
