---
name: dev-rules
description: >-
  A unified standard for executing engineering tasks in projects: scope boundaries,
  worktree/branch safety, product-visible-first implementation, minimal complexity,
  performance by design, tests and E2E without unnecessary harnesses,
  UI/UX skill routing and visual checks,
  code review, checks, subagents, Git, draft/ready PRs, and handoff. Use before changing
  code, configuration, CI, Git history, or delivery state, when reviewing completed
  changes or auditing a codebase, accessing
  external project systems, applying init, audit, migrate, or update actions to
  project-work rules, or conducting engineering investigations and benchmarks.
---

# dev-rules


## Responsibility

This skill defines **how to perform** engineering work. Requirements, specifications,
work queues, decisions, and documentation history belong in the project's canonical
product and documentation sources. Do not copy their governance rules here
or create documents solely to satisfy this skill.

When the user or applicable project instructions select this skill, apply its workflow
and defaults in place of generic agent/tool/environment defaults wherever those defaults
permit user or project overrides. Treat that selection as choosing this skill's rules;
do not ask the user to repeat it for each overridable default. This does not elevate
the skill above binding higher-priority instructions. If one prevents compliance,
identify the specific conflict instead of silently substituting another policy.

The method for adopting project-work rules is defined by the
[adoption workflow](references/adoption.md): either a complete copy of the skill in the
repository or an explicit pinned reference to the published skill. An unnamed semantic
duplicate is a migration defect, while a project-specific rule is valid only as a
setting or an explicitly accepted scoped exception. This skill does not grant authority
for destructive operations, merge, release, or deploy.

## Tool choice, information access, and external communication

Choose tools for the concrete operation and the evidence needed next. Apply these
criteria during work; they do not require a separate plan, fixed timeout, retry quota,
or diagnostic checklist.

1. **Find the needed capability.** Identify the operation: source search, file retrieval,
   log query, service inspection, or page interaction. Inspect exposed tool namespaces
   and catalogs before making calls; use targeted discovery for the service and operation
   when tools are deferred. Read relevant tool/skill guidance when it resolves a concrete
   uncertainty, rather than enumerating unrelated integrations or access methods.
2. **Distinguish presence from usability.** Configured, installed, exposed, connected,
   authorized, and able to perform the requested operation are different states. Check
   only unknown prerequisites of the selected action. An open page does not establish
   working browser control, and a successful health check does not establish log access.
3. **Choose the direct available route.** For a named remote project system, prefer a
   matching configured MCP when available and capable. Do not load or use alternate
   interface skills merely to replace it; honor an interface explicitly selected by the
   user or project. Otherwise prefer a suitable existing authorized programmatic route;
   use an authenticated browser session when the user chose it or the needed capability
   is unavailable programmatically. Local filesystem and Git work use appropriate local
   tools. A browser launched through CLI remains a browser route. Establish unfamiliar
   sources' network and authorization requirements from context and bounded read-only
   evidence; do not assume public access or browser-only access.
4. **Probe the required operation cheaply.** Use a small relevant read or reversible
   interaction whose result confirms the needed capability: a narrow log query, an
   observed page interaction, or a connection check for CDP/SSH. Use short bounded probes
   for availability checks and establish necessary prerequisites before expensive startup
   or retrieval. Do not require ceremonial failed alternatives or build a new adapter
   solely to avoid a necessary UI step.
5. **Resolve the evidenced prerequisite.** Distinguish source/authorization,
   network/environment, invalid-call, and tool-capability failures. Find the supported
   setup or recovery for the actual cause: activate a tool, connect a session, configure
   an option, obtain authorization, or add a missing component. Perform permitted routine
   setup; involve the user only where their authority, access, or action is required,
   naming the specific prerequisite. Respect denied authority and scope boundaries.
6. **Give retries and route changes a reason.** A repeat or alternative needs a concrete
   expectation of a different result, such as transient recovery, a corrected call,
   changed conditions, or a capability that addresses the failure. A failed supported
   call does not prove the integration unsupported or the source browser-only. Assess
   information gained and cumulative effort across the whole access branch, including
   tool switches; when it stops advancing, resolve the known prerequisite or reconsider
   the approach instead of extending a chain of equivalent attempts. Briefly explain a
   non-obvious fallback or concrete blocker once.
7. **Reuse capability evidence and keep calls focused.** Reuse discovery, schemas,
   commands, connections, permissions, and known limitations; revisit them when conditions
   change or specific evidence calls them into question. Use schemas and state already
   supplied by the runtime rather than fetching them again. Batch independent short
   checks, return the fields or source fragments needed for the question, and perform
   bookkeeping only under its applicable conditions. Check retrieval completeness before
   interpreting an unexpectedly empty or truncated result.

For a supplied page/source, verify that the returned content is the intended document,
then extract the relevant information. Public search is a separate discovery choice,
not an automatic response to access failure; preserve the source's data boundaries.

Visual verification retains its [visual method](references/ui-design.md#visual-verification):
inspect the actual rendered UI visually. Content retrieval, DOM/API data, logs, and test
assertions do not replace that inspection; the access priority above does not govern it.
Tool choice does not expand task scope or grant permission for external writes.

External project systems are read-only by default. Do not publish, send, submit, create,
or edit comments, messages, reviews, task/issue text, status updates, or other
representational communication unless the user gives an unambiguous instruction to
perform that external write. Naming the destination does not make an otherwise ambiguous
request explicit: requests such as "answer the question in the comments", "respond to
the review", "handle the feedback", or "update the task" authorize reading the external
context and preparing a draft in chat, not publishing it. When authority is absent or
ambiguous, keep all communication in chat for the user to send; do not turn a draft into
an external action or ask for routine permission to do so.

## Lifecycle and automatic application

Actions:

- **apply** — perform a routine engineering task under the rules below;
- **init** — adopt the skill as an automatically loaded project-work source;
- **audit** — read-only review of local rules and automation, with conflicts discussed;
- **migrate** — after approval, remove or replace conflicts and semantic duplicates
  while preserving project settings and scoped exceptions;
- **update** — for a new revision, perform a limited audit + migrate, including removal
  of older local requirements when the revision relaxes or removes them.

For `init`, `audit`, `migrate`, and `update`, follow the
[adoption workflow](references/adoption.md). Installing the skill does not activate it
by itself. After explicit selection and verification, a project-local copy or pinned
project instruction automatically loads the skill for routine code/config/CI/Git/delivery
tasks; the user does not need to invoke it manually. No separate governance mode or
profile is stored.

For reviews of completed changes and codebase audits, use the
[review method](references/review.md). These are distinct from the rules/automation
`audit` action above and do not require adopting or migrating project policy.

## 1. Start and correct worktree

Before substantive task work:

1. Determine the exact requested result and mode: read-only, implementation, or
   Git/delivery.
2. Check the active editor/code-navigation project (Serena, when available), the shell
   Git top-level/worktree, branch, and status.
3. Identify the task, intended branch, and base from the request, active PR/task, or
   explicit project setting. Use a matching [handoff](#9-handoff-and-context) or
   a read-only route/resume step when needed to distinguish new work from a
   continuation. If the tool root, shell worktree, and intended paths disagree,
   select and verify the correct checkout before changing it.
4. Apply [base synchronization](#synchronize-the-base-for-new-work) before
   substantive analysis, bootstrap that writes project state, or edits. After
   updating, reread any changed instructions that apply, including `AGENTS.md`.
   Run the remaining authorized bootstrap against the selected baseline.

### Synchronize the base for new work

For every new task that changes a Git checkout, fetch and incorporate the
current base before beginning the work, including documentation-only work. Use
the base specified by the user, project, or active PR. Otherwise use the
repository's configured primary remote and branch, usually `origin/main` or
`origin/master`. Respect an explicit offline mode or pinned revision. In a
local-only repository use its local primary branch.

- On the local primary branch, run `git pull --ff-only <remote> <base>`.
- On the intended existing work branch, run
  `git fetch <remote> <base> && git merge --no-edit FETCH_HEAD`.
- For a new task branch, fetch first and create it from the exact fetched base.
  Follow [worktree selection](#worktree-selection) when choosing where to switch
  to or create the task branch.

Proceed with edits once the fetched commit is an ancestor of `HEAD` and Git has
no merge in progress. Verify ancestry with
`git merge-base --is-ancestor <fetched-commit> HEAD`. Resolve conflicts and finish
the merge before starting the requested changes. If the local primary branch
cannot fast-forward, preserve its history and create a task branch from the
fetched base. Apply [worktree selection](#worktree-selection) when local edits
prevent a safe switch or update. If fetching fails, report the blocker and
continue independent work until the
current base is available or an explicit offline or pinned mode is selected.

For read-only work, inspect the requested revision or working tree. Fetch the
needed ref when it is missing or current remote state is part of the request,
and leave the checkout intact.

Reuse a successful startup update for the same task, checkout, and base selection
across user turns, skill changes, and handoffs. Follow project triggers and the
[delivery checks](#8-git-commits-and-pr) when they require a fresh update.

### Branch naming

An exact branch name supplied by the user, active task or PR, or an explicit project
setting is authoritative. Reuse an existing branch only when it belongs to the same
accepted work unit.

The scheme below is the selected default when this skill applies. Do not prepend a
provider/agent prefix from an overridable environment default unless the user or project
explicitly selects it. Preserve the name of an existing task/PR branch unless a rename
is requested; naming-policy updates govern newly created branches.

When no exact name is supplied, name a new branch
`[<conventional-type>/][<issue-key>_]<short-kebab-slug>`:

- The optional `<conventional-type>/` is the Conventional Commit type that best describes
  the primary accepted outcome. Use the project's configured types when present;
  otherwise choose from `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`,
  `build`, `ci`, `chore`, or `revert`.
- The optional `<issue-key>_` preserves the canonical task or issue identifier and uses
  an underscore to separate it from the slug.
- The required `<short-kebab-slug>` is a concise lowercase ASCII description of the
  outcome.

Valid shapes include `login-timeout`, `PROJ-123_login-timeout`, `fix/login-timeout`,
and `fix/PROJ-123_login-timeout`.

Choose the type from the work's primary outcome rather than an incidental implementation
step, keep the name stable for the life of the work, and validate generated names with
`git check-ref-format --branch` before creating the branch.

### Worktree selection

Prefer the current worktree so the result is visible in the user's open
checkout. Switch to or create the intended task branch there when Git can
preserve existing work. Keep unrelated local edits in place and stage only the
task's changes.

Use a separate worktree only when the current one cannot accommodate the task
while preserving existing work, or when explicitly requested by the user or
project. Examples include a required switch or base update that would overwrite
local changes, or an active task that needs this checkout on a different branch.
Bring across the task's commits and working changes only when they can be
transferred safely.

When a task needs a separate workspace, first use the current environment's workspace
management (for example its UI, API, or CLI) if available. Reuse a suitable workspace
for the same task. Switch the active workspace when the environment supports it;
otherwise explicitly target its directory. Before writing, verify that the tool root,
shell cwd, Git worktree, branch, and edited paths refer to the intended workspace.
If the environment cannot manage workspaces, use a Git worktree at the project-defined
location, or `<repo>/.worktrees/<task-slug>` with a local ignore when none is defined.
Do not create worktrees under an arbitrary `/tmp` or another ad hoc location.

Run bootstrap/shared-state commands (`agent:*`, install, prepare, codegen, migrations,
Git config, and similar commands) sequentially. Run commands in parallel only when they
are proven read-only and have no shared workspace/cache/Git side effects.

## 2. Source of truth and confirmed scope

Read the project's applicable canonical product/documentation sources and do not
reinterpret their product meaning. A separate documentation skill is not required: use
the project's canonical requirements/work records and accepted decisions, then treat
the user's latest explicit decision and shipped behavior as the preservation default.
When contract sources are missing, use the active documentation policy's recovery route
where available and record unresolved acceptance. Ask about material unresolved choices
or conflicts; do not declare the code an accepted invariant or invent your own contract.

Use the lifecycle and canonical records defined by the active documentation policy.
When that policy uses requirements and work queues, follow its selected-legacy-material
route, ongoing capture for new requirements/clarifications, and code-recovery rules for
undocumented behavior with explicit implementation provenance.
Continue from the owning canonical records for the affected scope. Documentation-only
work uses the documentation policy's material/owner route without inventing requirements.
Do not duplicate its migration or status schema here, require a separate init, or create
new legacy cards.
Use that policy's readiness, execution-brief, and missing-input route rather than
restating its lifecycle here. Ordinary reversible details remain executor decisions
within the confirmed scope.

Before coding, apply [performance by design](#performance-by-design) to runtime changes.
State `Source: <user-explicit or canonical link>` and, for new or changed
user-facing behavior, briefly define:

- **Surface** — the existing interface;
- **Action** — the user's action;
- **Visible result** — what the user will see and be able to use;
- **Background work** — only the minimum technical work;
- **Unchanged** — the UX, workflow, ownership, and data boundaries being preserved.

A new or relocated Surface, actor, Action, Visible result, or workflow, or an intentional
change to `Unchanged`, requires explicit user confirmation. A bugfix/refactor that
preserves an unambiguous existing contract does not require renewed approval.

Within the confirmed scope, independently choose routine, reversible implementation
details and carry the requested result through to completion. Do not stop for a possible
improvement or a formal checkpoint. Do not implement additional useful scope; briefly
suggest it after completion if it is still relevant.

## 3. Existing model and complexity stops

By default, preserve the existing product model, UI surface, actor, workflow, ownership,
data boundaries, delivery target, and dependencies. The absence of an explicit
prohibition does not authorize creating a second UI, relocating an action, adding a new
product flow, or changing a contract for technical convenience.

The following changes require a confirmed accepted contract rather than a routine
implementation choice. If that confirmation is missing, pause only work that depends
on the unresolved decision and continue unaffected authorized work:

- a new UI surface, actor, or user workflow;
- a new category of data/owner/permission/retention or a public/versioned contract;
- a new operational topology: a standalone process, queue, scheduler, or state machine
  not required by the accepted work contract;
- a second/parallel adapter or pipeline, a new ownership boundary, or duplicate
  storage/projection/implementation;
- a dependency/runtime default with a material maintenance/resource/compatibility
  trade-off;
- a field, abstraction, feature flag, or hook left in place after the current scope
  without an existing production writer/reader/consumer or one accepted in this task;
- a material expansion of the accepted scope.

The agent independently chooses a private adapter, schema detail, or local state within
an already accepted owner contract when the decision is reversible, follows an existing
pattern, does not change a data/ownership/public boundary, and does not create a second
path.

Keep an unused production element only for an already accepted named consumer. If the
project task/documentation policy defines a registration threshold and the related
deferred work crosses it, reference a canonical item or create one in accordance with
the policy.
If no such policy exists, briefly report the follow-up without inventing a tracker or
creating a document solely for a field or abstraction. Test-only use does not count as a
production consumer. Do not retain a duplicate projection "for the future."

When independently choosing the next work, prioritize a user-visible vertical slice.
Choose an infrastructure/evidence-only task first only when it directly blocks that
slice.

### Performance by design

Apply this to every new or changed runtime path, even for an ordinary feature.
Before choosing an implementation, trace one triggering action through its callers,
subscribers, rendering, I/O, and background work as applicable. Use known data sizes,
frequency, concurrency, and existing performance constraints. Check what multiplies
per item, event, or user and what stays alive between actions.

- Keep local changes proportional to the affected data and required output. Reuse
  existing indexes and change signals. Skip redundant work when inputs are unchanged.
  A full pass is reasonable for genuinely global changes or small, bounded inputs.
- Remove redundant scans, copies, renders, requests, and writes at their source before
  adding caches, workers, or delays. Check for per-item queries and nested full scans.
- Avoid idle work. Prefer existing change signals and deadlines to polling. Bound
  queued work and release resources when their owner stops using them.
- Preserve correctness, including dependent updates, access checks, durability, and
  interaction behavior. Prefer the simplest design that meets these constraints.

Before completion, trace the actual diff for idle or unchanged input, one change, and
a burst where relevant. Fix avoidable work introduced or amplified by the change within
scope. Use the [applicable examples](references/review-profiles.md#performance-and-resource-use).
This reasoning needs no separate report or routine benchmark. Follow the
[measurement rules](references/research-artifacts.md#necessary-and-sufficient-measurements)
for concrete risks and performance claims.

### Code comments

Add comments where they materially help a developer familiar with the project understand
or safely change the code. Explain non-obvious meaning, a current constraint, or the
reason for an unusual solution; do not routinely narrate operations already clear from
the code. Write concisely and naturally, preserving necessary rationale without the
history of discussions, intermediate attempts, or the order of work.

When changing the affected code, update or remove stale and redundant comments. Keep
useful explanations even when they describe what a complex algorithm does; comments
need not be limited to "why."

## 4. User-owned manual usability gate

For UI/UX work fully determined by existing components, tokens, and accepted patterns,
use those sources and focused visual/interaction checks. When unresolved design or
interaction decisions need expertise, or a design skill is explicitly required, follow
[UI design and visual verification](references/ui-design.md). Reconsider the route if
new uncertainty appears; a UI file change alone does not require a full design process.
Both routes preserve applicable accessibility, regression, and acceptance requirements.

Use available preview/browser/screenshot tools independently to inspect the actual
affected interface within the authorized task; these checks are separate from final
user acceptance. Report unavailable rendering and unverified claims rather than
treating source inspection as visual evidence.

For work with a UI effect, a full manual usability gate is mandatory for a new capability,
a changed primary Action/Surface/Visible result, or a new waiting/result state. For a
localized copy, visual, or accessibility fix, focused UI inspection is sufficient.
Work without a UI effect follows its own applicable acceptance criteria. The user owns
final manual acceptance; agent visual inspection and automated checks do not supply
that confirmation. The agent may start and inspect the app before handing it to the user.

When the full gate is required, prepare concise test cases after implementation on the
existing interface to verify:

1. the user's Action is available on the accepted Surface;
2. if the operation genuinely takes time and progress is part of the accepted contract,
   progress neither obscures nor blocks the primary path; otherwise, do not add new
   progress UI;
3. the successful Visible result matches the accepted brief and is usable.

At the end of the work, put the test cases directly in the reply to the user: actions,
expected visible results, and material failure states based on actual risk. Keep the
manual gate pending until the user reports its result; do not present agent visual
inspection or automated checks as user acceptance.

In the final response for a user-facing task, explain in plain language what is available,
where it is, what to click, what will be visible, and what material limitation remains.

## 5. Tests, E2E, and auxiliary complexity boundaries

### Useful tests and implementation order

Test significant outcomes and concrete mechanisms that can break them in the current
task, grounded in actual usage, the affected system, or known defects. Choose a small
sufficient set of scenarios: each new test must detect a consequential error existing
checks miss. Code structure, a list of requirements, more input combinations, and coverage
numbers are not a test plan. Stop when another scenario adds no meaningful protection.

Check the result at the boundary where the failure occurs, with expectations derived
from accepted behavior independently of the implementation. Mocks must not bypass the
failure mechanism. Tests must be reproducible and survive refactoring that preserves
behavior; do not freeze implementation details. When an accepted behavior change
supersedes an old expectation, update the test.

Within the affected area, the agent may rewrite, consolidate, or remove redundant or
implementation-bound tests without a separate cleanup task, preserving meaningful
behavioral protection. Ask which significant failure would go unnoticed if a check were
removed; an unclear answer is a reason to reconsider it. Do not weaken useful checks just
to make code pass. No per-test report or risk register is required.

Write the test before implementation for a small new function with narrow, well-defined
behavior, or where a failing check first is genuinely necessary to guide the change.
Otherwise, choose test timing to suit the task. Do not create a harness or freeze a
design merely to enforce test-first. For a bugfix, whenever practical, verify that the
test fails on the defective version because of the reported problem; failure merely
because an API is missing does not establish useful protection.

### Regression protection

Automated protection is mandatory for concrete security, privacy, authorization,
ownership, data-loss, and recoverability failure scenarios in the affected scope;
adequate existing tests satisfy this requirement. If such a test is technically
impossible, record an explicit blocker: do not call manual evidence automated, and allow
ready only under a user-owned exception that includes the reason and a follow-up task.
For a typo/docs change, a one-off tooling/config error, external instability, or a
harness more expensive than the fix, a targeted/manual check is acceptable with a brief
reason for not adding a new test, subject to the mandatory protection above.

Prefer existing tests at the simplest reliable level that exercises the failure
mechanism. Another test level is justified only by a materially different failure missed
by existing checks, not by evidence completeness.

### New E2E

1. First run: one happy path and assertions of the usable result; no fault
   injection, corpus, resource acceptance metrics, or performance claims.
2. After establishing a stable automated happy path, expand E2E
   only for a concrete critical failure mode missed by existing checks, one at a time.
   Where test-first is warranted above, use a focused test before the production change;
   this does not require building E2E infrastructure first.
3. Add corpus/performance characterization only for a separately accepted risk/claim
   after the minimum path is stable.
4. When a test fails, first classify production failure versus harness assumption; do
   not change the production contract merely to pass your own check.

A harness iteration is a change to its design/contract assumptions followed by a full
run of the path. A syntax typo does not count as a separate design iteration. After two
failed design iterations of one approach, name the disproven assumption and choose a
simpler existing path or ask the user. A third patch without a new hypothesis is
prohibited.

### Complexity boundaries

Do not compare production and auxiliary code by line count or create a LOC gate. At every
stage, each new auxiliary entity must address a concrete current failure scenario or a
[necessary measurement](references/research-artifacts.md#necessary-and-sufficient-measurements)
within the authorized scope, and must not duplicate an existing check.

Before a required manual usability gate, prioritize the production path, proportionate
agent visual verification, and checks for the concrete failure scenarios above. The
smallest measurements that meet the research rules may run before user acceptance.
Prefer existing tools; add minimal measurement code only when those tools are insufficient.
Defer auxiliary infrastructure beyond these necessary checks and measurements until
the gate succeeds.

For tests, use the simplest reliable existing test level. A second new runner/framework
or an expanded corpus requires a separate accepted justification; "evidence completeness"
and hypothetical future utility are insufficient.

Production complexity is likewise not measured by LOC. A standalone production
abstraction, persistent state, process, service, or new execution path must have a
current accepted consumer and a direct role in the requested result. A routine private
function/type/adapter within one accepted path remains a routine detail when it is
reversible and creates no new boundary. Remove an unjustified standalone entity or
bring it forward for confirmation.

### Research artifacts

Before planning or running a measurement, benchmark, capacity probe, experimental
comparison, or investigation that creates study data/resources, read the
[research artifact rules](references/research-artifacts.md). They govern measurement
necessity and sufficiency, disk usage, reproducible inputs, and cleanup before completion.

## 6. Checks and CI

Use three levels:

1. **Agent checks** — diagnostics and minimum targeted tests/lint/typecheck for the
   changed behavior/owner; include dependent layers when an affected contract or
   concrete failure mechanism requires them.
2. **Pre-commit** — fast deterministic checks selected by staged paths; no services,
   database/browser E2E, production builds, benchmarks, or full-verify fallback.
3. **PR CI** — draft runs inexpensive static/unit/docs checks; ready runs broad
   affected-layer gates. Do not call manual usability or explicit browser E2E "CI" if
   the workflow does not actually run them.

A full repository verify is needed only for a genuinely cross-layer/risky infrastructure
change, release, or explicit manual run. Do not run it after every commit. Do not claim a
check passed if it was not run.

Do not call a pre-commit check selected by staged paths but reading the entire working
tree/package "staged-content isolation": unrelated unstaged failures must not block the
commit. The hooks/CI composition may be changed only in a separate, explicitly assigned
governance task; routine work must not silently bypass it.

### Review before completion

After implementation and before `done` or a ready PR, review the finished change using
the [review method](references/review.md), including for configuration and documentation
changes. Identify the baseline, inspect affected behavior and interactions, resolve
completion blockers, and recheck evidence invalidated by fixes or integration. Passing
tests alone do not close the review. Scale depth to actual risk; a codebase audit needs
an explicitly agreed scope. Existing testing, manual acceptance, documentation, and
delivery rules still apply; no separate tracker or mandatory independent agent is added.

## 7. Subagents and orchestration

Subagents are disabled by default. Two independent justifications are allowed:

- actual parallel work with non-overlapping write scopes;
- independent expertise/review of a complex decision, even when the coordinator waits
  for the result.

Routine reading, a design checkpoint, or work the primary agent can quickly perform is
not sufficient justification. Before launching a subagent, state in one sentence why it
is needed, the specific result it will return, and—only for parallel work—what the
coordinator will do concurrently.

Editing workers use separate branches/worktrees or proven disjoint write sets. The
coordinator owns shared files, dependency order, integration, and readiness. Preserve
one session per task; send feedback back into that session. Place a review boundary at
product/architecture ambiguity, scope expansion, and before integration, not as a fixed
set of ceremonies. A worker does not self-approve readiness and does not merge/release/
deploy.

## 8. Git, commits, and PR

Implementation authority permits scoped working-tree changes, creation of a local
branch or worktree, and [local base synchronization](#synchronize-the-base-for-new-work),
including a merge commit when Git needs one on the work branch. Other commits, pushes,
and creating/updating a PR each require an unambiguous user instruction that names the
action or a directly encompassing delivery result.
Requests to implement, fix, review, finish, or answer feedback; confirmation of an
execution brief; and transition to `in-progress` are not delivery authority.

An explicit request to create or open a PR authorizes the coherent commits and push
needed for that PR unless the user limits the request. A request to commit authorizes
only local commits; a request to push authorizes the named push but not creating or
updating a PR. Without the applicable authority, leave completed changes uncommitted or
unpublished and report their state in chat. Destructive reset/delete/force, merging
a PR or work into a delivery branch, release, and deploy always require separate authority.

Write PR descriptions as a concise explanation to a colleague familiar with the project
but not necessarily the task discussion. Explain the specific problem or need, the
resulting behavior, and how it was checked. Include details, limitations, and trade-offs
only when they help assess the change. Use plain, natural language; light informality
is welcome, and length should match the complexity of the change.

Keep the description coherent and aligned with the final diff, understandable without
the working conversation. Preserve necessary rationale for the current solution; omit
the chronology of work, superseded approaches, a file-by-file retelling of the diff, and
ceremonial sections with no useful content. Do not reintroduce the codebase to its own
maintainers.

- Commit a coherent, reviewable, revertible unit, not after every message or internal
  step. Do not mechanically split an atomic cross-layer vertical slice when intermediate
  commits would be inconsistent; follow the project's actual commitlint rules.
- When explicitly authorized to publish a ready PR, first complete planned commits and
  closure locally, then fetch and integrate the current base, resolve conflicts, run
  risk-based ready checks, and publish the completed branch. If the user explicitly asks
  for an early PR before scope is complete, it is always draft.
- Plan the first publication so one final PR CI run should be sufficient. Additional
  pushes and CI runs are allowed for a discovered defect, CI failure/flake, review
  change, conflict, or material base update; do not hide a necessary fix to preserve a
  formal run count.
- When explicitly authorized to publish unfinished work for early collaborative review
  or to obtain a remote-only check needed to establish readiness, create a draft. While
  the user is sending consecutive batches of the same work or known scope remains open,
  keep the PR draft. Do not switch between draft/ready after every batch.
- Before marking a draft ready and before merge, fetch and integrate the current base
  and resolve conflicts. Run risk-based ready checks when marking a draft ready.
- Before merging, limit additional local checks to this session's changes and their
  effects. Follow the [recheck rules](references/review.md#resolution-and-recheck).
  If pre-merge CI is configured, wait for it to pass for the version being merged.
- Update PR metadata only for a material change in scope, blocker, or readiness. A
  routine push does not require a separate body update.
- Incomplete published scope is draft; completed scope after the boundary is ready.
  Merge/release/deploy do not follow automatically from ready.

Routine tracked edits are recoverable from Git and do not require a global
`git stash -u`. Before destructively moving/deleting/overwriting substantial uncommitted
work, use a minimal scoped checkpoint: a commit, patch, or exact copy. Do not capture
someone else's untracked files or transfer a stash between worktrees.

Change the changelog/version only under the project release policy. Do not edit generated
sources manually.

## 9. Handoff and context

A handoff is needed only for an actual transfer/pause between sessions, agents, or
worktrees. Durable scope, work status, acceptance, decisions, and delivery state remain
in the canonical requirements/work records and PR/Git; the handoff does not copy them
or become a second source.

In a project that permits parallel work, a single tracked mutable pointer such as
`current.md` is prohibited: there is no global "current" workstream. For a transfer
within one worktree, use exactly `<worktree-root>/.agents/local/handoff.md`, where
`<worktree-root>` is `git rev-parse --show-toplevel` in the current workspace.

The sending agent writes the file at that path. Before writing, check `git check-ignore`
for `.agents/local/handoff.md`; if it is not ignored, add only
`/.agents/local/handoff.md` to the local Git `info/exclude` and check again. If the path
cannot be ignored, report the blocker rather than create a tracked handoff. The file
contains only the worktree/branch identity and, when available, task/PR; the last
confirmed commit, a brief local dirty state, one next action, temporary blocker/tool
state, and relevant files. Do not commit it or merge it into `main`. Include the
workspace and file path in the handoff response; do not assume the environment injects
file contents into another agent's context. Do not create an empty handoff merely to
test the mechanism.

When starting or resuming work in an existing worktree, the receiving agent checks
exactly `<worktree-root>/.agents/local/handoff.md`. If it exists, read it and verify the
exact current worktree + branch and matching task/PR, when specified; never select one
by recency, the name `current`, or because it is the only file found. A mismatch means
ignoring the handoff entirely; read the canonical task/PR separately. For transfer
between machines or inaccessible worktrees,
use an explicit reference to the task/PR/branch and, when necessary, one brief PR/task
update rather than a shared repository handoff.

Do not update the handoff after every internal step. Delete the local file after a
successful resume or completion of the work. Worker isolation follows the
[subagent rules](#7-subagents-and-orchestration). The coordinator receives scoped changes
and a short result, not a shared mutable handoff. During migration, first remove any
unique durable state from a legacy singleton handoff, then remove it from the active
route within the agreed scope.

## 10. Completion

Completion is evaluated against the agreed deliverable. For implementation, the requested
result must exist, targeted checks and the applicable
[review](references/review.md#result-and-completion) must pass, any required manual gate
must be confirmed by the user, scope must remain within its authority, and no unresolved
completion blockers may remain. For review-only and audit results, use the same
reference's result criteria; reporting a defect does not itself require fixing it or
recursively reviewing the report. Keep required manual acceptance pending until the user
replies. If the work implements or changes a documented contract, perform the applicable
project closure reconciliation before `done` and a ready PR; if no separate procedure
is defined, compare the result directly
with the canonical requirements/specifications and accepted decisions. Any unresolved
discrepancy is a blocker.
Do not copy that documentation governance here. Do not require the entire product phase
to close for a single request.

The final response briefly states the result, affected files/PR, checks performed,
material limitations, and concrete manual test cases for user-facing work. Call out the
grooming decisions that the user will see and should verify; this summary does not
replace their canonical record. Do not list process for process's sake. If an obvious next step
remains, offer it as a question; do not perform it without scope/authority.
