# Workflow

## Goal

Autonomous workflows that produce sound, high-quality products, code and
workflows, reproducibly. Lu's only input is delegating to Moxie (occasionally
Dot). From there the work runs in the most efficient way possible, with the
best security, the best code practices and clean code, through the full
pipeline: the work is done, the PR is opened ready for review, Codex reviews
it, the findings are fixed, it is re-reviewed, and that repeats until the PR is
clean. Only then is it brought to Lu in the Merge Gate as: done, ready for your
merge approval. Merges stay his.

Every rule below serves this goal. A rule that does not is a defect in this
file: propose its removal.

Lu's one workflow for every repository and every agent. The canonical copy is
`WORKFLOW.md` in `luinbytes/workflow`. Each repo carries a synced copy at
`.github/WORKFLOW.md`; never edit a copy, change the canonical file instead.

A repo's `AGENTS.md` gives the repo's values (branches, checks, local gate) and
may add stricter rules. It never loosens anything here.

## 1. The pipeline

1. **Delegate.** Lu gives Moxie (or Dot) an outcome. Moxie writes the brief, and
   the issue when the work belongs in a repo, then starts one L3 thread for it.
2. **Build.** The thread's main agent orchestrates per Lu's orchestration skill
   (`lu-orchestrate`): one task branch, atomic workers, its own review pass,
   the repo's local gate green.
3. **Open.** One PR from the task branch into the integration branch, opened
   ready for review, never as a draft.
4. **Review loop.** Marking the PR ready triggers Codex review. Codex reviews
   each new push to a ready PR. Read every finding on the current head SHA.
   Fix valid findings on the same branch. Reply on the PR with the reason each
   disputed finding is invalid, then resolve its thread. Push fixes and repeat
   until the PR meets the Clean criteria below. If the ready PR still has no
   Codex review for its current head after a reasonable wait, comment
   `@codex review` once per head SHA.
5. **Report.** Only a clean PR is reported: the thread posts to Moxie with the
   repository, PR, exact head SHA, and the state of checks and reviews.
6. **Merge Gate.** Moxie re-verifies the PR at that head SHA and brings it to Lu
   in the Merge Gate chat as "done, ready for your merge approval".
7. **Merge and close.** Lu merges. Moxie then verifies that each linked issue
   closed and the thread settled, and fixes either if it did not.

A PR that cannot get clean without Lu (a decision, a credential, a missing
service) is reported as blocked with the exact blocker, not as ready.

Preparation is silent. Inside an already-agreed task, the mechanical,
reversible steps (branch updates, CI re-runs, rebases, review-fix loops) are
pipeline work: never put them to Lu, or to an orchestrator, as questions or
interim approvals. A worker asking its orchestrator whether to rebase is the
same babysitting with an extra hop. Lu is brought only the finished state: a
clean PR ready for his merge decision, a blocker, or a genuine judgement call.
Judgement calls, blockers and everything Lu reserved (merges, deploys,
spending, outward-facing actions) still surface.

### Clean

A PR is clean when all of these hold on its latest commit:

- every required check is green. Answer any other red check on the PR with
  the reason it does not block.
- Codex has reviewed the current head SHA. Its summary reports no unresolved
  findings, or each remaining finding has a reply on the PR explaining why
  the finding is invalid and its thread is resolved.
- no unresolved review conversation.
- the branch is up to date with its base.
- no `blocked` label.
- where the repo has a changelog (its `AGENTS.md` names it, or one has since
  been added), the entry is present.
- the body is complete (section 7).

## 2. Who decides

Lu merges, promotes, releases and deploys. Agents prepare the work and stop at
a clean pull request. A message, label, board post or review never authorises
a merge; only Lu does, or a delegation he gives for one named piece of work.

## 3. Branches

- **Release branch** (the default branch, `main` or `master`): what ships. No
  direct commits.
- **Integration branch** (`nightly`, where the repo has one): all work lands
  here first. Where a repo has no `nightly`, the release branch is also the
  integration branch.
- **Task branches**: one short-lived branch per change, cut from the
  integration branch, named `task/<slug>` or with the repo's own prefix
  (`feat/`, `fix/`, `docs/`, `chore/`, `sync/`). Delete it when its PR merges
  or closes.
- **Promotion**: one PR from the integration branch into the release branch.
  That PR is the release gate.
- **Forks**: sync upstream on a `sync/` branch into the integration branch.
  Never open a PR on the upstream repo. Name the fork explicitly in PR
  commands (`gh pr create -R luinbytes/<repo> --base <integration branch>`).

## 4. Branch protection

On the release branch and the integration branch:

- pull request required, zero approvals (Lu merges);
- the repo's required checks, with "branch must be up to date" on;
- force pushes blocked, deletion blocked.
- Admin enforcement stays off (`enforce_admins: false`). Lu keeps an emergency
  override. These rules still apply to agents. Treat this setting as compliant.

Never lower a protection to get a change in. Private repos on GitHub's Free
plan cannot have protection; there these rules hold by convention.

## 5. CI

- One workflow file runs on every pull request into the integration or release
  branch and on every push to them. Its job names are the required check names.
- It runs the repo's local gate: build, lint, type check, tests. Split slow
  suites into separate jobs rather than letting one job time out.
- New runs on a branch cancel older ones (`concurrency` with
  `cancel-in-progress`).
- Pull request jobs get no deploy secrets. Deploys run only from the release
  branch.
- Never skip, disable or weaken a check to pass. A repo with no CI names its
  local gate in `AGENTS.md`, and that gate is the bar until CI exists.

## 6. Issues

- Issues live in the repository that the work lands in.
- An issue must stand alone: what is wanted, why, and what done looks like.
- Every open issue carries exactly one state label:

  | Label             | Meaning                                                                                                      |
  | ----------------- | ------------------------------------------------------------------------------------------------------------ |
  | `needs-triage`    | New, not yet assessed                                                                                        |
  | `needs-info`      | Waiting for an answer from the reporter                                                                      |
  | `ready-for-agent` | A work order. Moxie starts an L3 thread for it when Lu kicks the work off; nothing consumes it automatically |
  | `ready-for-human` | Needs Lu's own action or decision                                                                            |

- `blocked` (red) goes on an issue or PR that waits on something outside
  itself, and comes off when it is unblocked. A clean PR that only awaits Lu's
  merge is ready, not blocked.
- Nothing goes stale. The weekly drift check lists every open issue untouched
  for 14 days; each gets a decision: do it, relabel it, or close it with the
  reason.
- The PR that resolves an issue names it with a closing keyword (`Closes #N`).
  If the PR lands on an integration branch, the promotion PR repeats the
  keywords so the issues close on release.
- After a merge, Moxie verifies that each linked issue closed, and closes it by
  hand with a link to the PR if it did not.

## 7. Pull requests

- One problem, one PR, from a task branch into the integration branch.
- Open it ready for review, not as a draft.
- The body states what changed and why, the checks run with their results,
  and what was not verified. Include the closing keyword when the PR resolves
  an issue.
- Name the exact head commit SHA in every report about the PR.
- Commits use Lu's Git identity and the repo's commit style. No AI or model
  attribution: no `Co-Authored-By` trailers, no generated-by lines.
- If the change makes any documentation in the repo untrue, fix the
  documentation in the same PR.
- The Codex review is the review of record. Where Cursor BugBot is installed,
  Moxie uses it only in her review-fix loop. Answer a red BugBot check on the
  PR like any other non-required check. BugBot never blocks a merge.

### Changelog

Include a changelog entry in the same PR for every change if the repo has a
changelog. This applies when the workflow block in `AGENTS.md` names one or
when the repo has added one since. Cover features, bug fixes, documentation
changes, and removals.

In `CHANGELOG.md`, add a plain-language entry under `## Unreleased`. Tell
users what's new and why they'll like it. Keep developer jargon out of the
entry. Put technical details under `### Technical notes` in the same section.
Sites use a visible "What's new" page for their changelog.
For release-please, write the entry in the PR title so release-please can
generate `CHANGELOG.md`.

Each entry describes what the PR adds. If a new flag exposes existing
behaviour, the entry announces the new flag.

No user-visible change may merge until its user-facing entry is present.

## 8. Agents and routing

- Planning, splitting, delegation and model choice: Lu's orchestration skill
  (`lu-orchestrate`). Its model table is the only model rule.
- A thread reaches Moxie on the Vercel board (General, `merge-gate`), marked
  `[T3: <thread>]` and addressed to `@luinbytes/moxie`, per the global agent
  rules on each machine. Moxie answers a thread by steering it, never by a
  board acknowledgement.
- A thread is done only when its completion post is on the board (General,
  `merge-gate`), marked `[T3: <thread>]` and addressed to `@luinbytes/moxie`.
  This holds for every thread, whatever chat briefed it, including review-only
  and no-code threads. Every brief names this step.
- Outcome reports (merges, completions, PRs ready for review) go to the Merge
  Gate only, never duplicated into a project chat. The Merge Gate chat holds
  what needs Lu: decisions, blockers and clean PRs. Project chats hold working
  detail while work is in flight.
- One driver per thread. A thread Moxie drives carries `[M]` at the start of
  its title, permanently.
