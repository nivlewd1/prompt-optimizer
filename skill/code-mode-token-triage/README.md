# code-mode-token-triage

Decides whether Claude Code's experimental Code Mode is worth turning on for a task, and keeps savings claims to what has been measured.

- Checks that Code Mode can run in your setup (interactive terminal, supported model, version) and gives the enabling step if it is off. It never changes your settings itself.
- Sorts the task: bulk read or filter jobs (likely to help), a few edits (small or mixed difference, usually slower), or a surface where Code Mode does not run.
- Cites only published tests with their source and sample size, keeps figures from other features (Programmatic Tool Calling, Tool Search) out, and gives a paired-run method if you want to measure your own saving.

Install: copy `SKILL.md` to `.claude/skills/code-mode-token-triage/SKILL.md`. MIT licensed.
