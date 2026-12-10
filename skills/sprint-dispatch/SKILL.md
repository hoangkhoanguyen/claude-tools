---
name: sprint-dispatch
description: Dispatch several sprints of a version (e.g. v2) by spawning ONE separate session per sprint, running them in parallel or in sequence according to the dependency graph in .sdlc/<version>/sprints.md, scoring each sprint's difficulty to pick Opus or Sonnet, tracking progress on a schedule (send_later), verifying with git that a sprint has merged before opening the next one, and collecting the questions the project owner must decide. Use when the user says "run the remaining sprints", "spawn sessions for the sprints", "run them in parallel / one by one per the plan", "pick Opus or Sonnet for me", or calls /sprint-dispatch [version] [sprint…]. NOT for running ONE sprint in the current session (use /sdlc:run) or for a small bug fix (use /fix).
---

# sprint-dispatch — orchestrate child sessions that run sprints

You, the dispatching session, **do not write sprint code**. Your job: pick which sprints can run, hand each
to a child session on the right model, track them, verify, report. Each child runs
`/sdlc:run <version> <sprint>` itself (no human gate unless the project says otherwise).

> Related: `/sdlc:run-all` runs every remaining sprint strictly in sequence, one fresh child session per
> sprint. This skill adds: parallel waves built from dependencies under a concurrency cap, a difficulty
> score that picks Opus or Sonnet per sprint, scheduled check-ins, merge verification in git, and one
> collected list of questions for the project owner. If you just want plain sequential runs on one model,
> use `/sdlc:run-all`.

Tools needed: `mcp__claude-code-remote__{create_session,get_session,send_message,send_later,delete_trigger,update_trigger,archive_session,interrupt_session}`,
`ReadNotifications`, `Bash` (git). Load them with `ToolSearch` if they are deferred. Without the
child-session tools this skill cannot run: say so and suggest `/sdlc:run` per sprint instead.

## 0. Before you start
Read the root `CLAUDE.md` (and any `.sdlc/` conventions it points to) for the project's rules on: push
rhythm, how a finished sprint reaches `main` (child merges and pushes, or opens a PR), where open business
questions live, design-handoff rules, migration conventions, decision-log numbering. Everything below
defers to those rules; where this skill says "the project's rule", look it up there.

## 1. Principles
1. **Truth lives in git, not in a child's report.** A sprint counts as done only when, after
   `git fetch origin main`, `.sdlc/<v>/sprints.md` on `origin/main` says `Status: done` (or the sprint's PR
   is merged, if the project merges by PR). A child's report is only a hint.
2. **Don't decide business questions.** Open questions the project marks as unresolved, design that
   contradicts a settled rule, permissions: collect them and ask the project owner. Record a decision only
   once the owner has stated it.
3. **Never open a blocked sprint** (dependency not merged, waiting on design, waiting on a decision). Say why.
4. **Push only at the sprint milestone**, per the project's push rhythm. The child merges `origin/main`
   into its branch, re-runs the CI gate, and lands the sprint the way the project does (see `run_note` in
   `.sdlc/<v>/state.md` or `CLAUDE.md`).
5. Keep the dispatcher's context small: don't read design HTML, large docs or child transcripts; read git
   and short reports.

## 2. Inputs
- `version` (default: the version marked `in_progress` in `.sdlc/versions.md`).
- An explicit list of sprints, or "all remaining sprints".
- Mode: `auto` (default, waves from dependencies), `parallel` (force parallel when valid), `sequential`.
- Concurrency cap (default **3 sessions, at most 2 on Opus**). Lesson learned: 4 sessions (3 on Opus)
  burned through a 5-hour usage limit in ~1h45.
- The user may override the model per sprint.

## 3. Read the plan
```bash
git fetch origin main
git show origin/main:.sdlc/<v>/sprints.md > <scratchpad>/sp.md
awk '/^## sprint-/{s=$2} /^- \*\*Status:\*\*/{print s" | "substr($0,1,100)}' <scratchpad>/sp.md
```
(Adjust the patterns to the headings your `sprints.md` uses.) For each `planned` sprint read: `Goal`,
`Features`, `Depends on`, any reserved ID ranges (decision / tech-debt numbers), `Stack note`, and any
start condition. Skip `done` / `cancelled`. Also read a "run order" table at the top of the file if any.

## 4. Check what is blocked
A sprint is **blocked** if:
- `Depends on` lists a sprint not yet `done` on `origin/main` (and not in an earlier wave now running).
- It has an external start condition (e.g. waiting for a redrawn design): verify it in git (e.g. the design
  commit exists **and** the project's design-intake step has run). If not, ask the user whether to do that
  step first; don't spawn.
- Its scope depends on an open question the project still marks unresolved ⇒ ask the user first.

## 5. Build waves
1. Topologically sort by `Depends on` → waves.
2. Two sprints in one wave run **in parallel** only when: (a) they have separate reserved ID ranges (no
   numbering clash), (b) their `Stack note`s don't edit the same large file or shared package, (c) the total
   stays under the cap. Breaking (b) ⇒ run them in sequence, or spell out file boundaries in the prompts.
3. A sprint that **renames / refactors / codemods across the repo** (permission keys, enums or routes used
   everywhere, shared function signatures) ⇒ **runs alone in its wave**, or only alongside sprints that
   touch none of the shared files. If it must run in parallel anyway (even if `sprints.md` already pairs
   them), tell the other sprint to merge `origin/main` as soon as the wide sprint lands, not at its final
   merge step. (Lesson learned: a 400-file rename running next to a sprint adding permission-gated routes
   cost the second one a conflict resolution plus a full CI re-run, ~1 hour.)
4. Parallel sprints with migrations: warn each child to **re-check the latest migration number on
   `origin/main` right before merging**; whoever lands first keeps the number, the other renumbers.
5. Spawn only the first wave; open later waves when §4 is satisfied (see §8).

## 6. Score difficulty → pick the model
For each sprint add up points (from `Features`, `Goal`, `Stack note`, and requirements/tasks if they exist):

| Signal | Points |
|---|---|
| Changes core business rules, a state machine/lifecycle, audit or permissions | +2 |
| Migration with CHECK/constraints/data rewrite, or touches ledgers, reservations, transactions, row locks | +2 |
| Cross-module contract (≥ 2 modules own the code) | +1 |
| Large (≳ 18 tasks or ≳ 60 AC) or depends on ≥ 2 sprints | +1 |
| Unresolved items that need judgment | +1 |
| Pure frontend on top of existing backend + primitives | −1 |
| Consolidation/refactor with existing tests, or docs only | −1 |

- **≥ 3 ⇒ Opus. ≤ 2 ⇒ Sonnet.** Use the latest model IDs available in the session.
- **Always Opus** when: migration + core business logic together, security/permissions, or the sprint is
  the foundation for ≥ 2 later sprints.
- **Missing information ⇒ Opus.**
- Why: the child's model sets the quality of analysis, design and review judgment; code writing is already
  delegated to subagents in the pipeline (with its own Sonnet→Opus retry ladder). Sonnet is enough when
  little business judgment is needed.
- On Sonnet, add to the prompt: design-vs-docs conflicts follow the project's rule; anything contradicting
  a settled rule becomes a question, not a decision; say clearly what needs manual checking.
- Show the table `sprint | score | model | reason` to the user **before spawning** (they may change it); if
  the user already said "just run it", spawn and show the table afterwards.

## 7. Spawn one session
`create_session` with `model`, `source_url` (`git remote get-url origin`), `title` = sprint name (append
`(sonnet)` when on Sonnet), and a `prompt` from this template:

```
Run `/sdlc:run <v> <sprint>` (no human gate unless CLAUDE.md says otherwise). Read .sdlc/<v>/sprints.md,
section <sprint> (Features, Depends on, reserved ID ranges — use no numbers outside them) and <the docs this
sprint's scope points to>. Branch <the project's sprint branch name> from the latest origin/main.
[Context: sprints already done on origin/main = …; latest migration = NNNN.]
[Running in parallel with: <other sprint> (file boundaries: …). If merging origin/main conflicts in a
 shared file, keep both sides.]
[UI: follow the project's design rules; render design files to look at them, don't read large HTML as text.]
[Migration: next number after every existing migration; re-fetch origin/main right before merging —
 whoever lands first keeps the number, the later one renumbers.]
Unresolved business questions: don't decide them, record them and report to @parent.
Push only at the sprint milestone: update Status in sprints.md, merge origin/main, re-run the CI gate,
then land the sprint the way the project does (run_note in .sdlc/<v>/state.md / CLAUDE.md).
When done, report briefly to @parent with send_message: tasks, tests, migrations (+ path of any DB change
report), new decisions/tech debt, questions for the project owner, things to check by hand.
```
Record each child's `session_id`.

## 8. Track
Right after spawning, set a `send_later` (30–45 min; 20–30 when a sprint is near the end). **The scheduled
prompt must be self-contained:** each child's id, what to do, the rule for opening the next sprint, and
"if still running, schedule again". On each check-in:
1. `ReadNotifications` (reports from children).
2. `get_session` for each child + `git fetch origin main` + sprint Status on `origin/main`.
3. Act:
   - **Merged** (verified in git) ⇒ check §4 for the next sprint and spawn it (§7).
   - **Still running** ⇒ do nothing; at most a one-line status.
   - **`failed` on a usage limit** (`rate_limit … rejected`, "hit your limit … resets …") ⇒ wait for the
     reset time, then `send_message` "continue from where you stopped" (local work is still there).
   - **Idle and `updated_at` older than ~40 min** ⇒ `send_message` "continue" **once**; if it is still
     stuck next time, tell the user, don't fix it yourself.
   - **Coordination conflict** (migration number, decision number, shared file) ⇒ tell the child that lands
     second to merge `origin/main` and renumber.
4. After each check-in schedule the next one; when nothing is left, `delete_trigger` any leftover
   schedules. A stale schedule firing after the work is finished ⇒ ignore it, don't redo anything.

## 9. Report to the user
After each sprint lands, send a short note: sprint, task count, tests, **migrations (number + DB change
report for the owner to run, if the project uses one)**, new decisions/tech debt, cost, **questions to
decide** (numbered, each with a recommendation), **things to check by hand**. Keep pending questions in
**one numbered list**, never ask twice; when the user answers, open a **small fix session** (§10) to record
docs → decision → code, following the project's change-impact rules.
At the end of the run: a summary table of sprints, migrations in run order, questions still open, and
sprints still blocked with what unblocks them.

## 10. Small fix session (not a sprint)
Same `create_session` mechanism; the prompt states: the owner's decision (verbatim), context + relevant
files, the required order **docs first** → new decision entry (take the highest number **at the moment of
writing**) → shared contracts → code → tests, CI gate, its own branch, push when done, report to @parent.
Pick the model per §6 (usually Opus for business changes, Sonnet for small UI fixes). Two sessions
appending to the same decision log: the one landing second merges and renumbers.

## 11. Don't
- Don't spawn before verifying dependencies in git.
- Don't answer business/permission questions for the owner; never run SQL against a real database.
- Don't switch a child's model mid-run: only when the session is fresh (just finished analyze) **and** the
  user agrees, `interrupt_session` + `archive_session`, then spawn again.
- Don't create PRs or push `main` from the dispatcher; landing the sprint is the child's job.
- Don't exceed the concurrency cap; prefer foundation sprints (that many others depend on) first.
