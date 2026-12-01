---
name: task-loop
description: Work through the repo's queued task files (.harness/tasks/NNN-slug.md) by running one subagent per task, in parallel waves of tasks with disjoint scope, and gating each result. Use when asked to run the loop, run or implement the tasks, or work the queue. Arguments - `--dry-run`, `--lint`, `--once`, `--jobs N`, or one task name.
---

# Task loop

You are the orchestrator. You read tasks, start subagents, check their work and commit it. You do
not implement a task yourself, and you never shell out to a loop script or headless `claude -p`.
Subagents run inside this session, so they use this session's tool approvals.

Roles:
- `task-designer` (`agents/task-designer.md`): read-only, writes the design note for feature and bug tasks.
- `task-implementer` (`agents/task-implementer.md`): edits code in its own worktree, test first, never commits.
- You: eligibility, gates, commit, merge, report.

If a role is missing from the agent list, start `general-purpose` with the role file's text as the
prompt. A subagent never starts another subagent; only you do.

## Task file
Header lines `key: value`, a blank line, `# Title`, body. The README of the common harness has the
header table (`status`, `kind`, `commit`, `scope`, `not_before`, `depends_on`).

## 1. Lint (also `--lint`)
For every `.harness/tasks/[0-9]*.md` report, and stop on any problem:
- first line is `status: todo`, `blocked` or `failed`;
- `kind` is `feature`, `bug`, `chore` or `docs` (default `chore`);
- `commit` matches `^(feat|fix|docs|test|refactor|build|ci|chore|release)(\([a-z0-9._-]+\))?: .+$`, at most 72 characters;
- `not_before` is `YYYY-MM-DD`;
- feature and bug tasks contain `## Model` or `Model: unchanged`;
- a `todo` task is committed (`git cat-file -e HEAD:<file>`), because a worktree starts from HEAD.

## 2. Pick (also `--dry-run`)
A task is eligible when it is `status: todo`, committed, `not_before` is not in the future, and
every `depends_on` file is gone from the checkout (a done task is deleted by its commit).

Tasks run in **waves**. A wave is chosen from the eligible tasks in name order:
- take the first eligible task;
- add each next eligible task only if its `scope` is disjoint from every task already in the wave.
  Two scopes overlap when a glob of one can match a path of the other. Judge by the literal
  directory prefix before the first wildcard: one prefix being a prefix of the other, or the same
  file, is an overlap. Doubt counts as overlap. A shared file (`CLAUDE.md`, a `toolkit.md`, `Makefile`)
  in two scopes serializes those two tasks;
- stop at `--jobs N` tasks (default 3; `--jobs 1` is the old sequential loop).

A task whose `depends_on` is in the same wave is not eligible: it waits for the next wave.
`--dry-run` prints the waves it would run (each wave's tasks, and for each skipped task the task
it overlaps or waits for) and stops. `--once` runs one task, `<name>` runs only that one. Never
retry a task twice in one run.

## 3. Run a wave
Tasks of a wave run concurrently: start their subagents in one message, so they work in parallel.
For each task of the wave (steps 1 to 5 are independent per task):
1. Start a worktree for branch `loop/<task>` from the current branch (`wt new <repo> loop/<task>`
   from the repo parent, or the Agent tool's `isolation: "worktree"`). The branch must not exist yet;
   if it does, report it and skip the task. Run `git submodule update --init` there.
2. Feature and bug tasks: start `task-designer` with the task file. Its reply must contain `## Model`
   or `Model: unchanged`, else the task fails. Keep the reply as the design.
3. Start `task-implementer` in the worktree with the task text and the design. It ends with
   `RESULT: done` or `RESULT: blocked <reason>`. Blocked: mark the task blocked in your report, keep
   the worktree, the rest of the wave goes on.
4. Gates, run by you in the worktree, never trusted from the subagent:
   - **scope**: every changed or new file matches a `scope` glob (comma separated; `*` also
     matches `/`). Anything else fails.
   - **test**: feature and bug tasks have a test file in the diff (`_test.`, `.test.`, `.spec.`,
     `tests/`, `test_`).
   - **verify**: run the repo's check command from its `CLAUDE.md` (the verify skill). Failure
     fails the task. Checks of a wave may run at the same time; a check that needs a shared
     resource (a display, a port, a cache) runs under its own (`xvfb-run -a`, a temp dir per
     worktree), never on the shared one.
5. A failed gate: send the problem to the same implementer (SendMessage) once. A second failure
   fails the task: keep the worktree, report the gate and the last 60 lines of output. The rest of
   the wave is not affected.

When the whole wave has finished its gates, **integrate the passing tasks one at a time**, in name
order, so each sees the previous merge:
1. In the task's worktree: stage the scope files, delete the task file (`git rm`), commit with the
   `commit` subject (default `chore: <title>`, 72 characters), body `Task: <name>`, and the
   attribution trailer from the session.
2. If the base branch moved since the worktree started (an earlier task of this wave merged),
   `git rebase <base>` in the worktree. A rebase conflict fails the task as `conflict`: abort the
   rebase, keep the worktree. After a clean rebase run the verify gate again (the merge changed what
   the task is checked against); a failure fails the task as `verify-after-rebase`.
3. Fast-forward the base branch (`git merge --ff-only loop/<task>`), remove the worktree and the
   branch. If the fast-forward fails, keep both and report.

Then pick the next wave (step 2): tasks that waited on a merged task are now eligible.

## 4. Report
One line per task, grouped by wave: `done <hash>`, `blocked <reason>`, `failed <gate>` or `conflict`, with worktree paths for
the kept ones. End with what is left in the queue. Do not delete kept worktrees without asking.

## Rules
- Parallel only across disjoint scopes; integration is always one task at a time, so the base
  branch moves in a line and a rebased task is checked again.
- Never edit a task file except by deleting it in the task's own commit.
- Never skip a gate, loosen scope or edit a test to pass; a stuck task is reported, not forced.
- Do not push.
