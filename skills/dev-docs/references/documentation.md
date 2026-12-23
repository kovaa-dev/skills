# Documentation governance

The work model uses [requirements/specifications](requirements.md), [work queues](work-queue.md),
decisions, and results alongside product/system descriptions and instructions.
[Assess existing material and reconcile only what needs conversion](source-transition.md).
[Bootstrap](documentation-system-template.md) and [forms](documentation-registers-template.md)
apply these rules without becoming competing policy sources.

## Documentation purpose and ownership

Choose the material by the reader's question before selecting a form or creating IDs.
A document may contain clearly separated kinds of content; split only when their readers,
sources, or maintenance boundaries make that useful. These are responsibilities, not a
mandatory directory tree:

| Material | Question and canonical owner |
| --- | --- |
| Requirements/specification | What must hold, for whom, and under which conditions? [Requirement rules](requirements.md) own obligations and their acceptance. |
| System description/reference | How does the current product/system work? Architecture, API, data-model, configuration, and code descriptions own sourced implementation facts. |
| Guide/runbook | How does a reader use, operate, diagnose, migrate, or recover it? Own preconditions, ordered steps, expected results, limits, and recovery where relevant. |
| Rationale/decision | Why this goal or choice? The owning block or TD/ADR records reasoning and decision acceptance. |
| Task | What action is selected, against which grounds, with what execution status and result? A lean task links canonical knowledge. |
| Defect | What fails, under which conditions, with what expected behavior and impact? A topic-owned defect section preserves reproduction and separates observation from hypothesis. |
| Result/verification | What was produced or checked? The appropriate result record/artifact owns observations, baseline, method, and limits. |
| Overview/navigation | Where is the answer and how do the parts fit? Own the reader's overview and links to detailed owners. |
| Queue | Which independently useful work is requested and in what state? [Queue rules](work-queue.md) own registration, readiness, waits, and history. |

Describing an existing API or updating a runbook does not by itself create a product
obligation. Source factual descriptions from the relevant code/configuration/interface,
observed behavior, or established sources; identify version and uncertainty where useful.
Recording a fact does not accept it as the desired invariant. If actual behavior conflicts
with an accepted requirement, distinguish the observation from the required behavior.
For reconstructing missing contracts, use [code recovery and provenance](requirements.md#recovering-requirements-from-code).

Update or create descriptions and instructions when a changed system or reader's actual
question makes them useful. Requirements and delivery records do not replace those
explanations. A documentation-only correction uses the existing owner without inventing
R-IDs or another Q entry inside already tracked work. Registration requires the
[queue outcome test](work-queue.md#one-work-item-one-result-boundary); an instruction
to maintain records is not itself a separately useful tracked result.

Canonical ownership prevents competing normative sources or work states. Overviews,
guides, and references may summarize and explain for their audience, linking to the
owning contract where it matters; they need not become link-only pages. Check their
accuracy together with affected sources.

Keep current specifications focused on the contract, applicability, dependencies, material
uncertainties, and concise verification references. Do not include migration narratives,
old task/subtask structures, or explanations of documentation mechanics (such as why the
queue repeats a status). Keep each detailed assertion at one owner; summarize elsewhere
only when it helps the reader, with a link instead of a second maintained formulation.
Before adding a file or moving a section to shorten a page, remove duplication and reuse
existing owners. Length alone does not justify splitting a document; preserve details
whose removal would change meaning, hide a constraint, or prevent verification.

## Requirement folders

When a coherent requirement set needs several supporting documents, keep its requirements,
research, experiments, decisions, and verification artifacts together in a named folder
under the project's wiki/specification location. Membership follows the requirement set
that the material helps clarify, accept, or verify, not just similar topic names.
Different contracts remain separate; shared obligations or evidence have one canonical
owner referenced by the other sets rather than copied into each folder.

For example, `wiki/shared-undo/` may contain `requirements.md`, `research.md`, and
`experiments.md`. These are illustrative names, not a mandatory file inventory. Create
only files with useful content; a small set can remain one document. No additional
index is needed when the existing documents provide clear navigation. Reuse compatible
existing locations; this convention does not initiate an unrelated repository migration.

The requirements document owns the current contract. Research owns its question,
criteria and conclusions; experiments supply evidence. Separate tasks own execution
status and link those owners. Accepted conclusions update the requirement or decision;
supporting detail stays at its evidence source. Keep migration accounting in the existing
provenance/result location, outside current product contracts.

## Work context and results

Tasks own execution, not knowledge. Keep expected behavior/criteria in requirements;
accepted rationale/choices in decision owners; bug symptoms, environment, reproduction,
impact and hypotheses in a defect section; questions and answer criteria in research;
observed checks, dates/versions and limits in results. These may be labeled sections in
one topic document or separate useful files. No mandatory defects/research/results tree,
new R-ID, or file per finding is required. Do not put incident history into normative
requirements merely to remove it from a task.

A minimal task links its grounds and result and owns action/status/real task waits under
[queue rules](work-queue.md). It must remain understandable by following those links,
not by recovering archived chat or a superseded task body. Durable new knowledge discovered
during execution goes to its appropriate owner; temporary plans, logs and retries remain
executor context. Closing a task must not hide a contract, open question, or remaining fix.

The queue repeats task status. Defect/research reports link tasks without independently
tracking execution status. Verification belongs in an existing result/release/relevant
section with the exact checked baseline and honest limits, not copied into the task.

## Research alongside requirements

For research serving a specification, use a clearly labeled section in that file or a
linked research document in its [requirement folder](#requirement-folders), according to
the content and reading purpose.
A separate task identity does not require a separate file. Reuse stable task IDs and
anchors; never assign an R-ID to an investigation merely because it needs execution.
The task owns status and links the research section; that section owns the question,
linked requirements, criteria for an answer, current conclusion/uncertainties, and evidence.
Hypotheses remain nonbinding. Completing research neither accepts a technical choice nor
implements the requirement. A supported negative answer can complete the task when it
meets its linked answer criteria.

Keep a short useful evidence history inline. A detailed experiment journal may live in a linked file
in the same requirement folder, preserving evidence and superseded conclusions while
keeping current findings in the active research section. Use a separate research document when it has an independent
reading purpose or would overwhelm the specification; location alone is not a reason
to move or duplicate compatible existing records. For source-heavy external research,
use the [bounded handoff](research-handoff.md).

## Necessity, sufficiency, and proportionality of a solution

Choose the simplest sufficient solution justified by the accepted result, implementation
time, and long-term maintenance. "Optimal", "reliable", and "room to grow" do not authorize
unbounded complexity, premature architecture, or scope expansion.

Explain material choices proportionately: a short rationale can suffice for a local
choice; costly/risky choices need alternatives and consequences. Do not invent precise
estimates. Measure only when the result can change a decision, acceptance, or material
risk assessment. Preserve the claim, sufficient method, observed result, and limits;
do not build a benchmark merely to make documentation look rigorous.

For a lasting performance constraint or material design decision, use the existing
owner. Describe the trigger, relevant scale, work to avoid, and behavior that must
remain correct. For example, an edit may update only the affected groups while a
change to the grouping rule can require rebuilding all groups. Preserve the reason
for that distinction so later changes can respect it. Link supporting measurements
with their scope when available. A sample workload alone sets no target and routine
implementation choices need no separate record.

## Evidence vocabulary

| Purpose | Term | What it establishes | Owner |
| --- | --- | --- | --- |
| Support for factual claims | Research support | Identified sources, versions/locators, conflicts, coverage limits | Bounded research result or original artifact |
| Agreement on a contract/choice | Acceptance source | Who accepted what, when, and on which stated basis | Requirement/specification, decision, or accepted settings |
| Confirmation of a checked result | Verification record | Method, observed result, applicable revision/environment, limitations | Owning specification/result artifact or release record |

Research support does not accept a choice; acceptance does not prove implementation.
Historical verification does not prove the current requirement revision. Working migration
coverage is control data; its checked mapping can remain historical source provenance.
Neither is a new evidence category or live tracker.
Classify existing generic evidence by meaning without inventing missing facts.

## Decision approval

Preserve explicit user decisions and binding project instructions. A new product/public,
ownership/data, architectural, or material operational choice needs a rationale and
acceptance source. Acceptance may come from the user, an authorized decision owner,
or application of a previously accepted policy within its stated bounds. Record the
applicable authority/source; stricter binding project/user requirements still apply.
The user may accept an unambiguous package or authorize a class of choices; do not
generalize a vague acknowledgment to unstated decisions.
Silence, a file, a passing test, or an agent recommendation is not user acceptance.

Routine reversible implementation details, editorial corrections, applying accepted rules,
and faithful on-touch capture of existing contracts are not new choices and do not
require renewed approval. Existing task-scoped authority covers necessary documentation
continuity. The initial request may already authorize the same work and execution brief.

Record the problem, selected option, relevant alternatives including deferral/simpler
options, necessity/sufficiency, consequences, verification/revisit conditions, and date/source.
If no stable discussion URL exists, preserve an accurate accepted statement and date;
do not fabricate a quotation or link. Use a named block when sufficient; a separate
TD/ADR is useful only for a genuinely independently maintained decision. Decision
acceptance can precede implementation; do not require verification that can only exist
after executing the accepted choice. Investigate essential feasibility questions separately.

When sources disagree, classify scope, applicability, acceptance, and historical versus
current state. Explicit new user decisions replace earlier ones only in their stated scope.
A proposal, later timestamp, technical choice, or code observation does not override an
accepted product obligation. Delivered behavior is a preservation default, not automatic
proof of the desired contract. Resolve [current, proposed, and obsolete material](requirements.md#current-contract-and-nonbinding-material)
before [conflict resolution](requirements.md#conflicts-and-importance);
do not select a convenient source or weaken another obligation for implementation convenience.

### Product decision history

Requirement identity, semantic revisions, applicability, and preserved meaning follow
[the requirement lifecycle](requirements.md#identity-state-and-revision). Work completion
and later regressions follow [queue history](work-queue.md#completion-history-and-current-truth).
Source facts follow [the transition rules](source-transition.md#history-and-unresolved-material).

## Project documentation consistency check

For audit, migrate, update, and affected contract changes, compare related project docs
with one another before comparing their format to the skill. Include every relevant type,
regardless of directory: specifications, decisions, queues, work records, research,
verification, operational/product/marketing docs, README, instructions, and templates.
A full check covers the agreed full scope; ordinary work checks the affected contracts
and consumers without reading the whole repository.

Classify actual meaning: obligation, rationale/decision, work, source fact, verification,
navigation, or historical material. Keep one canonical owner and distinguish accepted,
proposed, current, future, and superseded. Compare actors, surfaces/actions/results,
conditions, data boundaries, interfaces, dependencies, and operational constraints.

Show contradictory formulations with exact locators, applicability/revision, practical
effects, and feasible alternatives. An unresolved accepted conflict blocks only affected
work. Update its accepted resolution, links, and checks together; proposals do not silently
win. Traceability and lint find some problems but do not certify semantic completeness,
underlying factual truth, security, or product behavior.

For source-heavy factual uncertainty, use [bounded research handoff](research-handoff.md);
keep the affected conclusion open rather than expanding a documentation check into an
unrequested corpus research workflow.

## Implementation closure reconciliation

Before marking work done, compare the delivered outcome with the agreed question/result,
applicable requirement revisions and decisions where present, preserved contracts, and
the delivery target. For descriptions/guides, check relevant sources, audience usefulness,
and examples/procedures as feasible; disclose unverified steps and source gaps.

- Resolve discrepancies with accepted obligations before closure: correct the result or
  obtain the normal accepted change. Source-backed factual/editorial corrections follow
  ordinary documentation maintenance.
- Update affected requirements, system descriptions/references, and user/operational
  instructions in the same workstream when their content changes or is needed.
- Reconcile [new/changed requirements and material questions](requirements.md#questions-during-work)
  received during the work, including capture before handoff; migration also checks
  [baseline coverage](source-transition.md#coverage-and-reconciliation).
- Keep superseded meaning/reasons/acceptance accessible; Git history alone is not the
  explanation for why the current contract replaced an accepted one.
- The queue links tasks; completed tasks link actual results and verification without copying them.
- Missing decisions use need-info; a missing required result uses blocked with an exact
  wait. Do not claim completion or production delivery from a file/commit/tag alone.
- Routine details do not generate new documents merely for this reconciliation.

If a discrepancy is discovered after completion, preserve the old record and plan necessary
corrective work against the same requirement or its explicitly accepted revision.

## Rules source and project settings

Routine work does not require init or adopting this skill as project governance.
Use the [maintenance contract](adoption.md#routine-maintenance-without-adoption).
Compatible paths, language, IDs, and explicit project constraints remain intact; selected
source content follows assessment and bounded conversion only where needed and authorized.
A binding no-migration/old-format instruction is a real conflict to disclose, not permission
to create a hidden parallel tracker.

For explicit governance adoption use a complete project-local copy or a pinned public
source. Keep only necessary settings in an existing project document:

- specification/wiki and queue entrypoints, decision/result/history locations;
- stable ID namespaces, compatible metadata language, and selected checks;
- optional delivery grouping and handling of completed/cancelled entries;
- accepted scope/ownership boundaries and scoped exceptions;
- a reproducible immutable public source when that adoption method was chosen.

Example paths do not imply a vendor, service, SLO, budget, jurisdiction, or platform.
Preserve unknowns as questions; coordinate schema changes with actual parsers.

## Layers and ID namespaces

A **layer** is an established area of responsibility defined by the project's
architecture, contracts, and owning documentation. Read the existing registry and
historical naming rules before assigning a layer or choosing its prefix. A layer may
span components; it does not require a separate runtime module, team, or queue.
A record-type prefix is not automatically a layer. Determine its meaning from the
project; do not infer a responsibility area from a document or work-item type.
Do not add a product layer or reinterpret a prefix merely to accommodate extracted
requirements. Record missing meanings only when grounded in project sources or an
explicitly accepted decision; do not invent a layer tree for a project that has none.

For layer-based requirements use `R-<LAYER>-NNN`, for example `R-LOCAL-001`:
`R` identifies a requirement and `<LAYER>` identifies the established contract owner.
Allocate the next unused number separately within each `R-<LAYER>` namespace, checking
current and historical requirements; work-item numbers do not consume requirement
numbers. Existing task, investigation, and result IDs keep their own conventions.
A source card's type prefix does not determine the extracted requirement's owning layer.
Honor an explicit project override and preserve existing stable IDs unless normalization
is requested. R-001 is the requirement fallback when no layers are established;
Q-001 is the independent-work fallback when no work-ID convention exists.
Random suffixes are not implied. Semantic requirement revisions use the same ID plus
`@<n>` under [revision delivery](requirements.md#revision-delivery-and-history). This
identifies a contract version, not a task; tasks use the separate project work namespace.

Give a cross-layer obligation one canonical owner and let other layers reference it;
do not duplicate it per consumer. A prefix does not establish dependency, priority,
acceptance, or execution order. Keep the ID when moving/reordering a record or changing
its owner. The layer segment records the allocation namespace; after an ownership
change, state the current responsible layer in the owning requirement instead of
inferring it solely from the ID. Explicitly authorized ID normalization preserves a source-to-successor mapping
and incoming resolution, such as old anchors, and updates affected links; it does not
reassign a retired ID to a different obligation. Ordinary conversion preserves stable IDs.

## Granularity of any document

One document covers one coherent reader question, explanation, contract, result, or
operational procedure. A technical layer does not justify a giant file; do not split
mechanically by line count or create a micro-file for each sentence.

Use the [purpose/ownership table](#documentation-purpose-and-ownership) to choose placement.
A requirement is addressable inside a specification; related content can share a document.
Guides and runbooks may explain ordered procedures, including migration and rollback.
Tasks link execution grounds and results; the queue repeats task status for selection.
Context stays in its purpose-specific owner, not in the task or normative requirement wording.

Use descriptive filenames and readable headings. Only independently addressable records
need IDs; not every paragraph. Label links by purpose. Do not add universally mandatory
headers or empty template trees. Keep acceptance readable without a chain of unrelated
micro-documents.

### Minimum-context route

1. Read applicable instructions/settings; identify the reader's question, material type,
   and existing owner under [documentation purpose](#documentation-purpose-and-ownership).
2. Use the [conversion trigger](source-transition.md#trigger-and-authority) for selected existing
   material and [ongoing capture](requirements.md#questions-during-work) for new input.
   A factual description needs no invented requirement.
3. Read relevant sources and context for that material. When requirements/decisions apply,
   resolve their current revision, acceptance, and applicability under
   [the lifecycle](requirements.md#current-contract-and-nonbinding-material).
4. Identify changed/preserved contracts and relevant consumers, including cross-cutting
   ownership, security, durability, and operational constraints.
5. Use headings/search and targeted locators; load only relevant versions/history and
   retain useful verified context instead of rereading the entire graph.
6. Reconcile actual results and report concise outcomes, checks, and remaining gaps.

When moving/splitting material, preserve identities, inbound links, meaningful source
content, and verification. Use copy/move plus local edits where safer. Keep one active
formulation and a usable reading route. Source-to-destination coverage is scoped under
[migration](governance-migration.md), not a permanent extra registry.

## Maintaining documentation changes

Within authorized work, preserve agreed obligations, assigned/deferred outcomes, and
material questions. Do not turn every remark or idea into a requirement/work item.
Discussion/read-only mode writes nothing. A later write grant captures only the agreed
scope, not every prior conversation.

Maintain the owner selected under [documentation purpose](#documentation-purpose-and-ownership)
and [work-context placement](#work-context-and-results). A technical choice need not be
architectural, and a bugfix against a clear contract need not create a decision.

Use project checks for affected links, anchors, schema, and whitespace. Do not manually
run unrelated code checks solely for prose. Actual hooks/CI are governed by project-work
policy and must not be silently disabled. Do not invent unavailable commands/tools.

Follow the release policy for changelogs/versions; never manually edit generated fields
merely because documentation changed. Preserve history through accessible immutable
revisions when appropriate, with correct locators. Deletion needs explicit authority
and verified recovery; archived text does not remain active policy. Apply the
[stale-material lifecycle](requirements.md#retiring-stale-material) to remove obsolete
routes without discarding unresolved obligations or treating proposals as replacements.

Register significant unresolved/deferred bugs, findings, and assigned ideas under
[maintenance](maintenance.md). An optional findings register describes observations and
links remediation work; it does not copy work status or become another execution plan.
Separate observation, hypothesis, and confirmed cause.

Numeric conclusions affecting choices need reproducible inputs/assumptions/method.
A formula suffices for simple arithmetic; preserve a script only for a genuinely
repeatable/complex calculation. Maintain an existing code map for material structural
changes without duplicating requirements in it.
