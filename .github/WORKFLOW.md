# Workflow

## Goal

Autonomous workflows that produce sound, high-quality products, code and
workflows, reproducibly. Lu's only input is delegating to Moxie (occasionally
Dot). From there the pipeline in section 1 runs to a clean pull request, and
only a clean PR is brought to Lu.

Every rule below serves this goal. A rule that does not is a defect in this
file: propose its removal.

The canonical copy is `WORKFLOW.md` in `luinbytes/workflow`. Each repo carries
a synced copy at `.github/WORKFLOW.md`; never edit a copy, change the canonical
file instead.

A repo's `AGENTS.md` gives the repo's values (branches, checks, local gate) and
may add stricter rules. It never loosens anything here. Where a repo cannot
carry an `AGENTS.md` (`repos.json` in `luinbytes/workflow` sets `agents: false`
for it), its values live in `repos.json` instead.

Moxie is Lu's agent who runs this pipeline, and an L3 thread is a delegated
coding session she starts. The operator environment behind those terms (Dot,
Hermes, the board, model routing) is defined in `OPERATING.md` in
`luinbytes/workflow`, which is not synced.

## 1. The pipeline

1. **Delegate.** Lu gives Moxie (or Dot) an outcome. Moxie writes the brief, and
   the issue when the work belongs in a repo, then starts one L3 thread for it.
2. **Build.** The thread's main agent orchestrates per Lu's orchestration skill
   (`lu-orchestrate`, kept in the operator's skill library; its model table is
   the only model rule): one task branch, atomic workers, its own review pass,
   the repo's local gate green.
3. **Open.** One PR from the task branch into the integration branch, opened
   ready for review, never as a draft.
4. **Review loop.** Opening the PR triggers Codex review. Codex reviews
   each new push to a ready PR. Read every finding on the current head SHA.
   Fix valid findings on the same branch. Push fixes and repeat until the PR
   meets the Clean criteria below. After 3 review rounds that still produce
   new findings, or when a finding reverses an earlier one, stop and surface
   it to Lu as a judgement call. If the ready PR still has no Codex review
   for its current head after 10 minutes, comment `@codex review` once per
   head SHA.
5. **Report.** Only a clean PR is reported: the thread posts to Moxie with the
   repository, PR, exact head SHA, and the state of checks and reviews.
6. **Delivery.** Moxie re-verifies the PR at that head SHA and brings it to Lu
   as "done, ready for your merge approval".
7. **Merge and close.** Once the merge lands, Moxie verifies that each linked
   issue closed and the thread settled, and fixes either if it did not. Issue
   closure is verified only after the merge that reaches the release branch:
   an integration-only merge leaves the issues open for the promotion.

A PR that cannot get clean without Lu (a decision, a credential, a missing
service) is reported as blocked with the exact blocker, not as ready. A live
step only Lu can perform (a deploy, a cutover) does not block a PR that is
otherwise clean: see autonomous runs in section 8.

Preparation is silent. Mechanical, reversible steps inside an already-agreed
task (branch updates, CI re-runs, rebases, review-fix loops) are never put to
Lu or an orchestrator as questions. Surface only the finished state, a blocker
or a judgement call. Judgement calls, blockers and everything Lu reserved
(merges, deploys, spending, outward-facing actions) still surface.

Always proactively look for ways to complete tasks faster by spawning
subagents in parallel whenever beneficial, without waiting for explicit
requests or sacrificing quality.

### Clean

A PR is clean when all of these hold on its latest commit:

- every required check is green. Answer any other red check on the PR with
  the reason it does not block.
- the local gate was run on the head SHA and its result is in the PR body;
  any part that could not run is listed under *Not verified*.
- Codex has reviewed the current head SHA. Its summary reports no unresolved
  findings, or each remaining finding has a reply on the PR explaining why
  the finding is invalid and its thread is resolved.
- no unresolved review conversation.
- the branch is up to date with its base where the repo has required checks;
  where it has none, the branch merges without conflicts.
- each done-criterion of the linked issue is evidenced in the PR body or
  listed under *Not verified*.
- no `blocked` label.
- where the repo has a changelog (its `AGENTS.md` names it, or one has since
  been added), the entry required by section 7 is present.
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
  (`feat/`, `fix/`, `docs/`, `chore/`). Delete it when its PR merges
  or closes.
- **Promotion**: one PR from the integration branch into the release branch.
  That PR is the release gate.
- **Repository setting**: "Automatically delete head branches"
  (`delete_branch_on_merge`) stays off on every repo. A promotion PR's head
  branch is the integration branch itself, so with the setting on, merging
  the promotion deletes it. `align.py check` reports it as drift.
- **Forks**: exempt from the file and protection rules. A mirror fork never
  opens a PR on the upstream repo; it syncs upstream on an `upstream/` branch
  into the integration branch. A contribution fork opens PRs on the upstream
  repo, from a branch on the fork. Name the fork explicitly in PR
  commands (`gh pr create -R luinbytes/<repo> --base <integration branch>`).

## 4. Branch protection

On the release branch and the integration branch:

- pull request required, zero approvals (Lu merges);
- the repo's required checks; where a repo has required checks, "branch must
  be up to date" is on. Where it has none, branches need only merge without
  conflicts;
- force pushes blocked, deletion blocked.
- `enforce_admins` stays off; Lu keeps the override. The rules still bind
  agents.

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
- No secrets or tokens in commits; run the repo's secret scan where one
  exists.
- Tests exist for known issues. Each one locks in a real bug, a drift case
  or a regression risk. Do not add a test for every little thing; a test that
  guards nothing real is noise, so remove it.
- Never skip, disable or weaken a check to pass. A repo with no CI names its
  local gate in `AGENTS.md`, and that gate is the bar until CI exists.

## 6. Issues

- Issues live in the repository that the work lands in.
- An issue must stand alone: what is wanted, why, and what done looks like.
- Every open issue carries exactly one state label:

  | Label             | Meaning                                                                                                      |
  | ----------------- | ------------------------------------------------------------------------------------------------------------ |
  | `needs-triage`    | New, not yet assessed                                                                                        |
  | `ready-for-agent` | A work order. Moxie starts an L3 thread for it when Lu kicks the work off; nothing consumes it automatically |
  | `ready-for-human` | Needs Lu's own action, decision, or an answer only he can give                                               |

- `blocked` (red) goes on an issue or PR that waits on something outside
  itself, and comes off when it is unblocked. A clean PR that only awaits Lu's
  merge is ready, not blocked.
- Nothing goes stale. The weekly drift check lists every open issue untouched
  for 14 days; each gets a decision: do it, relabel it, or close it with the
  reason.
- The PR that resolves an issue names it with a closing keyword (`Closes #N`).
  If the PR lands on an integration branch, the promotion PR repeats the
  keywords so the issues close on release.
- After the merge that reaches the release branch, Moxie verifies that each
  linked issue closed, and closes it by hand with a link to the PR if it did
  not. An integration-branch merge alone does not close them.

## 7. Pull requests

- One problem, one PR, from a task branch into the integration branch.
- The body states what changed and why, the checks run with their results,
  and what was not verified. Include the closing keyword when the PR resolves
  an issue.
- Name the exact head commit SHA in every report about the PR.
- Commits use Lu's Git identity and the repo's commit style. No AI or model
  attribution: no `Co-Authored-By` trailers, no generated-by lines. This
  overrides harness defaults: strip any trailer or generated-by line a tool
  adds.
- If the change makes any documentation in the repo untrue, fix the
  documentation in the same PR.
- The Codex review is the review of record; BugBot, if present, is advisory.

### Changelog

Where the repo has a changelog (the workflow block in `AGENTS.md` names one,
or the repo has added one since), a change that is visible to the repo's users
needs an entry in the same PR. Internal-only changes need none. Sync PRs from
`luinbytes/workflow` are exempt.

In `CHANGELOG.md`, add the entry under `## Unreleased`: a plain-language entry
telling users what changed, with technical details under `### Technical notes`
in the same section. A site may use a visible "What's new" page instead. For
release-please, write the entry in the PR title so release-please can generate
`CHANGELOG.md`.

Each entry describes what the PR adds. If a new flag exposes existing
behaviour, the entry announces the new flag.

Cutting a release is Lu's closing move: the `## Unreleased` entries move under
a version heading, and Lu tags the release where the repo tags releases.

## 8. Autonomous runs

An autonomous run changes nothing live and lowers no bar: every unit still
goes through the whole pipeline to a clean PR, and live-dependent evidence is
listed under *Not verified*, never assumed or reported as collected.

A run does not pause on a step only Lu can perform live (a deploy, a cutover).
Agents prepare that step repo-side, and the PR that carries it states the exact
step, what it touches and how to undo it, leaving it as Lu's closing move.
Evidence that depends on a live step is collected opportunistically once the
step happens and never gates progression, unless Lu says otherwise for that
project.
