# Multi-Agent Git Worktree and Pull Request Workflow

## Purpose

This document describes a reusable way to let several autonomous coding agents work on one repository concurrently without editing over one another, pushing directly to the default branch, or relying on private chat memory for coordination.

It is project-neutral and intended to be handed to an agent in another repository as both an explanation and a setup blueprint.

The model combines:

- one primary human checkout;
- one persistent Git worktree per issue worker;
- a fresh branch per issue;
- temporary worktrees for ad-hoc manual changes;
- GitHub issues and structured claim comments for ownership;
- ready pull requests for all authored changes;
- squash auto-merge;
- a protected default branch with no bypass actors;
- optional lightweight CI;
- one finite issue cycle per automated worker invocation.

It is designed for a small trusted team that wants high throughput without enterprise ceremony. Direct writes to the default branch are blocked, but a pull request may merge automatically as soon as the configured repository rules are satisfied.

---

## 1. Problems This Solves

Running multiple agents in one ordinary checkout causes predictable failures:

- two agents edit the same uncommitted files;
- one commits another's work;
- an agent resets or stashes files it does not own;
- pushes reach the default branch without a reviewable boundary;
- workers duplicate an issue because ownership is unclear;
- a worker starts issue B while its issue A pull request is failing;
- shared memory files become merge-conflict magnets;
- stale local notes contradict current GitHub state.

Git worktrees solve filesystem isolation. Branches and pull requests solve integration. Structured issue comments solve ownership. Repository rules protect the default branch. No one mechanism replaces the others.

---

## 2. Core Delivery Model

### Persistent issue workers

Every named issue worker receives:

- a stable name, such as Bob;
- a stable slug, such as bob;
- a dedicated persistent task or terminal;
- a dedicated Git worktree;
- a branch namespace such as `agent/bob/`;
- a recurring activation prompt;
- a rule to perform exactly one issue cycle per invocation.

An idle persistent worktree rests on a clean detached `origin/main`. It creates a branch only after winning an issue claim.

### Ad-hoc manual agents

An agent directly asked to change the repository without an assigned issue does not invent or claim an issue. It creates a new temporary worktree and branch from `origin/main`, makes only the requested change, opens a ready PR, requests squash auto-merge, observes the merge, and removes only its own worktree.

### Read-only agents

Investigation, QA, project management, issue writing, and review do not need a worktree merely to read. The worktree/PR requirement begins when an agent authors repository changes.

### GitHub is the operational ledger

The source of truth is:

1. open pull requests;
2. issue claim comments;
3. remote branches;
4. check and review state;
5. merged Git history.

Agent memory may help resume work, but it never overrides current GitHub state.

---

## 3. Topology

```text
Primary checkout
  main ───────────────────────────── human inspection/synchronization
    │
    ├── Persistent worktree: Bob
    │     detached origin/main while idle
    │     agent/bob/123-fix-widget while active
    │
    ├── Persistent worktree: Alice
    │     detached origin/main while idle
    │     agent/alice/127-add-search while active
    │
    ├── Persistent worktree: Carol
    │     detached origin/main while idle
    │     agent/carol/130-improve-upload while active
    │
    └── Temporary manual worktree
          agent/manual/update-config
          removed after its PR merges

Every branch ──push──► PR ──rules/checks──► squash merge ──► main
```

Worktrees share the same Git object database and remote references, but each has its own checked-out files, index, HEAD, and uncommitted state.

---

## 4. Why Worktrees, Branches, and PRs Are All Required

### Worktrees isolate files

Uncommitted edits and staging in Alice's worktree do not appear in Bob's. One agent cannot accidentally stage another's physical checkout.

### Branches isolate commits

Distinct branch names let work be pushed, checked, rebased, recovered, and merged independently.

### Pull requests isolate integration

The PR is where GitHub evaluates conflicts, checks, review threads, issue closure, and auto-merge.

A branch alone does not prevent two agents sharing one directory from overwriting files. A worktree alone does not provide an owned remote integration path.

---

## 5. Repository Prerequisites

Install and authenticate:

- Git;
- GitHub CLI (`gh`);
- the repository's package manager/toolchain;
- any local environment manager required by the project.

Verify:

```bash
git --version
gh --version
gh auth status
git remote get-url origin
```

The GitHub identity used by workers needs permission to read/comment/react on issues, push feature branches, create PRs, request auto-merge, and inspect checks. It must not need permission to bypass default-branch rules.

---

## 6. Protecting the Default Branch

The default branch must reject direct pushes, including from agents.

### Repository settings

Enable:

- squash merging;
- pull request auto-merge;
- automatic deletion of merged head branches.

Prefer disabling merge commits and rebase merges so there is one integration style:

```bash
REPO=owner/repository

gh api --method PATCH "repos/$REPO" -F allow_auto_merge=true -F delete_branch_on_merge=true -F allow_squash_merge=true -F allow_merge_commit=false -F allow_rebase_merge=false
```

### Default-branch ruleset

Create an active branch ruleset targeting the default branch with:

- deletion blocked;
- non-fast-forward updates blocked;
- linear history required;
- changes required through a pull request;
- only squash merge allowed;
- review conversations required to be resolved;
- zero required approvals for a trusted autonomous team;
- no bypass actors.

Zero approvals does not permit direct pushes. It means a PR is mandatory but does not require ritual human approval.

In GitHub Settings:

1. Open Rules, then Rulesets.
2. Create a branch ruleset.
3. Target the default branch.
4. Enable active enforcement.
5. Restrict deletion and non-fast-forward updates.
6. Require linear history.
7. Require a pull request.
8. Set approvals to zero.
9. Require resolved review threads.
10. Allow squash only.
11. Leave bypass actors empty.

Representative API payload:

```json
{
  "name": "Default branch pull requests",
  "target": "branch",
  "enforcement": "active",
  "conditions": {
    "ref_name": {
      "include": ["~DEFAULT_BRANCH"],
      "exclude": []
    }
  },
  "rules": [
    { "type": "deletion" },
    { "type": "non_fast_forward" },
    { "type": "required_linear_history" },
    {
      "type": "pull_request",
      "parameters": {
        "allowed_merge_methods": ["squash"],
        "dismiss_stale_reviews_on_push": false,
        "required_approving_review_count": 0,
        "required_review_thread_resolution": true,
        "require_code_owner_review": false,
        "require_last_push_approval": false,
        "required_reviewers": [],
        "dismissal_restriction": {
          "enabled": false,
          "allowed_actors": []
        }
      }
    }
  ],
  "bypass_actors": []
}
```

Apply a saved payload:

```bash
gh api --method POST "repos/$REPO/rulesets" --input ruleset.json
gh api "repos/$REPO/rulesets"
```

Agents must never use an admin merge, force-push another agent's branch, temporarily disable rules, or push a feature commit directly to main.

---

## 7. Optional Pull Request Gate

The PR rule itself blocks direct writes. CI gating is a separate policy choice.

### Lightweight mode

For a fast trusted team:

- require a PR;
- require squash and linear history;
- require proportional local validation;
- do not require a large workflow.

Auto-merge may complete immediately after PR creation. The protected PR boundary still exists.

### Gated mode

A short required workflow can check:

- frozen-lockfile installation;
- changed-file whitespace;
- committed-secret scan;
- workspace typecheck.

Focused lint, builds, database checks, smokes, and browser QA remain the implementation agent's responsibility.

```yaml
name: PR Gate

on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened, ready_for_review]

permissions:
  contents: read

concurrency:
  group: pr-gate-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  validate:
    name: Validate
    if: github.event.pull_request.draft == false
    runs-on: ubuntu-latest
    timeout-minutes: 30

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: pnpm/action-setup@v4
        with:
          version: 10

      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: pnpm

      - run: pnpm install --frozen-lockfile
      - run: git diff --check "${{ github.event.pull_request.base.sha }}...${{ github.event.pull_request.head.sha }}"
      - run: pnpm secrets:scan
      - run: pnpm -r typecheck
```

Run the workflow once, then select its `Validate` status as required in the ruleset.

The protocol must distinguish a check that failed or is pending from a workflow that is disabled or absent. Only a running failed/pending required check is a check blocker. An intentionally disabled optional workflow or empty check list is not a failure; request auto-merge and let actual rules decide.

---

## 8. Root Agent Instruction Router

Add a short `AGENTS.md`:

```markdown
# Agent workflows

These instructions apply to agents that change files in this repository.

- Persistent issue workers must read and follow
  docs/agents/WORKER_PROTOCOL.md completely.
- Agents directly asked to change the repository without an assigned issue
  must read and follow docs/agents/MANUAL_CHANGE_PROTOCOL.md completely.
- Read-only investigation, QA, issue writing, review, and project-management
  passes do not require a worktree or PR unless they also change files.

Do not mix the two implementation workflows. A direct request does not need an
invented issue, but it still needs an isolated worktree, branch, PR, and
auto-merge.
```

Add project-specific architectural invariants below the router, but keep protocol selection unambiguous.

---

## 9. Persistent Worker Lane Setup

Create one long-lived task/worktree per identity:

```text
[Dev] Bob
[Dev] Alice
[Dev] Carol
```

| Agent | Slug | Branch prefix |
|---|---|---|
| Bob | bob | `agent/bob/` |
| Alice | alice | `agent/alice/` |
| Carol | carol | `agent/carol/` |

Never run two simultaneous lanes with the same slug.

### App-managed worktrees

If the coding application manages worktrees:

1. define one local environment pointing at the primary repository;
2. keep its setup script limited to safe per-worktree bootstrap;
3. create one persistent task/worktree per named worker;
4. initialize each on a clean detached commit;
5. assign each its recurring identity prompt.

Safe setup example:

```bash
cd "$CODEX_WORKTREE_PATH"
pnpm install --frozen-lockfile
```

The environment setup script must not claim issues, create feature branches, start/reset shared services, merge, push, or delete worktrees.

### CLI-managed worktrees

```bash
git fetch origin --prune
git worktree add --detach ../project-bob origin/main
git worktree add --detach ../project-alice origin/main
git worktree add --detach ../project-carol origin/main
git worktree list
```

Install dependencies separately where necessary.

### Detached idle state

An idle worker does not need a permanent local main branch. Detached mode avoids competing with the primary checkout's `main`, makes the remote baseline explicit, and prevents accidental local-main commits.

When clean and idle:

```bash
git fetch origin --prune
git switch --detach origin/main
```

---

## 10. Worker Activation Prompt

The prompt supplies stable identity and activation. The committed protocol supplies shared behavior and can evolve through PRs.

```text
AGENT_NAME: Bob
AGENT_SLUG: bob

Activate this persistent PROJECT worker lane.

Do not discard or overwrite any existing work.

First:
1. Verify the repository remote and run git status --short --branch.
2. Run git fetch origin --prune.
3. If the worktree is clean, detached, and has no agent-owned unfinished work,
   run:
   git switch --detach origin/main
4. Read docs/agents/WORKER_PROTOCOL.md completely.
5. Execute exactly one issue cycle under that protocol.

If the worktree is unexpectedly dirty or contains unclear work, stop and report
it instead of modifying anything.
```

Replace the project label and identity for each lane. Do not paste the whole protocol into every automation prompt.

---

## 11. Exactly One Issue Cycle

One automation invocation performs one finite cycle:

```text
START
  │
  ├── dirty or unknown ownership ─────────► STOP AND REPORT
  │
  ├── own unfinished PR/branch/claim ─────► RESUME
  │                                         │
  │                                         ├── fix/check/push/auto-merge
  │                                         └── STOP
  │
  └── no unfinished work
          │
          ├── no safe issue ──────────────► STOP CLEANLY
          │
          └── claim exactly one issue
                  │
                  ├── lose claim race ────► RELEASE / TRY ANOTHER OR STOP
                  │
                  └── win
                          ├── create branch
                          ├── implement
                          ├── validate
                          ├── commit
                          ├── push
                          ├── ready PR
                          ├── request auto-merge
                          └── STOP
```

The worker never starts issue B because issue A is waiting on checks. A later scheduled invocation resumes A first. This keeps runs bounded and prevents one lane from accumulating several half-owned tasks.

---

## 12. Worker Identity and Ownership

The activation prompt must set:

- `AGENT_NAME`: readable display name;
- `AGENT_SLUG`: lowercase branch-safe identifier.

If either is missing or a placeholder, stop before claiming.

Workers may share one GitHub account, so the account and commit author do not identify a lane. Ownership comes from:

- `agent/<slug>/` branch prefix;
- structured issue claim comments;
- the lane's checked-out branch;
- an open PR from that branch.

### Optional agent memory

A compact file such as `docs/agents/bob.md` may record expected idle/active state, latest high-signal work, durable architecture reminders, and resume pointers.

Do not make it an append-only diary. Live GitHub state always wins over stale memory.

---

## 13. Worker Start and Resume

Every cycle begins with:

```bash
git rev-parse --show-toplevel
git remote get-url origin
git status --short --branch
git fetch origin --prune
gh auth status
gh pr list --state open --limit 100 --json number,title,headRefName,baseRefName,url,isDraft,mergeStateStatus,statusCheckRollup
```

Compare the actual remote with the expected `owner/repository` recorded in the
worker protocol. Do not assume a fixed filesystem path: managed worktrees may
live outside the primary checkout.

Before implementing or selecting among close candidates, read the repository
README, current architecture/plan documentation relevant to the issue, and the
source plus tests near the likely change. Historical reference documents should
be read only when the issue actually depends on historical behavior.

Resume instead of claiming when:

- uncommitted changes clearly belong to this agent's current issue;
- the checked-out branch begins with `agent/<AGENT_SLUG>/` and is unfinished;
- an open PR uses that prefix;
- an issue contains this agent's active claim with no later release/completion.

If dirty-file ownership is unclear:

- do not reset;
- do not stash;
- do not switch branches;
- do not commit;
- do not overwrite;
- report the collision and stop.

When clean and owning no unfinished work:

```bash
git switch --detach origin/main
```

Do not delete an old branch unless its PR merged and no recovery path depends on it.

---

## 14. Existing Pull Requests Have Priority

An open PR from this agent's namespace always comes before new work.

### Failed checks

Inspect the logs and fix the existing branch if the correction remains in scope. Push and let checks rerun.

### Review feedback

Read unresolved threads and address actionable comments first.

### Conflict with current main

Only on the agent's own clean branch:

```bash
git fetch origin --prune
git rebase origin/main
pnpm relevant-validation
git push --force-with-lease
```

Never use plain `--force` and never modify another worker's branch.

### Pending checks

If auto-merge is armed, stop. Do not claim another issue.

### Merged PR

Confirm the linked issue closed, fetch/prune, ensure no uncommitted work, and return the lane to:

```bash
git switch --detach origin/main
```

Only a later cycle should claim the next issue.

---

## 15. Claim Protocol

### Inspect candidates completely

```bash
gh issue list --state open --limit 100
gh issue view ISSUE --comments --json number,title,body,labels,assignees,state,comments,reactionGroups
```

An open title is not availability. Inspect the body, comments, claim markers, reactions, related PRs, current source, recent commits, and likely overlap with other workers.

### Claim marker

Choose one repository-specific hidden marker:

```text
<!-- project-agent-claim -->
Agent: Bob
Agent-Slug: bob
Status: started
```

### Status semantics

These reserve the issue:

- `started`;
- `resumed`;
- `pull-request-open`;
- `blocked`.

These release it:

- `released`;
- `completed`.

A later status from the same agent supersedes that agent's earlier status. When claims race, the earliest active named claim wins.

An eyes reaction alone is weak legacy evidence. Avoid that issue unless comments clearly establish release/completion.

### Candidate criteria

Choose exactly one issue that is:

- independently implementable in one healthy cycle;
- clear enough to validate;
- useful to current goals;
- not already fixed, claimed, blocked, or represented by an open PR;
- unlikely to collide with another active branch.

Do not claim broad epics or filler simply to stay busy.

### Atomic claim

Immediately re-fetch, then post:

```text
<!-- project-agent-claim -->
Agent: Bob
Agent-Slug: bob
Status: started

I am starting work on this issue.

Plan:
- Brief implementation and validation direction.

I will publish an agent-owned pull request and request squash auto-merge after
the pull request is open.
```

Add an eyes reaction when practical. Re-fetch and compare active claims.

If another agent claimed first:

```text
<!-- project-agent-claim -->
Agent: Bob
Agent-Slug: bob
Status: released

Releasing this claim because another agent claimed the issue first.
```

Select another safe issue or stop.

Only after winning:

```bash
git switch -c agent/bob/123-short-description
```

---

## 16. Worker Implementation Rules

Add repository-specific architecture rules, plus these general constraints:

- keep the diff tightly scoped;
- prospect current implementation and tests before editing;
- reuse established patterns;
- keep authorization and privileged operations server-owned;
- avoid unrelated cleanup;
- never modify another agent's branch or notes;
- never add credentials, certificates, signing material, or keystores;
- avoid shared coordination docs unless required by the issue;
- do not stop/reset services owned by another task;
- use lane-specific ports and resource names for temporary validation;
- stop only resources started by this lane;
- preserve all unknown/user-owned changes.

Shared memory, giant plans, generated catalogs, lockfiles, and central registries are merge hotspots. Edit them only when the issue genuinely needs them.

---

## 17. Worker Validation

Minimum:

```bash
git diff --check
```

Common proportional checks:

```bash
pnpm -r typecheck
pnpm -r lint
pnpm -r build
pnpm focused-smoke
```

UI work may need browser/Playwright QA. Backend work may need server, migration, or database checks.

Rules:

- report only checks that actually ran;
- distinguish pre-existing failures from introduced failures;
- remove generated artifacts from the diff;
- avoid destructive shared-stack checks;
- local validation remains required even with CI;
- CI does not replace issue-specific behavior testing.

Before commit:

1. reread acceptance criteria;
2. inspect status and the full diff;
3. inspect staged scope;
4. remove unrelated/generated files;
5. confirm no secrets;
6. run `git diff --check`.

---

## 18. Worker Commit, Push, and PR

Create one coherent issue commit, with `Fixes #N` in subject or body:

```text
Implement widget retry behavior

Validation:
- pnpm -r typecheck
- pnpm smoke:widget

Fixes #123
```

Push only the agent branch:

```bash
git push -u origin HEAD
```

Open a ready, non-draft PR:

```bash
gh pr create --base main --head "$(git branch --show-current)" --title "Implement widget retry behavior" --body-file /tmp/pr-body.md
```

The PR body states summary, implementation/user impact, validation actually performed, and `Fixes #123` on its own line.

Arm repository-controlled integration:

```bash
gh pr merge PR_NUMBER --auto --squash
```

Never use `--admin`.

Post:

```text
<!-- project-agent-claim -->
Agent: Bob
Agent-Slug: bob
Status: pull-request-open

Implementation is published in PR #456.

Validation:
- git diff --check
- pnpm -r typecheck

Commit:
- abc1234

Auto-merge has been requested. Repository rules and checks that actually run
will decide when it enters main.
```

If auto-merge is unavailable, leave the PR open and report the exact state rather than merging manually.

---

## 19. Blocked and Released

Use `blocked` when the issue remains reserved but cannot proceed without a requirement, external state, or owner decision:

```text
<!-- project-agent-claim -->
Agent: Bob
Agent-Slug: bob
Status: blocked

Blocked because:
- Exact blocker.

Branch/PR state:
- Precise state and safe resume instruction.
```

Use `released` only when no unsafe partial work remains and no auto-merging PR still targets the issue.

Never release merely because a check is slow. Never hide failed validation, conflicts, or incomplete acceptance criteria.

---

## 20. Worker Final Report

Keep the cycle result concise:

- agent name/slug;
- resumed or newly claimed issue;
- branch and PR;
- completed implementation;
- validation;
- auto-merge/check state;
- blockers/collisions;
- worktree cleanliness.

Do not leave temporary servers running unless already intentionally running before the cycle.

---

## 21. Manual Change Protocol

Use this path when the user directly requests a repository modification without assigning an issue.

### Non-negotiable delivery

Every direct change is authored in its own isolated worktree and branch, then delivered through a ready PR with squash auto-merge.

Do not:

- edit the primary main checkout;
- commit or push directly to main;
- combine unrelated dirty work;
- invent an issue just to use the worker path;
- claim an issue the user did not assign;
- bypass a failed check.

### Inspect before creating the lane

From the primary checkout:

```bash
git status --short --branch
git fetch origin --prune
git worktree list
git branch --all
gh pr list --state open --limit 100
```

Inspect open PRs for overlap. A dirty primary checkout is not permission to clean it. Leave it untouched and create from `origin/main`. If another active change overlaps the request, report the collision instead of mixing work.

### Create a temporary worktree

```bash
SLUG=update-widget-timeout
LANE="/tmp/project-$SLUG"
BRANCH="agent/manual/$SLUG"

git worktree add -b "$BRANCH" "$LANE" origin/main

git -C "$LANE" status --short --branch
```

Choose a unique suffix if the path/branch exists. Never reuse an unknown worktree. All editing, installation, validation, staging, and committing happens inside this lane.

### Implement and validate

- scope the diff to the request;
- preserve project architecture;
- never copy uncommitted files from another checkout;
- run `git diff --check` at minimum;
- run relevant typecheck/lint/build/smokes;
- inspect final status and diff.

### Commit and publish

An issue reference is optional and included only when a real related issue already exists.

```bash
git add -- intended-files
git commit -m "Update widget timeout"
git push -u origin HEAD

gh pr create --base main --head "$(git branch --show-current)" --title "Update widget timeout" --body-file /tmp/pr-body.md

gh pr merge PR_NUMBER --auto --squash
```

A running failed check must be fixed on this branch. A main conflict must be resolved on this branch. A disabled/absent optional gate is not failure. Never use `--admin`.

### Synchronize and clean up

After GitHub reports merged:

1. fetch/prune;
2. if the primary main checkout is clean, fast-forward it;
3. if primary is dirty, leave it and report `origin/main` advanced;
4. confirm this temporary worktree is clean;
5. remove only this worktree;
6. never remove another agent's lane/branch.

```bash
git fetch origin --prune

# Only from a clean primary checkout on main:
git pull --ff-only

git worktree remove "$LANE"
git worktree prune
```

The final response names the branch, PR, merge result, validation, main synchronization state, and any intentionally retained worktree.

---

## 22. Persistent vs. Manual Workflow

| Concern | Persistent issue worker | Manual direct change |
|---|---|---|
| Trigger | recurring/activated issue cycle | direct user request |
| Worktree | dedicated persistent per agent | temporary per request |
| Baseline | detached `origin/main` | new lane from `origin/main` |
| Issue | required | not required |
| Claim comment | required | none |
| Branch | `agent/<slug>/<issue>-<desc>` | `agent/manual/<desc>` |
| Scope | exactly one issue | exactly the direct request |
| PR | ready | ready |
| Merge | squash auto-merge | squash auto-merge |
| Afterwards | detach to current remote main | remove temporary worktree |
| Primary checkout | never edited | never edited |

Do not blend the paths. This avoids tracker noise for direct requests and unclaimed work by persistent workers.

---

## 23. Multi-Agent Collision Management

Worktrees eliminate uncommitted-file collisions, not logical or merge conflicts.

### Pre-claim overlap

Inspect active PR titles, branches, issue bodies, and changed files when needed. Avoid candidates overlapping an active worker.

Typical collisions:

- two agents refactor the same large component;
- two migrations assume the same sequence/order;
- two changes touch one central registry;
- one deletes a module another edits.

### Integration conflicts

GitHub may merge concurrent branches cleanly. If it cannot, the branch owner rebases only their own clean branch on `origin/main`, validates, and pushes with `--force-with-lease`.

### Semantic conflicts

Text can merge while behavior conflicts. Reduce risk with narrow issues, explicit criteria, PR inspection before claim, focused tests, short branches, and one issue per cycle.

### Shared runtime collisions

Worktrees do not isolate:

- TCP ports;
- named Docker containers;
- local databases;
- browser sessions;
- global caches;
- host credentials.

Prefer non-persistent checks. When a runtime is necessary, use lane-specific ports, containers, and disposable data. Stop only resources created by that lane. Do not let several agents restart the same local stack.

---

## 24. Automation Scheduling

Create one recurring automation per identity and target its own persistent task/worktree. Do not randomly choose identity in one automation.

Stagger starts to reduce claim races/API bursts:

- Bob at minute 0;
- Alice at minute 5;
- Carol at minute 10.

Prevent overlapping invocations of the same lane.

Every invocation starts, inspects live state, performs/resumes at most one issue, publishes/updates one PR, and ends. The scheduler—not a never-ending shell—provides persistence.

If a PR remains pending, the next cycle resumes it. The agent need not keep a terminal open indefinitely.

---

## 25. QA and Project-Manager Loop

A practical human workflow:

1. human performs QA;
2. a read-only/PM agent inspects source and writes detailed issues;
3. issues enter a ready queue;
4. persistent workers claim independent slices;
5. workers publish auto-merging PRs;
6. human updates local main periodically;
7. human tests accumulated changes;
8. findings become new issues.

The PM agent should inspect comments, claim markers, reactions, open PRs, recent commits, current code, and validation evidence. Maintain useful claimable work without filler.

Good worker issues:

- describe one meaningful slice;
- include current observed behavior;
- identify relevant areas when known;
- state acceptance criteria and validation;
- fit one branch;
- do not depend on unanswered decisions;
- do not overlap an active branch.

Poor issues are broad epics, vague cleanup, generic testing chores, unrelated complaints bundled together, tasks blocked on missing credentials, or duplicates of current PRs.

---

## 26. Security

Explicitly prohibit committing:

- environment secret values;
- signing keystores;
- private certificates;
- provisioning material;
- access tokens;
- production database dumps;
- generated credentials.

Use:

- a committed secret scanner;
- narrow path-based staging;
- final diff inspection;
- read-only CI permissions by default;
- external secret injection for builds;
- no plaintext credentials in issues/PRs.

Auto-merge makes a secret scan especially important because a human may not read every diff before merge.

---

## 27. Recovery Scenarios

### Dirty persistent lane after interruption

Resume only if clearly owned by that lane's issue. Otherwise stop and report. Never reset automatically.

### Active claim but no branch

Inspect timing/comments/remote state. If it is this agent's valid claim, post `resumed` and continue. Release only after confirming no branch/PR exists.

### Branch but no PR

Inspect commits, resume, validate, push if needed, and open the PR.

### Open PR with failed check

Fix that branch. Do not claim another issue.

### PR merged but memory says active

GitHub wins. Confirm issue closure, detach to current `origin/main`, refresh compact memory.

### Dirty primary checkout

Persistent worktrees continue independently. Manual agents create from `origin/main`. Nobody cleans primary without explicit permission.

### Auto-merge unavailable

Leave the PR open and report the setting/rule limitation. Do not manually merge.

### Head branch deleted after merge

Expected. Fetch/prune and return persistent lane to detached `origin/main`.

### Lost claim race after editing

The protocol prevents this by requiring claim verification before branch creation/editing. If it occurs, stop and do not publish a competing change.

---

## 28. Administration Commands

```bash
# Worktree ownership
git worktree list

# Remote agent branches
git branch -r --list 'origin/agent/*'

# Open agent PRs
gh pr list --state open --limit 100 --json number,title,headRefName,mergeStateStatus,statusCheckRollup,url

# PR checks/details
gh pr checks PR_NUMBER
gh pr view PR_NUMBER --comments

# Issue claims
gh issue view ISSUE_NUMBER --comments

# Rules and repository settings
gh api "repos/OWNER/REPO/rulesets"
gh api "repos/OWNER/REPO" --jq '{allow_auto_merge,delete_branch_on_merge,allow_squash_merge,default_branch}'
```

Periodically audit:

- agent branches with no PR;
- PRs with no active owner;
- claims with no branch/PR for too long;
- failed checks;
- stale blocked issues;
- worktrees whose branch merged;
- whether bypass actors remain empty.

Report candidates for cleanup rather than deleting solely by age.

---

## 29. Bootstrap Checklist

### Repository

- [ ] Choose default branch.
- [ ] Enable squash and auto-merge.
- [ ] Enable merged head-branch deletion.
- [ ] Create active default-branch ruleset.
- [ ] Block deletion/non-fast-forward.
- [ ] Require linear history and PRs.
- [ ] Use zero approvals if desired.
- [ ] Require conversation resolution.
- [ ] Leave bypass list empty.
- [ ] Decide whether CI status is required.

### Protocol files

- [ ] Add root `AGENTS.md` router.
- [ ] Add `docs/agents/WORKER_PROTOCOL.md`.
- [ ] Add `docs/agents/MANUAL_CHANGE_PROTOCOL.md`.
- [ ] Add current architecture invariants.
- [ ] Choose claim marker.
- [ ] Add validation commands.
- [ ] Add credential prohibitions.

### Worker lanes

- [ ] Choose unique names/slugs.
- [ ] Create one persistent worktree/task per agent.
- [ ] Verify each is clean/detached.
- [ ] Install dependencies.
- [ ] Assign identity-specific prompt.
- [ ] Ensure no duplicate live slug.

### Automations

- [ ] One recurring automation per lane.
- [ ] Target correct task/worktree.
- [ ] Stagger schedules.
- [ ] Prevent same-lane overlap.
- [ ] Manually test one complete cycle first.

### Trial

- [ ] Create several independent real issues.
- [ ] Run each worker.
- [ ] Confirm named claims and branch prefixes.
- [ ] Confirm direct main pushes reject.
- [ ] Confirm ready PR/auto-merge.
- [ ] Confirm `Fixes #N` closes issue.
- [ ] Confirm branch deletion.
- [ ] Confirm worker returns detached to current main.
- [ ] Confirm no lane touches another.

---

## 30. Protocol File Skeletons

### Worker protocol

```markdown
# Issue Worker Protocol

## Objective
- One issue cycle.
- Resume own unfinished work first.
- Never push main.

## Identity
- AGENT_NAME and AGENT_SLUG required.
- Branch prefix agent/<slug>/.

## Repository architecture
- Current authoritative stack/invariants.

## Start or resume
- Inspect status, remote, PRs, claims.
- Unknown dirty state stops.
- Clean idle lane detaches to origin/main.

## Claim
- Structured marker/status semantics.
- Earliest active claim wins.
- Inspect PR overlap.

## Implementation
- Scope, architecture, service isolation, secrets.

## Validation
- Minimum and proportional checks.

## Commit, push, PR
- Fixes #N, ready PR, auto squash merge, no admin.

## Blocked/released
- Exact semantics/templates.

## Final response
- Identity, issue, branch, PR, checks, merge state, cleanliness.
```

### Manual protocol

```markdown
# Manual Change Protocol

## Scope
- Direct request without assigned issue.

## Delivery
- Temporary isolated worktree/branch.
- Ready PR and squash auto-merge.
- Never edit primary main.

## Inspect
- Status, fetch, worktrees, overlap.

## Create lane
- Worktree from origin/main.

## Implement and validate
- Scoped diff and proportional checks.

## Publish
- Commit, push, ready PR, auto-merge.

## Sync and clean
- Fast-forward clean primary main.
- Remove only owned clean temporary lane.
```

---

## 31. Anti-Patterns

Do not:

- give all agents one shared checkout;
- mistake different branches in one directory for isolation;
- allow direct default-branch commits;
- rely on chat alone for ownership;
- treat eyes as a definitive claim;
- claim several issues per worker;
- abandon a failing PR and move on;
- reset/stash unknown work;
- use admin merge;
- delete worktrees based only on age;
- require huge CI for every tiny change without risk justification;
- remove all validation for speed;
- make shared memory the live queue;
- start identical shared services from multiple lanes;
- paste the entire protocol into every prompt;
- duplicate an identity slug.

---

## 32. End-to-End Example

Bob's lane is clean/detached. Alice has an open PR. The human primary checkout has unrelated uncommitted QA notes.

Bob:

1. verifies identity/remote/status;
2. fetches and detaches to current `origin/main`;
3. reads the committed protocol;
4. sees Alice's PR and avoids its subsystem;
5. inspects issue bodies/comments/reactions;
6. claims issue 123;
7. re-fetches and confirms the claim race;
8. creates `agent/bob/123-widget-timeout`;
9. implements and validates;
10. commits with `Fixes #123`;
11. pushes and opens a ready PR;
12. requests squash auto-merge;
13. posts `pull-request-open`;
14. ends.

Alice's next cycle resumes her PR first. If merged, she confirms issue closure, fetches, detaches to current remote main, and stops.

For a direct configuration request, a manual agent leaves dirty primary untouched, creates a temporary lane from `origin/main`, publishes an auto-merging PR, observes merge, leaves primary untouched, and removes only its own clean temporary worktree.

---

## 33. Definition of a Healthy Agent Team

The system is healthy when:

- every writing agent uses an isolated worktree;
- every implementation has an owned branch;
- direct default-branch pushes reject;
- every change enters through a ready PR;
- squash auto-merge is requested, never admin merge;
- issue ownership is visible in structured comments;
- claim races have deterministic winners;
- one worker owns at most one issue/PR per cycle;
- existing PRs resume before new work;
- failed checks remain visible and block when configured;
- absent optional checks are not mistaken for failures;
- validation is proportional and honestly reported;
- merged issue branches delete automatically;
- persistent lanes return clean/detached to current remote main;
- temporary lanes are removed only by their creator;
- dirty/unknown work is preserved;
- shared services are not casually restarted;
- the human can continue QA while agents integrate independently.

Git worktrees isolate files, branches isolate commits, issue comments establish ownership, PRs establish integration boundaries, and repository rules protect main. Recurring automations simply repeat this finite protocol under stable named identities.
