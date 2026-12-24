## Scheduled omission monitoring correction - 2026-11-14

Source candidate 0.18.0; see `docs/llm/HANDOFF.md` and `docs/EXECUTION_EXCEPTIONS.md`. Preserve existing owner priorities and holds. Runtime acceptance is not yet claimed.

## Better Auth correction and Sentinel continuation - 2026-10-16

Last Updated: 2026-10-16 - Codex. Authentication correction published; installed controls verified.

D-013: one operator; new applications use their own Better Auth. A common OAuth
issuer, Portal SSO and fleet migration are not required. Exact existing Sentinel
proxy access is preserved for its read-only console and producer detail. New
URLs, mutating APIs or extra users are not covered. Unsupported stacks require
a real per-application integration, never a silent auth substitute.

### Open work - next concrete step

Read `docs/COMPLETION_RULE.md`. Protocol0.16.1 is published, the actual installed creation route passes, and the52-row live owner matrix matches the reviewed candidate. No new implementation is pending for this correction. Existing legacy adoption and product delivery limits remain; Sentinel owns its producer activation.
The requested order is policy correction, then the existing monitoring task.
Other product priorities, all private custody and previous evidence remain
separately owned and preserved. No data cleanup is authorized.

Dossier: Protocol remains legacy/unadmitted; no new admission or reader is implied.
The owner decision is reflected in admitted Sentinel/Home/ForgeOS curation, with
all prior history and Home shared-capacity limits preserved.

## Retirement clarification published - 2026-10-12

Last Updated: 2026-10-12 - Codex.
Protocol0.15.4 source is published at 3de198d3e9bb2ad065abdc24f78fc159e9e5af0a; exact Documentation Validation and
Idea continuity pass.96 regressions and local/version/idea checks pass. Exact
Opus5.5/high R1-R4 source reviews and native captures are retained. Service
retirement now explicitly covers fresh and retained consumers, data disposition,
shared resources and immutable history. CI uses full history and exact revisions.
Task closed and retained. Portal/Home own deployment and meaningful Dossier
correction; Protocol admission remains unresolved legacy, not an overall
integration PASS. Existing DF-015/DF-016 priorities and historical backfill stay.

## Retained-session retirement correction - 2026-10-12

Last Updated: 2026-10-12 - Codex.

Candidate 0.15.4 includes the CI repair and clarifies service retirement in COMPLETION_RULE and SPEC, with a short installation-checklist pointer. Verification covers fresh and retained consumer sessions; loss of telemetry is not removal authority. Scope/shared-resource/data disposition and immutable history remain explicit. No schema change or new lifecycle state. Checklist historical matches remain report-only; no fleet refresh is implied. Exact source review/publication is next. Protocol Dossier admission remains legacy unresolved; this source-only clarification does not create admission. DF-015/DF-016 priorities remain unchanged.

<!-- doc-version: 0.18.2 -->

## Evaluation candidate identities - 2026-10-11

Last Updated: 2026-10-11 - Codex.
Current bounded work: clarify that distinct candidate products may retain their
individual names and per-service icons within one evaluation project (D-010).
Continuous availability does not accept a product or select a winner. Source
review/publication and real consumer delivery remain separate gates. Existing
independent Protocol priorities and retained work remain unchanged.
Dossier assessment: Protocol has no native/shared admission; the private
evaluation owner curates the operator-facing adoption result in its own scope.


## Idea continuity adoption - 2026-10-07

Last Updated: 2026-10-07 - Codex.
Carlos authorized durable idea continuity across the eight reviewed projects.
Read `docs/llm/IDEA_INDEX.json` before relevant brainstorming and
`docs/llm/IDEA_CONTINUITY_2026-10-07.md` for scope, validation and delivery.
Requests/suggestions retain origins, owners and recall triggers; existing
decision registers keep sole lifecycle authority. The first historical batch is
bounded and remaining coverage stays explicit. Product priorities and runtime
remain as recorded below. Independent exact Opus 5.5/high SOURCE_GO and final eight-project checks pass.
Source publication and DEV installation are verified. The scoped Dossier/recovery
delivery receipt is at the top of `docs/llm/HANDOFF.md`; source-only legacy owners
remain explicit. Exact Opus 5.5/high delivery review is GO; existing priorities stay.


## Integration guidance continuation - 2026-10-05

Last Updated: 2026-10-05 - Codex.
Reviewed source is published and installed DEV routes are verified.
Eight adopter primaries are current; MED/Travel Ledger dirty copies and fresh
Windows readback remain pending. Home Dossier revision 11 incorporates the reviewed integration; actual reader
and recovery pass with exact Opus delivery GO. See the final scoped receipt.
See docs/operations/PORTAL_INTEGRATION_CONTINUATION_2026-10-05.md.
Windows October 2 installation is partial; fresh host readback remains pending.
Existing independent product priorities and runtime remain unchanged.


# LLM Start Guide - Home Infra Protocol

## Portal/Dossier integration profile - source complete

Last Updated: 2026-10-01 - Codex.
Profile guidance resolves required consumers through owner policy in
`integrations/dockit/checklists/PROJECT_CHECKLIST.md`. It is published after
independent exact Opus 5.5/high source review. Adopter installation and host
verification, including Windows, are owned and recorded by each adopter.
No further Protocol action is pending for this source slice. Report-only
installed-profile drift detection is a future Protocol work line under Infra
Portal Next Execution, outside this closed source slice. Home Infra/ForgeOS
own adopter inventory and migration; Infra Portal coordinates. Existing
Protocol priorities below keep their ownership and order.

- Last Updated: 2026-09-23 - Codex (DocKit fleet update).
- Tooling update: see `docs/llm/DOCKIT_ADOPTION.md`; historical project status below is preserved.

## Read This First

Home Infra Protocol is a specification project. It defines contracts, schemas,
examples, and future validator behavior for Git-based infrastructure memory.

Recommended reading order:

1. This file.
2. `SPEC.md`.
3. `docs/PROJECT_CONTEXT.md`.
4. `docs/ARCHITECTURE.md`.
5. `docs/COMPLETION_RULE.md`.
6. `docs/llm/HANDOFF.md`.
7. `docs/llm/DECISIONS.md`.

## Critical Rules

### Language Policy

- Conversation with Carlos: Spanish.
- Code, docs, comments, file names, schemas, and examples: English.
- Examples must be sanitized: no real private LAN IPs, hostnames, domains, or
  secrets from Carlos's home infrastructure.

<!-- DOCKIT-TEMPLATE:START idea-continuity -->
### Preserve and recall project ideas

Before brainstorming or resuming work, read `docs/llm/IDEA_INDEX.json` when
adopted, its relevant owner registers, and retained work. Follow
`docs/IDEA_CONTINUITY.md`. Preserve material requests, suggestions, constraints
and unresolved questions with attribution, stable identity, owner and recall
trigger. Reuse existing D/ADR/UP authority; the recall index never sets priority.
Before closing, compare the session's ideas with recorded dispositions and
reconcile newly closed tasks. Documented does not mean implemented. Author and
reviewer check semantic coverage; the validator only checks the declared corpus.
Run the idea check against the explicit reviewed start revision before publishing.
Retain unknown coverage and the historical-backfill cursor; never claim all chats
were captured. Complete the existing Dossier refresh/no_change assessment.
<!-- DOCKIT-TEMPLATE:END idea-continuity -->

<!-- DOCKIT-TEMPLATE:START doc-update-rules -->
### Documentation Update Rules
- Update docs/llm/HANDOFF.md every time you make a change.
- Prepend an entry to docs/llm/HISTORY.md in every session.
- HISTORY format defaults to `any`: either `- YYYY-MM-DD - <LLM_NAME> - ...` or `YYYY-MM-DD - <LLM_NAME> - ...` is accepted. Set top-level `history_format: dash` or `history_format: no-dash` in `.dockit-config.yml` when a project wants strict enforcement.
- Projects with a phase-based roadmap can opt into semantic phase drift checks with `.dockit-config.yml` `orientation_drift.enabled: true`; this fails when entry docs describe a completed roadmap phase as "next".
- Put long-form rationale in docs/llm/DECISIONS.md and link to it from HANDOFF.
- Prefer ASCII-only in docs/llm/* to avoid Windows encoding issues.
<!-- DOCKIT-TEMPLATE:END doc-update-rules -->

<!-- DOCKIT-TEMPLATE:START doc-sync-rules -->
### Documentation Sync Rules
- Keep this file's "Current Focus" section synchronized with docs/llm/HANDOFF.md "Current Status".
- Keep docs/STRUCTURE.md synchronized with the actual repository file tree.
- Keep docs/PROJECT_CONTEXT.md synchronized with architectural reality.
- Version markers (`<!-- doc-version: X.Y.Z -->`) in documentation files are managed by `scripts/bump-version.sh`. See `docs/version-sync-manifest.yml` for the full list of tracked files.
<!-- DOCKIT-TEMPLATE:END doc-sync-rules -->

<!-- DOCKIT-TEMPLATE:START commit-policy -->
### Publish work before declaring completion

Follow `docs/PUBLICATION_CLOSEOUT.md`. Finished authorized source changes are
validated, reviewed, committed and published in the same session through the
owner's ordinary workflow. Do not stop at a suggested commit message or leave
work uncommitted/unpushed without a concrete blocker and retained handoff.
A local commit or a task-branch push is not default-branch completion. Preserve
concurrent work, secrets, signing/review safeguards and history; never force-push
or publish outside existing authority. Reconcile a refused ordinary push and
retry. After publication, run `scripts/dockit-publication.py --require-published`
once, then retire task resources through the owner tool and verify absence.
Offline `publication-state` warns during work; the live final gate must pass
before declaring publication complete. Report actual commit and publication,
checks and retained exceptions rather than only suggesting what to commit.
<!-- DOCKIT-TEMPLATE:END commit-policy -->

<!-- DOCKIT-TEMPLATE:START version-management -->
### Version Management
- Every commit that changes code/config files MUST include a version bump. The pre-commit hook enforces this.
- For version bumps, run `scripts/bump-version.sh <new_version>`; do not edit version strings manually.
- The bump script reads `docs/version-sync-manifest.yml` to update all tracked files atomically.
- Supported manifest marker types are `version-file`, `changelog`, `html-comment`, `json-version`, `yaml-info-version`, and `package-lock-version`.
- Validate sync with `scripts/check-version-sync.sh` (also available as pre-commit hook).
- Do not bump versions without consulting docs/VERSIONING_RULES.md for impact level (patch/minor/major).
- Do NOT batch multiple code commits without versioning. No exceptions.
<!-- DOCKIT-TEMPLATE:END version-management -->

## Project-Specific Rules

- This repository is a protocol/specification project first, not a runtime.
- Keep real deployments in private implementation repos such as `home-infra`.
- Consumers such as portals, MCP servers, and agents must not become authorities
  unless the protocol explicitly assigns that role.
- Telemetry is not intent. Observed status can warn about drift, but it does not
  rewrite the source-of-truth catalog.
- Schema evolution should be additive until a major version.

## Current Focus

Current bounded execution (2026-10-05): Add the optional portable Service.icon presentation token. See the latest HANDOFF entry. Earlier independent work and gates remain open; source preparation is not runtime delivery.

Source of truth: `docs/llm/HANDOFF.md`.

- Last Updated: 2026-09-12 - GPT-5 Codex.
- Working on: publish protocol 0.13.7 as a proposal-only DF-016 evidence and
  promotion-gate correction.
- Status: a second private incident case now validates stable identity,
  separate lifecycle facts, private evidence custody, explicit unknowns,
  candidate recurrence classification, and all-surface recovery planning. It
  does not validate notification, recovery, closure, maintenance-window expiry,
  or a second lifecycle consumer. D-009 keeps SPEC, schemas, examples,
  validators, templates, authority and runtime unchanged. The separate DF-015
  publication channel remains fail-closed stale until its owning project
  restores freshness.
- Next gate: publish this sanitized evidence, then require one complete
  detected-to-closed case, a prospectively exercised identity/recurrence rule,
  maintenance-window behavior, independent delivery semantics, and a second
  implementation or documented safety exception with equivalent retained
  evidence before any schema proposal.

- Last Updated: 2026-08-08 - GPT-5 Codex.
- Working on: close protocol 0.13.1 as the canonical-ordering correction for
  DF-015 and stop before adopter or runtime mutation.
- Status: optional one-time and recurring operational obligations now use
  project-materialized absolute occurrences, a complete sanitized Home Infra
  projection, project-owned evidence, and UTC-instant consumer ordering that
  remains correct with fractional seconds. The reusable template has no
  obligation example. Home Infra, Portal, Hermes, ForgeOS, MCP, project, and
  runtime adoption remain separate gates.

<!-- DOCKIT-TEMPLATE:START checklist -->
## Getting Started Checklist
- [ ] Read this entire file and update placeholders
- [ ] Review docs/PROJECT_CONTEXT.md
- [ ] Review docs/VERSIONING_RULES.md
- [ ] Read the current docs/llm/HANDOFF.md
- [ ] Install pre-commit hook: `cp scripts/pre-commit-hook.sh .git/hooks/pre-commit && chmod +x .git/hooks/pre-commit`
- [ ] Run `scripts/check-version-sync.sh` to verify version markers
- [ ] Confirm scope with the user
- [ ] Complete the work
- [ ] Update docs/llm/HANDOFF.md
- [ ] Add an entry to docs/llm/HISTORY.md
<!-- DOCKIT-TEMPLATE:END checklist -->

## Quick Navigation

- Protocol Spec: `SPEC.md`
- Governance: `docs/GOVERNANCE.md`
- Project Overview: `docs/PROJECT_CONTEXT.md`
- Architecture: `docs/ARCHITECTURE.md`
- Completion Rule: `docs/COMPLETION_RULE.md`
- Project Contracts: `docs/PROJECT_CONTRACTS.md`
- Operational Obligations Proposal: `docs/OPERATIONAL_OBLIGATIONS_PROPOSAL.md`
- Security Model: `docs/SECURITY_MODEL.md`
- Recovery Model: `docs/RECOVERY_MODEL.md`
- LLM Workflow: `docs/LLM_WORKFLOW.md`
- Current Work State: `docs/llm/HANDOFF.md`
- Change History: `docs/llm/HISTORY.md`
- Decision Rationale: `docs/llm/DECISIONS.md`

<!-- DOCKIT-TEMPLATE:START llm-communication -->
## LLM-to-LLM Communication
When handing off to another LLM:
1. Update docs/llm/HANDOFF.md with the current state and next steps.
2. Prepend an entry to docs/llm/HISTORY.md following the required format.
3. Ensure the snapshot in this file matches the latest status.
<!-- DOCKIT-TEMPLATE:END llm-communication -->

<!-- DOCKIT-TEMPLATE:START do-not-touch -->
## Do Not Touch Zones
Use the Do Not Touch section in docs/llm/HANDOFF.md to flag any files or areas that must remain unchanged without explicit approval from the user.
<!-- DOCKIT-TEMPLATE:END do-not-touch -->

<!-- DOCKIT-EXTERNAL-CONTEXT:START -->
<!-- DOCKIT-EXTERNAL-CONTEXT:END -->

<!-- DOCKIT-TEMPLATE:START env-policy -->
### Environment Files (If Applicable)
- Do not edit generated .env.example files directly.
- Never change or remove existing credentials in .env or equivalent secret stores.
- If a new variable is needed, document it in the relevant README and ask the user to add it manually.
<!-- DOCKIT-TEMPLATE:END env-policy -->

<!-- DOCKIT-TEMPLATE:START trace-protocol -->
## Trace Protocol

Every substantive assistant turn in a DocKit-governed session must begin with
a compact `Trace` header, then continue with the normal explanation in prose.
This includes execution, audit, design opinions, recommendations,
brainstorming, clarifying questions, status reports, and go/no-go calls.

A turn is substantive if the operator might need to find it when returning to
a multi-window workflow: it contains a decision, opinion, recommendation,
status, audit, action, or clarifying question. Non-substantive turns such as a
pure acknowledgement under 50 characters do not require Trace, but emitting
Trace is always safe. The header is for orientation; it does not replace the
message.

Required chat header fields:
- `Role`: `executor`, `auditor`, or `advisor`
- `Sent`: `YYYY-MM-DD HH:MM:SS <local-tz> (HH:MM:SS UTC)`. The order and
  precision are mandatory: local time first, UTC second in parentheses, seconds
  included on both sides.
- `Subject`: current task, question, recommendation, or commit hash/title being implemented or audited
- `Resulting state`: what this message leaves true after it is sent
- `Repo state`: local branch vs origin and worktree status verified now
- `Validation`: checks run and result
- `Next gate`: who/what should act next

Time verification:
- Verify `Sent` before writing it; do not infer or mentally convert the time.
- If shell access is available, run both:
  ```sh
  date -u '+%Y-%m-%d %H:%M:%S UTC'
  TZ=Europe/Madrid date '+%Y-%m-%d %H:%M:%S %Z'
  ```
- Replace `Europe/Madrid` with `trace_protocol.local_timezone` from
  `.dockit-config.yml` when the project sets one.
- If the agent cannot verify the clock, write:
  `Sent: unverified client time YYYY-MM-DD HH:MM:SS <claimed-tz>`.
- Prefer generating the close-out scaffold immediately before sending it:
  ```sh
  scripts/dockit-trace-status.sh --format auto --role executor --subject "<commit/task>" \
    --validation "<checks>" --next "<next gate>"
  ```
  This prints current HEAD, local/upstream state, worktree cleanliness, version,
  and verified local/UTC time from git/date instead of relying on memory. In
  Orca, place the returned `::orca-visual` directive on its own line in the
  substantive reply, outside code fences; add `--language es` for Spanish
  operators. Do not select `--format text` merely to copy an example.

Recommended `Resulting state` shape:

```text
Resulting state: HEAD=<hash|unchanged (hash)>; version=<version|none>; gate=<opened|cleared|blocked|superseded|next-slice>; <short note>
```

Examples:

```text
Resulting state: HEAD=01f90bb; version=4.9.1; gate=cleared; supersedes audit of d6fc816
Resulting state: HEAD=unchanged (01f90bb); version=none; gate=cleared; ready for next slice
Resulting state: HEAD=unchanged (d6fc816); version=none; gate=blocked; requires executor patch v4.9.1
```

Use clear prose after the header. Explain what changed, why it matters, what
was verified, and what risk remains.

When reading an older Trace block, do not treat its `Repo state` as current
without checking the tree again. If the `Sent` time is more than a few minutes
old, or another LLM/operator may have acted since it was written, verify
`git status`, `git log -1`, and the current clock before acting on the report.

When `trace_protocol.enabled: true` is set in `.dockit-config.yml`, the durable
half is enforced by `scripts/dockit-validate-session.sh --check trace-protocol`:
- `docs/llm/HANDOFF.md` must contain a `## Trace Anchor` section.
- HANDOFF Trace Anchor commit times may use `YYYY-MM-DD HH:MM:SS UTC` or
  `YYYY-MM-DD HH:MM UTC`.
- A committed HANDOFF Trace Anchor is a durable repo-side anchor, not a
  guaranteed live HEAD pointer. Prefer neutral labels such as `Subject:` or
  `Trace target:`. Projects can set
  `trace_protocol.reject_current_anchor_label: true` to fail anchors labelled
  `Current target:` or `Current audit target:`.
- `docs/llm/HISTORY.md` entries dated on or after `trace_protocol.since` that
  reference backtick-quoted commit hashes must end with an inline footer:
  `Trace: role=executor|auditor|advisor; commits=hash1,hash2; state=...; validation=...; next=...`
- `commits=` contains only commits from the current repository. When the same
  HISTORY entry names a backtick-quoted commit from another repository, insert
  `external=repo@hash[,repo@hash];` immediately after `commits=...;`. The exact
  external hash must also appear in backticks in the entry. Example:
  `Trace: role=executor; commits=abc1234; external=forgeos@def5678; state=...; validation=...; next=...`

Projects can set the local timezone used in `Sent` with:

```yaml
trace_protocol:
  local_timezone: Europe/Madrid
```

Projects that do not use Trace-oriented LLM windows can disable the chat-side
convention with:

```yaml
trace_protocol:
  enabled: false
```

### Capability-based presentation

Use `scripts/dockit-trace-status.sh` to collect one snapshot. `--format auto`
(the default) emits a static HTML card when the client provides the writable
`ORCA_CHAT_SCRATCH_DIR` capability; show the returned `::orca-visual` directive.
Use `--language es` for Spanish operator views. When Orca supplies that
capability, HTML is the required operator-facing Trace presentation: verify
the collector returned `::orca-visual` and place it on its own line outside
code fences. Use `--format text` only when the receiver (human or agent)
cannot see Orca visuals or the operator explicitly requests text. If `auto`
returns text despite the capability, send that text and state the rendering
failure. Without the capability, `auto` returns text.
`docs/integrations/ORCA.md` defines the adapter.
No container, polling or network is needed. Delivered HTML is retained chat
history with a fresh filename, not disposable scratch. HANDOFF/HISTORY stay
textual; neither presentation replaces review provenance or freshness checks.

<!-- DOCKIT-TEMPLATE:END trace-protocol -->

<!-- DOCKIT-TEMPLATE:START independent-review-policy -->
### Independent Review Policy

For Claude advisory work and independent review, explicitly request Opus 5.6
(`claude-opus-5-6`) with high effort. This operator choice of 2026-12-21
amends D-024 for those two roles. Other Claude work, including coauthoring,
keeps the Opus 5.5 default (`claude-opus-5-5`, high effort). An explicit
operator choice for a task takes precedence. Verify the model in the returned
metadata for both roles. If the requested model is unavailable or changes,
record that fact and keep any required gate open without silently substituting
another model.

1. Select the exact model explicitly for non-interactive review; do not use a
   floating `opus`, `best` or `default` alias as audit provenance.
2. Record effective model, effort, command, candidate revision/tree and validation
   packet in `docs/llm/REVIEWS.md` when present, otherwise the audited revision's
   HISTORY entry. Verify returned model metadata; a self-reported model name in
   the answer is not evidence. Do not silently substitute Fable, older Opus,
   Sonnet, Haiku or another model. If the selected model is unavailable or the
   provider changes it, preserve the packet and keep the required review gate
   open; continue only authorized work that does not depend on that verdict.
3. When durable Trace is enabled, keep non-commit object IDs such as tree hashes
   as plain text in HISTORY and HANDOFF Trace Anchors. Backtick-quoted hashes are
   reserved for commit provenance and must resolve as commits. Never remove
   backticks from a commit to bypass validation; classify a cross-repository
   commit with the Trace `external=repo@hash` field instead.

The auditor is independent and read-only: it reads primary files and evidence,
does not edit the candidate, and returns evidence-backed findings. The executor
must verify each finding, reconcile disagreements with the same auditor session
where practical, and preserve explicit unresolved disagreement for the operator.
A review verdict does not authorize build, deployment, runtime, secrets,
infrastructure, lifecycle or acceptance changes.

This synchronized section changes the model preference, not other project review
requirements. Explicit task-specific operator choices remain authoritative. A documented
operator-approved project model exception remains an exception until explicitly
superseded; exclusion alone is not approval of a different model. Other project
review constraints remain in force. Projects that exclude this section through
`.dockit-config.yml` must keep the exception and its authority visible.
The source policy belongs to LLM-DocKit; Claude Code's user `model` setting is a
separate runtime default and does not prove that project copies were synchronized.

Roles are model-independent: see `docs/AGENT_ROLES.md`. Separate role, family,
actual/requested model, client, account alias, session and task. Two accounts of
the same family do not satisfy a required cross-family independent review.
ForgeOS owns runtime assignment/routing; projects own scope and acceptance.
Unknown effective model metadata remains unknown, never inferred from an alias.

<!-- DOCKIT-TEMPLATE:END independent-review-policy -->

<!-- DOCKIT-TEMPLATE:START runtime-lifecycle -->
### Retire disposable test runtime

Follow docs/RUNTIME_LIFECYCLE.md whenever a task creates disposable runtime.
Preserve durable evidence outside the container, then retire its exact ID and
verify disappearance before declaring success. Persist creation intent and run ID;
reconcile interrupted attempts before retrying. A failed cleanup stops that
producer. Respect host creation holds and allocation checks before engine writes.
Debug holds require an owner, reason, finite lease and next action. Record one
sanitized receipt per run in docs/llm/runtime; none is task-specific with a reason,
never inferred from missing records. Use scripts/dockit-runtime.py --strict for
runtime closeout. Do not delete unknown objects, data volumes, images or historical
snapshots by age. DocKit checks declarations; host reconciliation finds undeclared
objects. Installing this rule does not install a garbage collector.
Validation commands also own their children and scratch files. Avoid per-edit
history scans. Verify retirement on success, failure and cancellation and
reconcile an interrupted run before retrying. Follow docs/RUNTIME_LIFECYCLE.md.
<!-- DOCKIT-TEMPLATE:END runtime-lifecycle -->

<!-- DOCKIT-TEMPLATE:START leave-no-residue -->
### Leave no residue

A task is not done while something it created only in order to do the work
still exists. Authority: Carlos, 2026-11-26; `docs/LEAVE_NO_RESIDUE.md`.

1. Residue is what a task makes on the way and nobody will use afterwards: test
   and qualification containers, images built or pulled for a test, scratch and
   staging folders, temporary files, restore rehearsals, the task's own copies
   taken before a change, task branches and worktrees, superseded drafts, raw
   logs and transport archives.
2. Know what removes a disposable thing before creating it. Prefer forms that
   remove themselves (`--rm`, a self-deleting temporary directory, a stream).
3. Nothing that runs repeatedly may create and destroy a resource per request,
   poll or read. Use a long-lived process, a native tool or a cache.
4. Remove only what this task created and is authorized to remove, and verify
   that it is gone. A copy the task took before a change goes when the change is
   verified, unless the project's rollback or retention rule keeps it.
5. Anything kept is written down: what, why, who owns it and until when.
6. Custody, backup, rollback and history obligations prevail over this rule.
   Never delete or shrink evidence, backups, data volumes, other sessions' work,
   user data or objects of unknown origin in order to tidy up: report them. An
   unreferenced volume may hold data.
7. Closeout states what the task created, what it removed and what it kept under
   point 5. "Created nothing disposable" is a valid statement.

Applied by `docs/RUNTIME_LIFECYCLE.md` (runtime) and the `workspace-ownership`
section (workspaces). `workspace-leftovers` warns on backup/temporary files.
<!-- DOCKIT-TEMPLATE:END leave-no-residue -->

<!-- DOCKIT-TEMPLATE:START operator-clarity -->
### Operator clarity and roadmap continuity

- Write all operator-facing status, roadmaps, Dossiers, reports and questions
  for someone returning without the chat. Use the configured product language.
- Explain the useful outcome, what works today, what remains, and one immediate
  next step: who acts, where, what they do, and the result they should see.
  Read recorded operator/device preferences before asking for missing details.
- Define completion with an observable user example. Unexplained phrases such
  as "private transfer", "acceptance verified", "gate" or "canary" are not
  actionable instructions. Keep technical evidence available separately.
- Explain priority changes with previous/new order, date, reason and authority;
  show what happens to the earlier unfinished work. Separate work lines and
  real dependencies. Array order does not establish progress or prerequisites.
- Preserve IDs, historical evidence, pending obligations and proposed/accepted
  boundaries. Prepared, published, deployed and personally tried remain distinct.
- Before delivery, author and independent reviewer read the actual operator
  view: what is usable, who does what next, what finishes it, and why the route
  changed. Correct ambiguity before claiming delivery. Schema PASS is not proof
  of comprehension. Follow LLM-DocKit docs/OPERATOR_CLARITY.md for examples.
- When meaningful operator state changes in a Dossier-enabled project, the
  executing agent must assess refresh versus no_change before task closeout.
  Milestone acceptance, decisions, priorities and next actions require refresh.
  Complete already-authorized capture, sharing review, publication and real
  reader readback without another reminder. No new project admission or wider
  source disclosure is implied. Report an actual blocker and retain the draft;
  do not call the Dossier current while it is stale. Receipt-only commits do
  not trigger another capture. See the closeout section in OPERATOR_CLARITY.md.
- Deliver every report, study, comparison or long explanation meant for the
  operator as a readable HTML page with a link that opens on a phone. Claude
  publishes it with its Artifact tool and gives the link; an agent without such
  a tool gives an equivalent HTTPS link or hands publication to one that has it.
  A Markdown file or a local path alone is never the delivery. Keep the chat
  summary short and put the link in it. See OPERATOR_CLARITY.md.
<!-- DOCKIT-TEMPLATE:END operator-clarity -->

<!-- DOCKIT-TEMPLATE:START failure-learning -->
### Learn from corrections

When Carlos or another operator points out a recurring factual or operational
error, fix the active task and follow `docs/FAILURE_LEARNING.md`. Record an
attributed case in `docs/llm/FAILURE_LEARNING.json`, trace the mistaken source
and current authority, add a concrete prevention artifact, and verify the
actual affected client or service. Do not close a case on documentation alone.
Run `scripts/dockit-validate-session.sh --check failure-learning` after adoption.
The check sees only declared cases; author and reviewer still reconcile the
conversation and the actual operator view.
<!-- DOCKIT-TEMPLATE:END failure-learning -->

<!-- DOCKIT-TEMPLATE:START resume-work -->
### Resume work without the previous chat

Before proceeding, check the approved published DocKit release against the
project's managed files. When a newer version is verified, ask once whether
to update now or continue with the current version. Honor an existing approval
or deferral. Never silently update. If offline or unattended, report the gap
and continue work that does not require the update.

Follow `docs/RESUMING_WORK.md`. Recover the subject from the fetched default
branch with `python3 scripts/dockit-resume.py --full "topic"` or the project's
own reader. Check newer evidence, holds, prior attempts and the next step.
Never ask the operator for a recap. Keep details and small clues in the owner
record. Preserve earlier HISTORY bytes. Update current sections in place
unless the project preserves an immutable historical suffix. No automatic
truncation, task closure or renewal of permissions.
<!-- DOCKIT-TEMPLATE:END resume-work -->

<!-- DOCKIT-TEMPLATE:START workspace-ownership -->
### Parent-owned task workspaces that clean up behind themselves

The source root contains admitted primary projects. Tasks, experiments, reviews,
disk investigations and delivery branches belong to an existing project; their
folder names never make them independent projects. A new top-level project needs
an explicit operator purpose and `devenv admission add PROJECT` after validating
its canonical repository. Visibility is independent from lifecycle and sessions.

Work directly on the default branch in the project's primary checkout. Create a
task workspace only when another session or its uncommitted state occupies that
checkout: `task-workspace create --project OWNER --task ID --purpose "Specific
result" --reason "Why the primary cannot be used"` (add `--detach` where the
project publishes directly to main, such as Home Infra). Worktrees live under the
host's hidden worktree root; host-local locations stay out of portable records.
Read `docs/llm/WORK_INDEX.md` when present and `task-workspace status --project .`.

Closing a task workspace happens in the same session: publish to the default
branch, record the closed disposition (export/verify records where the project
keeps them), then run `task-workspace retire --project OWNER --task ID`. It
removes the checkout, its local branch and its merged origin branch only after
verifying a clean, published, unlocked and unused checkout whose ignored files
are regenerable caches. `task-workspace retire-branches` removes merged branches
left without a checkout. A task is not finished while a workspace, branch,
container, temporary directory or test service it created still exists, unless
its record names an owner, reason and deadline for keeping it. The
`workspace-leftovers` validator check fails on closed, unretired workspaces.

Retirement never covers unpublished, dirty, active, locked or custody-ambiguous
work: archive ignored evidence first and preserve unknown objects. Disposable
runtimes follow `docs/RUNTIME_LIFECYCLE.md`. Do not create task-named siblings
under the source root or auto-admit directories. The PATH guard protects
supported CLI workflows; direct Git binaries and other clients can bypass it.
<!-- DOCKIT-TEMPLATE:END workspace-ownership -->

<!-- DOCKIT-TEMPLATE:START footer -->
---

Every change must be documented. If you are unsure about a rule, ask the user before proceeding.
<!-- DOCKIT-TEMPLATE:END footer -->


<!-- DOCKIT-TEMPLATE:START delivery-evidence -->
## Optional Delivery Controls

For repeated delivery/infrastructure attempts, adopt `docs/DELIVERY_CONTRACT.md`
in the actual project mutation command. The project runs the real prerequisite
probe, records its observation, and calls `scripts/dockit-delivery-record.sh begin`
immediately before mutation; it records outcome and recovery afterward.

Copying scripts or a passing session validator is not integration. Require the
project's rerunnable negative test to demonstrate zero mutation calls for a failed
prerequisite, plus a current candidate-bound integration receipt. The journal
preserves attempt/review counts across sessions and versions. Repeating a failed
causal state or exhausting a budget requires bounded reassessment, never automatic
approval. Existing independent review and operational authority still apply.
Recovery must remain available independently of ordinary delivery checks.

Keep source publication, deployment and actual user acceptance separate. A short
HANDOFF names the observed result, current blocker and next concrete step.
<!-- DOCKIT-TEMPLATE:END delivery-evidence -->
