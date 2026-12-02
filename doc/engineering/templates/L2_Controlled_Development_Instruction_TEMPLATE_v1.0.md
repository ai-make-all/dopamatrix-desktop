# DopaMatrix L2 Controlled Development Instruction — TEMPLATE v1.0

**Purpose:** A reusable, Codex-executable instruction for one approved L2 Work Package. It turns the approved C1/C2-L2/C3 controls into an execution sequence without creating a second L2 governance system.

**Status:** C4-03 OWNER APPROVED / CLOSED (RETRO-C4-03; 2026-12-01). The underlying L2 engineering and review rules were already approved under `RETRO-C2-L2-01`; this document operationalizes those rules and does not amend them.

**Canonical repository location (OWNER APPROVED; repository application pending):**
`doc/engineering/templates/L2_Controlled_Development_Instruction_TEMPLATE_v1.0.md`

**Related approved templates and records:**
- `L2_Independent_Review_Record_TEMPLATE_v1.0.md` — one completed record per L2 WP.
- `L0_L1_Development_Instruction_TEMPLATE_v1.0.md` — do not use to downgrade an L2 task.

**Authority boundary:** This template is not itself an engineering authorization, design approval, technical review approval, independent verification result, Gate pass, Merge permission, or Release authorization. The actual WP and its explicit stage/action authorizations remain authoritative.

---

## 0. Execution rule for Codex

Execute only the currently approved stage of the identified WP.

- Read the WP, approved AC, applicable contracts, decisions, existing Gate definitions, and repository instructions before acting.
- Do not invent, rename, bypass, or mark an existing project Gate as passed.
- Do not treat AI agreement as independent human technical approval.
- Do not cross an unapproved stage boundary. When a required human/technical decision is pending, stop at that boundary and return the requested evidence.
- Do not modify this template, `AGENTS.md`, frozen contracts, decisions, or unrelated files unless the WP explicitly includes that change and the required Owner approval exists.
- Missing or ambiguous permissions mean `NO`.
- Preserve the worktree and evidence on STOP.

This template is intentionally stage-controlled. It is not the L0/L1 “one instruction runs through every stage without waiting” model.

## 1. WP identity and L2 classification

- WP ID / title: `[WP-ID — title]`
- DU / version / delivery track: `[... ]`
- Task Owner: `[... ]`
- Primary Author / Writer: `[... ]`
- Technical Reviewer (must be independent of the primary author): `[... ]`
- Reviewer competence domain and basis: `[... ]`
- Independent Verification owner / executor: `[... ]`
- Repository and exact local path: `[... ]`
- Workspace / Clone / Worktree: `[... ]`
- Authorized feature branch: `[... ]`
- PR base branch: `[exact branch; do not assume main]`
- Starting HEAD SHA: `[... ]`
- Applicable WP / AC / Contract / Decision / Gate references: `[... ]`

### 1.1 Why this is L2

Select the actual trigger(s) and explain the consequence:

- [ ] Irreversible or difficult-to-reverse data operation
- [ ] Tenant isolation / authentication / authorization / security boundary
- [ ] Backup, restore, recovery, anti-rollback, or data-integrity boundary
- [ ] Concurrency, state machine, idempotency, or task-lifecycle boundary
- [ ] Shared contract / schema / cross-module semantic boundary with high failure impact
- [ ] Installation, update, migration, rollback, or release-chain integrity
- [ ] Other high-consequence risk: `[explain]`

**Failure impact / blast radius:** `[... ]`  
**Reversibility and recovery capability:** `[... ]`  
**Detectability if failure occurs:** `[... ]`  
**Why L1 controls are insufficient:** `[... ]`

Do not classify a task as L2 merely because it is large, touches many files, or is difficult. Classify by consequence, blast radius, reversibility, detectability, and recovery capability. If the evidence does not support L2, stop and ask the Owner to reclassify; Codex must not self-downgrade the task.

## 2. Minimum-sufficient engineering plan

**Default plan:** One L2 = one WP, one Design & Risk Review, one focused Implementation Review, and one set of Independent Verification.

- Planned WP count: `[normally 1]`
- Planned design review: `[normally 1]`
- Planned focused implementation review: `[normally 1]`
- Planned independent verification set: `[normally 1 coordinated set]`
- R1/R2/R3/R4 dimensions selected for this risk: `[select and explain]`

Do not create four separate reports simply because R1–R4 exist. R1–R4 are risk-review dimensions, not a requirement to generate four documents or four approval ceremonies.

### 2.1 Exceptional split proposal — only when triggered

Consider multiple WPs/cycles only if at least one applies:

- irreversible data operation requiring a separately controlled preparation/execution/recovery boundary;
- genuine multi-stage dependency where a later stage cannot safely begin until a prior deliverable is independently accepted;
- major security risk requiring a distinct containment, implementation, or verification boundary.

If a trigger applies, do **not** split automatically. Prepare a short decision request:

- Trigger and evidence: `[... ]`
- Smallest single-WP alternative: `[... ]`
- Proposed split and dependency: `[... ]`
- Additional review/test/coordination cost: `[... ]`
- Schedule impact: `[... ]`
- Risk of not splitting: `[... ]`

Wait for explicit Owner approval before creating multiple WPs or cycles. Do not expand governance for hypothetical future needs.

## 3. Scope, invariants, and boundaries

### 3.1 Expected outcome

`[Describe the exact business/technical outcome and observable acceptance result.]`

### 3.2 In scope

- `[... ]`

### 3.3 Out of scope

- `[... ]`

### 3.4 Critical invariants

| ID | Invariant that must remain true | Why it matters | Authoritative source |
|---|---|---|---|
| INV-01 | `[... ]` | `[impact]` | `[AC / contract / design / decision]` |
| INV-02 | `[... ]` | `[impact]` | `[source]` |

### 3.5 Failure / abuse / recovery scenarios

| Scenario | Expected safe behavior | Required verification? | Reason if N/A |
|---|---|---|---|
| Normal | `[... ]` | `[Yes/No]` | |
| Abnormal input / permission | `[... ]` | `[Yes/No]` | |
| Boundary / duplicate / capacity | `[... ]` | `[Yes/No]` | |
| Fault / interruption | `[... ]` | `[Yes/No]` | |
| Recovery / restart | `[... ]` | `[Yes/No]` | |
| Security / isolation | `[... ]` | `[Yes/No]` | |

Only select scenarios relevant to the actual risk, but every excluded high-consequence scenario needs a reason. Verification expectations must be derived from approved requirements, design invariants, and risk scenarios—not solely reverse-engineered from the implementation.

## 4. Explicit authorization matrix

Fill every action for this WP. Blank, inherited, or ambiguous values mean `NO / NOT GRANTED`.

| Action | Authorization / boundary |
|---|---|
| Read-only repository/source inspection | `[YES within WP scope / NO]` |
| Source / test / in-scope config write | `[YES / NO; exact write set]` |
| Schema / migration / data mutation | `[YES / NO; exact operation, target, backup and recovery conditions]` |
| Git Local Write (Stage / Commit) | `[YES / NO]` |
| Push Feature Branch | `[YES / NO; exact branch]` |
| WIP Push | `[YES / NO; only with Push Feature Branch = YES]` |
| Create / Update Draft PR | `[YES / NO; exact base and feature branch]` |
| Ready for Review | `WP Owner only` |
| Codex Merge | `NO` |
| Push integration / protected branch | `NO unless separately authorized by the applicable integration process; never infer permission]` |
| Force Push / history rewrite | `NO` |
| Build / Installer / Release / production operation | `NOT GRANTED; E process and separate authorization apply` |
| Gate transition / risk acceptance | `Human decision-maker named in the existing contract/Gate only` |

For any data/schema/recovery/security operation, describe the exact permitted action and prohibited actions. A generic “implementation authorized” statement is not sufficient for an irreversible or production-impacting operation.

## 5. Stage 0 — Preflight and authorization admission

Before any write:

1. Confirm repository root, exact workspace, branch, starting HEAD, remote, and PR base.
2. Read the WP, AC, relevant contracts/decisions, existing Gate requirements, and repository instructions.
3. Inspect `git status`, staged/unstaged diff, untracked files, and relevant existing evidence.
4. Confirm the L2 trigger, impact boundary, critical invariants, expected write set, and explicit authorization matrix.
5. Confirm named Owner, primary author, competent independent technical Reviewer, and independent verification executor.
6. Confirm no existing Gate/HOLD or frozen contract is being bypassed.
7. Confirm the required test environment, test data isolation, backup/restore prerequisites, and evidence capture method.

**Stage 0 exit:** all required facts and permissions are clear. If not, report `BLOCKED / PREFLIGHT_INCOMPLETE`. Do not begin implementation.

## 6. Stage 1 — R1 Design & Risk Review (before implementation)

Codex prepares a concise Design & Risk Pack inside the existing WP/Assurance Pack; do not create a separate long-lived architecture document unless the Owner explicitly requests one.

Required content:

- affected components, data flows, trust boundaries, tenants, and external dependencies;
- critical invariants and their authoritative source;
- normal, abnormal, boundary, fault, recovery, and security scenarios selected for this risk;
- proposed design and key state/data/permission/transaction/concurrency behavior;
- failure containment, fail-closed behavior, rollback/recovery, and compatibility assumptions as applicable;
- options considered, selected option, and material trade-offs;
- risk-to-verification mapping and test environment;
- unresolved assumptions, out-of-scope items, and residual risks.

AI may investigate, map dependencies, enumerate risks, compare options, and draft tests. A qualified human must confirm critical technical assumptions and the Owner must confirm business scope and risk acceptance boundaries.

**Stage 1 decision:**
- `APPROVED TO IMPLEMENT` — named Owner and required technical approver accept the design boundary.
- `BLOCKED` — a critical assumption, contract, risk treatment, or reviewer competency remains unresolved.
- `REVISE DESIGN` — return with specific findings; do not code against an unapproved design.

Do not start Stage 2 until the required R1 decision is recorded in the existing WP/decision evidence.

## 7. Stage 2 — Controlled Implementation

After Stage 1 approval:

- Implement only the approved design and write set.
- Keep one primary writer for this WP.
- Use existing interfaces/contracts; do not silently change shared semantics.
- Add/update tests directly related to the approved risks and acceptance criteria.
- Keep implementation changes and evidence attributable to this WP.
- Run developer self-tests and relevant automated checks; record exact commands, environment, exit status, and actual results.
- Do not execute production data operations, irreversible migrations, restore, release, or other specially controlled actions unless the exact action and its prerequisites are separately authorized.
- Do not treat mocks or fixtures as substitutes for required real integration, fault, or recovery verification.
- Do not merge or claim a Gate passed.

If implementation reveals a design flaw, scope expansion, new L2 trigger, contract change, or risk increase, STOP. Return to the Owner with evidence and a minimal change proposal. Do not self-approve a design amendment.

## 8. Stage 3 — R2 Focused Implementation Review

After implementation is ready for review:

1. Fix the candidate Target SHA and provide the Base-to-Target Diff.
2. Prepare changed-file inventory, relevant source context, self-test outputs, static/dependency/security check results, and unresolved items.
3. The primary author must not act as the independent technical approver.
4. A competent independent Reviewer examines the high-risk paths and whether the implementation matches the approved design. Review critical code paths; do not demand line-by-line reading of unrelated files.
5. Use the approved AI-first review sequence:
   - Codex performs a read-only initial review of the exact Target SHA.
   - ChatGPT cross-reviews the approved WP/design, critical Diff/source, risk scenarios, and actual evidence; the operator must actually provide the material and return the findings. Do not claim a cross-review happened if it did not.
   - Codex gives one focused, read-only evidence response to concrete findings.
   - The qualified human Reviewer makes the technical decision.
6. Record findings with file/symbol/line or artifact location, risk, evidence, owner, and blocking status.

**Review timebox:** Active human Reviewer time is at most 30 minutes, starting only when the complete Review Pack and exact Target SHA are ready. AI computation, CI, long-running tests, specialist testing, and external waiting are asynchronous and excluded from active review time, but required evidence must still complete before approval.

**Clarification limit:** Standard path allows at most one focused clarification round trip. If a code change, scope expansion, new risk, or additional long-running verification is required, mark the current review `BLOCKED`; fix/verify separately and review the new Target SHA.

**Stage 3 outcomes:**
- `APPROVE`
- `APPROVE_WITH_ACTIONS` — non-blocking actions only, each with owner and due point
- `BLOCKED`
- `REJECT`
- `BLOCKED / NEEDS_DEEPER_REVIEW`

If the Reviewer lacks competence, do not substitute agreement from two AI agents. Arrange a one-time external expert review, reduce scope to what the team can validate, or defer the work.

## 9. Stage 4 — R3 Independent Verification

Build the verification set from the approved risk/invariant matrix:

`Risk / Invariant → Expected Result → Independent Test Method → Actual Result → Evidence`

Requirements:

- Test expectations must come from approved AC/design/invariants, not only from code generated by the implementation agent.
- Prefer execution by a non-primary writer or in an independent environment for critical tests.
- Record exact version/Target SHA, environment, commands or manual steps, test data, logs, and actual outcomes.
- Select normal, abnormal, boundary, fault, recovery, and security scenarios according to the actual risk. Explain N/A items.
- For data recovery, verify post-recovery integrity and real business usability; a successful recovery script exit code alone is insufficient.
- Long-running stress, fuzz, fault-injection, recovery, and specialist tests may run asynchronously, but cannot be omitted to meet the 30-minute review target.
- A test that was not run is `NOT RUN`; environment failure is `BLOCKED`; neither is `PASS`.

**Stage 4 exit:** all required independent verification has passed and its evidence is linked, or the WP is explicitly `BLOCKED`. Do not claim independent verification based only on developer self-test or AI-generated test descriptions.

## 10. Stage 5 — R4 Release & Operational Review (when applicable)

R4 is required only when this WP changes release/operational readiness or its applicable contract/Gate requires it.

Check the relevant items:

- artifact identity, provenance, integrity/signature/hash;
- migration and compatibility;
- backup and restore readiness;
- interruption and rollback/recovery procedure;
- monitoring, diagnostics, and operational ownership;
- clean-environment installation/update and post-update verification, if in scope.

Record `N/A` with a reason when R4 is genuinely outside the WP. Formal Build, Installer, production deployment, and Release remain under E and require separate authorization. Codex must not infer those permissions from L2 approval.

## 11. Stage 6 — L2 Review Record, residual risk, and handoff

Complete exactly one `L2 Independent Review Record` for this WP using the approved team template:

`L2_Independent_Review_Record_TEMPLATE_v1.0.md`

Store the completed record with the existing WP / PR / Assurance Pack. Do not create a global review ledger or duplicate the approved Review SOP.

Keep these decisions separate:

- Technical Reviewer decision: `APPROVE / APPROVE_WITH_ACTIONS / BLOCKED / REJECT`
- Independent Verification status: `PASS / FAIL / BLOCKED / NOT RUN`
- Owner residual business-risk decision: `ACCEPT / REJECT / DEFER`
- Existing project Gate status: actual state only, with authoritative reference
- Merge / Release authorization: only the separately named authorized person/process

A technical `APPROVE` does not automatically accept business risk, pass a Gate, authorize Merge, or authorize Release.

## 12. Git, PR, and evidence handling

Follow the approved C3 SOP and the explicit permissions in Section 4:

- One code WP normally maps to one PR; the PR contains only this WP.
- Stage/Commit, Push Feature Branch, WIP Push, and Create/Update Draft PR are separate permissions.
- Commit Message: `<WP-ID>: <imperative change summary>`.
- Explicitly stage only intended files; review staged Diff.
- Push only to the exact authorized WP branch and verify remote SHA.
- Keep PR Draft until the WP Owner explicitly confirms Ready for Review.
- `Codex Merge: NO`; Merge is a separate permission performed by the designated human Integrator.
- Build/Installer/Release are not granted by this template.

After each authorized Git action, record actual SHA and state. If an action is not authorized, stop at the last authorized point and report it. Do not rewrite history or automatically reconcile a divergent remote.

## 13. STOP conditions

Stop the affected write/operation path and preserve the worktree when:

- Stage 0 facts, scope, reviewer competence, or permissions are incomplete;
- R1 design approval is missing or the implementation would depart from the approved design;
- a new risk, shared contract, schema, data, Tenant, auth/security, concurrency, restore, installation/update, or irreversible-operation boundary appears;
- the required technical Reviewer is not independent or competent;
- Review Pack / Base SHA / Target SHA / key Diff / required evidence is incomplete;
- a critical finding remains unresolved or a required independent test fails;
- 30 minutes expires with a key finding or evidence gap unresolved;
- required verification cannot run and no approved substitute exists;
- a Gate/HOLD, frozen contract, or Owner decision would need to be bypassed;
- Git/remote/Build/Release action is not explicitly authorized or its result is uncertain.

On STOP: do not broaden scope, self-downgrade risk, clean/reset the repository, rewrite history, or claim PASS. Report observed facts, evidence, impact, completed stage, outstanding stage/decision, and the smallest options with cost/schedule trade-offs. Wait for the named decision-maker.

## 14. Codex final delivery report — minimum L2 facts

Report facts only:

1. WP / DU / version / L2 trigger / Owner / author / technical Reviewer / verification executor.
2. Approved scope, write set, and any Owner-approved split.
3. R1 design decision and reference.
4. Actual changed files and concise Diff summary.
5. Tests: exact command, environment, exit status, actual result, and Target SHA.
6. R2 review: Reviewer competence, exact Target SHA, active minutes, AI review evidence, findings, decision.
7. R3 independent verification: risk-to-test mapping, executor/environment, evidence, and unresolved items.
8. R4 status: PASS / FAIL / BLOCKED / N/A with reason, where applicable.
9. Completed `L2 Independent Review Record` location.
10. Technical decision, Owner risk decision, existing Gate state, and next authorized action — kept separate.
11. Git state: branch, Base/Target SHA, Commit/remote SHA/PR URL only if actually performed and verified.
12. Permissions not granted, STOP reason, residual risks, and next human action.

Do not report a single generic “L2 PASS” when the technical review, independent verification, Owner risk acceptance, Gate, Merge, and Release are separate states.

---

## 15. Start instruction

Start with Stage 0 only. Read and verify the WP and applicable source contracts/decisions, then report whether the L2 admission conditions are complete.

Do not begin implementation until Stage 0 is complete and the required Stage 1 design decision has been recorded. After each stage, continue only through the next explicitly approved stage. Stop at every unapproved stage boundary or STOP condition and return the required evidence. Do not ask for new instructions for routine actions already authorized within the current stage.
