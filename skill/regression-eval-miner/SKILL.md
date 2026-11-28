---
name: "regression-eval-miner"
description: "Turns a repository's own prompt failures into draft regression eval cases. Reads issues, merged PRs, commit history and incident notes read-only, keeps only failures with evidence, and writes each case with a link to its source and the failure quoted verbatim. Use when the user wants eval cases from their bug history, asks what their prompt regression suite should test, or has an LLM feature with past incidents and no regression tests. Drafts only: nothing joins a suite until the user approves it."
---

# Regression Eval Miner

Generic eval lists test what every app gets wrong. This skill tests what *this* app already got wrong once. Every case traces to a real issue, PR, commit or incident note, and nothing is invented.

## 1. Scope

- **Input:** a local repository path. Use the GitHub CLI (`gh`) for issues and PRs only if it is authenticated for that remote; otherwise use git history and files alone, and say so.
- **Read-only.** Never comment on, label or close issues, push, or edit prompts or existing eval suites. The only file you write is the drafts file.
- **Find the prompts first.** List the files that hold prompts: files or folders named `*prompt*`, templates (`.txt`, `.md`, `.jinja`, `.hbs`) next to LLM calls, and large string constants passed to an LLM SDK. These paths focus every search below.

## 2. Collect evidence, rawest first

Run these and record each command with its result count:

```bash
git log --format='%h %ad %s' --date=short -- <prompt files>          # commits that changed a prompt
git log --all -i -E --grep='prompt|hallucinat|llm|model output|regress|injection|json|format|grounding' --format='%h %ad %s' --date=short
gh issue list --state all --limit 200 --search "prompt OR hallucination OR LLM OR output" --json number,title,url
gh pr list --state merged --limit 200 --search "prompt OR hallucination OR LLM OR output" --json number,title,url
```

Also look for incident notes: files named like `postmortem`, `incident`, `rca`, `CHANGELOG`, or `docs/` pages that describe a bad model output. Scan titles first, then open only the candidates.

## 3. Keep only evidenced failures

A candidate counts only when its source shows both of these:
1. **What went wrong:** the model produced, said or did something specific.
2. **What should have happened:** a fix to a prompt or context, or a stated expected behaviour.

Discard feature requests, refactors, styling, and bugs that have nothing to do with the model. For each one you keep, record its source (the issue or PR `url` exactly as `gh ... --json url` prints it, never built by hand from a folder name; or a commit SHA plus file), a verbatim quote of the failure (300 characters at most, copied exactly), and the prompt file as it was before the fix, if known (`<file> @ <sha>^`).

## 4. Draft the cases

Write one YAML list. It uses promptfoo-style assertion types, which Prompt Optimizer's evaluator also uses:

```yaml
- id: rem-001
  source: https://github.com/org/repo/issues/123      # or commit:abc1234 (path/to/file)
  failure_quote: "exact text copied from the source"
  prompt_file: prompts/summarize.txt @ abc1234^
  vars:
    input: "copied verbatim from the source"            # or NEEDS_INPUT
  assert:
    - type: not-contains
      value: "the bad output the source shows"
  guards_against: one sentence naming the failure
  status: draft
```

Rules:
- **Inputs come only from the source.** Look in the fix's own diff first: tests or fixtures added with the fix often hold the input that triggered the failure (`git show <fix sha> -- '*test*' '*fixture*'`). If neither the source nor the fix shows one, write `NEEDS_INPUT` and say in one line what kind of input would reproduce it. Never make one up.
- **Use only these assertion types** (shared by promptfoo and Prompt Optimizer): deterministic first, `equals`, `contains`, `not-contains`, `regex`, `is-json`, `length-min`, `length-max`; to ban a pattern, use `regex` with a negative lookahead such as `^(?![\s\S]*bad phrase)`. Use `llm-rubric` only when the failure is about meaning, and write it as a pass/fail question tied to the quote.
- **Write one case per distinct failure.** When several sources show the same failure, merge them into one case and list every source.
- **Save the drafts** to `evals/drafts/regression-<YYYY-MM-DD>.yaml`, or to the path the user gives.

## 5. Verify every case

Before reporting, check each case against its source:

```bash
git cat-file -e <sha>^{commit} && git show <sha> | grep -F "<10+ word fragment of the quote>"   # commit sources
gh issue view <n> --json url,title,body,comments   # issue sources (gh pr view for PRs): url must equal the case's source; body must contain the fragment
git show <sha>^:<prompt_file> > /dev/null                                                      # prompt file existed before the fix
```

A case whose quote is not found verbatim is either fixed against the source or marked `status: unverified`. Report how many cases passed and how many failed.

## 6. Cold start

If you find fewer than 5 evidenced failures, say so and list what you did find. Then ask the user about their last prompt incident: what input went in, what came out, and what should have come out. Draft cases from the answers with `source: user-interview`, and quote the user's words.

## 7. Report

1. **Searched:** each command with its count (commits, issues and PRs scanned, docs read).
2. **Cases:** a table with columns id | source | guards against | assertion | verified.
3. **Needs input:** the cases marked `NEEDS_INPUT`.
4. **Rejected:** the candidates you dropped and why, one line each.
5. **Next:** the user approves cases by id before any of them go into a suite.

## Never

- Invent an input, an output, a failure or a source.
- Write to issues, PRs, prompts or existing eval suites.
- Present a case as verified when its quote check failed.
