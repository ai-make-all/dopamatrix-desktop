# DopaMatrix WP Delivery Report — TEMPLATE v1.0-R1

**Purpose:** A concise, evidence-linked delivery report for one Work Package (WP). It records what was actually completed, what was verified, what remains open, and what action is next. L0/L1 reports omit inapplicable sections/rows; L2 reports retain all applicable assurance evidence.

**Status:** C4-04 OWNER APPROVED / CLOSED (Owner approval: 2026-12-01; approved revision: v1.0-R1). This revision changes template-use guidance and removes default N/A filling; it does not change the approved WP status model, Acceptance Matrix, Gate contracts, C3 Git/PR/Merge rules, Release Engineering rules, or Operations acceptance rules.

**Canonical team template location after Owner approval (OWNER APPROVED; repository application pending):**
`doc/engineering/templates/WP_Delivery_Report_TEMPLATE_v1.0.md`

**Storage of a completed report:** Store the completed report with the existing WP / PR / Assurance Pack. Do not create a global delivery-report ledger. The master template lives in the canonical template directory; completed reports live with their WP evidence.

---

## 0. How to use this report

- Create one report per WP at a meaningful handoff point: formal submission for review, a blocked/paused handoff, or WP closure.
- If the same WP resumes or its reviewed Target SHA changes, update the same report with a dated revision/addendum. Do not create a new report for every Codex step.
- This is one adaptive master template, not a mandatory 13-section form. Complete only the sections and rows applicable to the WP's approved scope, actual work, engineering risk, and handoff event.
- Omit entire inapplicable sections and individual inapplicable rows from the completed report. Do not leave empty headings, retain unused example rows, or write `N/A` merely to mirror the master template.
- Distinguish states accurately: `NOT_RUN` means a required check was not run; `NOT_AUTHORIZED` means the action lacked permission; `BLOCKED` means a required action/check cannot proceed because of a blocker; `NOT_YET_AVAILABLE` means required evidence is not available yet. Use `NOT_APPLICABLE` only when an applicable authoritative rule explicitly permits it and its reason/approval is recorded (for example, the approved pure-document Post-Merge Smoke exception). Use literal `N/A (reason)` only if an authoritative source explicitly prescribes that value. Never turn missing evidence into PASS.
- Keep the WP as the unique task source of truth. This report is an evidence-linked summary, not a second WP, issue tracker, test log, Review Record, or Version Delivery Plan.
- Link to existing AC/AS, contracts, decisions, Gate evidence, test reports, logs, screenshots, artifacts, commits, and PRs. Do not copy their full contents.
- A workflow approval or this report does not grant source-write, Git, Push, PR, Merge, Build, Installer, Release, Gate-transition, or production-operation permission.
- Do not use a percentage-complete field. Report actual scope, evidence, state, blockers, and next action.

### L0/L1 usage

- Sections 1–3 are the normal minimum. Keep the WP Delivery State in Section 3 and add other status dimensions only when applicable.
- Add other sections only when they record actual work, a required check, a material boundary/risk, or a meaningful handoff. Include Section 12 when a next action or handoff exists.
- For L0/L1 implementation WPs, Section 7 records Developer Self Review. Include the separate task-specific Review/retest row only when required by the approved WP rule or actually performed; do not create a universal second-person L1 Review or functional-retest requirement.
- Omit L2-only review and independent-verification rows. Do not fill every status dimension, test category, Git event, release field, dependency type, or effort field by default.
- Preserve the approved L0/L1 minimum delivery facts in existing fields: per-AC results (6.1), changed files/Diff (5), test command/environment/exit code/result (6.2), auto-repair rounds `0/1/2` and remaining failures (Section 2 Actual result), Self Review findings/disposition (7), Repository/Branch/Starting HEAD/Final HEAD (8), Commit/verified Push SHA/Draft PR URL only when performed (8), permissions not granted and exact STOP point (Section 2 Delivery conclusion), and deferred debt/risks/next human action (10/12). Do not add duplicate fields.

### L2 usage

- Complete all sections and rows applicable to the approved L2 scope, especially risk/status, acceptance and verification, independent Review, Gate, dependencies, and residual-risk evidence.
- Link the completed `L2_Independent_Review_Record` in Section 7. Do not duplicate its AI review, detailed findings, scenario matrix, R3 verification details, or Review SOP in this report.
- Technical Review, independent verification, Owner risk acceptance, Gate status, and Operations Readiness remain separate decisions/states.

### Evidence and authority

- Record only actions that actually occurred, or required actions/checks that remain `NOT_RUN`, `NOT_AUTHORIZED`, or `BLOCKED` and matter to the handoff.
- If an item is irrelevant, omit its row/section. If it is applicable but incomplete, record its exact state and evidence; do not hide it by omission.
- The Version Delivery Plan remains the authoritative source for delivery roll-up and H measurement. This report links to it; it does not create a second delivery or effort ledger.

## 1. Report and WP identity

| Field | Value |
|---|---|
| Report revision / date | `[v1 / YYYY-MM-DD; update same report for later revisions]` |
| Version | `[e.g. 1.6]` |
| Delivery Track | `[Track ID / name]` |
| Delivery Unit (DU) | `[DU ID / name / type: Operator-facing / Engineering Enabler / Control-Gate]` |
| Work Package (WP) | `[WP ID / title]` |
| Existing Engineering ID(s) / Issue | `[exact IDs and links; include only when applicable]` |
| Task Type | `[FEATURE / BUGFIX / ENGINEERING_ENABLER / DOC / OTHER]` |
| Product Priority | `[source value; keep separate from Engineering Risk]` |
| Engineering Risk | `[L0 / L1 / L2 — exact approved WP value]` |
| Approved WP Owner | `[name / role]` |
| Primary Executor / Author | `[name / role]` |
| Reviewer / Integrator / Operator (as applicable) | `[name / role; include only assigned roles and distinguish them]` |
| Report prepared by | `[name / Codex / role]` |
| Authoritative Version Delivery Plan | `[file path + version + exact WP row/link]` |
| Authoritative WP / AC / Contract / Decision / Gate refs | `[applicable IDs + links/sections; do not copy source text]` |

## 2. Delivery summary

**Expected WP outcome (one or two sentences):**

`[What this WP was authorized to deliver, referenced to the approved WP/AC.]`

**Actual result (facts only):**

`[What was actually implemented, fixed, documented, tested, or handed over. For L0/L1, record auto-repair rounds (0/1/2; use 0 when none) and any remaining required failures.]`

**Delivery conclusion:**

`[What is ready for review / what was accepted within this WP / what remains blocked. If execution stopped, include permissions not granted and the exact STOP point. Do not use a generic PASS or DONE to represent several independent states.]`

## 3. Independent status snapshot — do not collapse statuses

Include the WP Delivery State. Add only other status dimensions applicable to this WP/handoff; omit inapplicable rows.

| Status dimension | Exact current value | Authoritative source / evidence |
|---|---|---|
| `WP Delivery State` | `[PROPOSED_NOT_GRANTED / READY / IN_PROGRESS / BLOCKED / IN_REVIEW / CLOSED]` | `[WP / Version Delivery Plan row]` |
| Implementation evidence state (if tracked) | `[exact source value, e.g. PARTIAL_IMPLEMENTATION / IMPLEMENTED_NOT_E2E_VERIFIED / DESIGN_ONLY / NOT_VERIFIED; include only if tracked]` | `[authoritative engineering inventory / plan]` |
| Requirement / AC / AS evidence state | `[exact original status from Acceptance Matrix / evidence record; include only when applicable; do not invent a substitute]` | `[AC/AS ID + evidence ref]` |
| Architecture / Security / Release Gate | `[Gate ID + exact current state; one row per applicable Gate]` | `[authoritative Gate contract / evidence]` |
| Operations Readiness | `[OPS_NOT_VERIFIED / OPS_BLOCKED / OPS_PARTIAL / OPS_AVAILABLE / exact source value]` | `[real operational evidence + Owner/operator acceptance; include only when applicable]` |
| DU / Track / Version roll-up | `[link to authoritative Version Delivery Plan; include when required for this handoff; do not independently infer or overwrite]` | `[exact plan version / row]` |

**Status separation rules**

- `WP Delivery State = CLOSED` means only that the defined WP scope was accepted by the designated Reviewer against evidence. It does not mean the DU is complete, AC/AS passed, a Gate passed, or `OPS_AVAILABLE`.
- AC/AS, Gate, Operations Readiness, and DU/Track/Version summaries retain their own authoritative source and exact state. Never derive one from another.
- A code change, local test PASS, Push, Draft PR, Merge, Post-Merge Smoke, Build, Installer, and Operations acceptance are separate events.
- An Engineering Enabler DU may be accepted as an engineering result but must not be described as an Operator-facing feature or `OPS_AVAILABLE` unless its real operational conditions are met.

## 4. Scope reconciliation

Use only the rows needed to reconcile material scope items, deviations, or deferrals. Omit this section when the approved scope and actual result are already clear in Section 2 and no material deviation/deferral needs recording.

| Scope item | Approved WP reference | Actual result | Evidence / deviation / Owner decision |
|---|---|---|---|
| In-scope item 1 | `[WP / AC / requirement ref]` | `[what actually happened]` | `[evidence link]` |
| In-scope item 2 | `[ref]` | `[actual result]` | `[evidence link]` |
| Out-of-scope / not attempted | `[specific approved WP boundary; include only when relevant]` | `[not done / deferred]` | `[reason, evidence, or Owner decision; do not imply completion]` |

- Scope changed during execution: `[No / Yes — exact change and Owner Decision Ref]`
- Work performed outside approved scope: `[No / Yes — if Yes, STOP and explain; do not normalize unauthorized work]`
- Deferred items / technical debt: `[item, reason, risk, owner, follow-up WP/Issue; include only when present]`

## 5. Changed files and produced artifacts

Include only rows for files/artifacts actually changed or created. Omit unused rows. For an implementation WP where changes were expected but none occurred, state `NO FILE CHANGES` and explain. For read-only work where no change was expected, omit this section.

| Type | Exact path / artifact ID | Change or purpose | Commit / Target SHA | Evidence / identity |
|---|---|---|---|---|
| Source | `[exact path]` | `[summary]` | `[full SHA]` | `[Diff / link]` |
| Test | `[exact path]` | `[summary]` | `[full SHA]` | `[test report]` |
| Config / Schema / Docs | `[exact path]` | `[summary]` | `[full SHA]` | `[Diff / artifact]` |
| Build / Installer / Other Artifact | `[exact artifact ID]` | `[summary]` | `[build/merge SHA]` | `[SHA256 / signature / provenance if applicable]` |


## 6. Acceptance and verification evidence

### 6.1 Requirement / AC / AS mapping

Include one row per applicable AC/requirement and record its actual result. Omit inapplicable requirements and this subsection when no formal requirement mapping is needed for the handoff.

| Requirement / AC / AS ID | Expected result source | Actual observed result | Exact authoritative status | Evidence ref |
|---|---|---|---|---|
| `[ID]` | `[WP / AC / AS / contract]` | `[observed fact + per-AC outcome: PASS / FAIL / BLOCKED / NOT_RUN]` | `[exact authoritative source status]` | `[log / report / screenshot / link]` |

Do not mark a complete DU or end-to-end AC as passed based only on a local WP-level check. If an AC is only partially covered by this WP, state the boundary explicitly.

### 6.2 Tests and checks actually run

Include checks actually run and required checks that remain `NOT_RUN` or `BLOCKED`. Omit inapplicable check types and unused rows. Do not use `N/A` in place of a command or test result; omit a check that is not applicable. If no verification was required or performed, omit this subsection.

| Test / check type | Exact command or manual procedure | Environment / test data | Tested Commit / Target SHA | Actual result | Evidence |
|---|---|---|---|---|---|
| Unit / focused | `[exact command or manual procedure]` | `[environment]` | `[full SHA]` | `[exit code + PASS / FAIL / BLOCKED / NOT_RUN; for manual checks, record the observed result]` | `[link]` |
| Integration / E2E | `[exact command or manual procedure]` | `[environment]` | `[full SHA]` | `[exit code + PASS / FAIL / BLOCKED / NOT_RUN; for manual checks, record the observed result]` | `[link]` |
| Manual / operator flow | `[exact manual procedure]` | `[environment / operator]` | `[full SHA / build identity]` | `[exit code + PASS / FAIL / BLOCKED / NOT_RUN; for manual checks, record the observed result]` | `[screenshots / recording / notes]` |
| Static / security / other | `[exact command or manual procedure]` | `[tool/version]` | `[full SHA]` | `[exit code + PASS / FAIL / BLOCKED / NOT_RUN; for manual checks, record the observed result]` | `[report]` |

**Test integrity:** `NOT_RUN` is not PASS. Environment failure is BLOCKED, not a code PASS or FAIL. A mock/fixture does not replace a required real integration, E2E, fault, recovery, or operational test.

## 7. Review and independent assurance

For L0/L1 implementation WPs, include Developer Self Review findings and disposition. Include the L0/L1 task-specific Review/retest row only when required by the approved WP rule or actually performed; do not create a universal second-person Review/retest. Include only other assurance activities required or actually performed. The L2 rows below apply only to L2 WPs; omit unused rows.

| Review / assurance item | Applicability | Exact result | Reviewer / executor | Evidence ref |
|---|---|---|---|---|
| Developer Self Review | `[required for L0/L1 implementation WP]` | `[findings and disposition; state that no findings were found only if actually checked]` | `[author]` | `[Diff / checklist]` |
| L0/L1 task-specific Review / functional retest | `[task-specific; include only if required or performed; no universal C2-L1 second-person rule]` | `[actual result / NOT_RUN / BLOCKED; include only if required or performed]` | `[person]` | `[AC-based test evidence]` |
| L2 Independent Technical Review | `[required for L2; include only for an L2 WP]` | `[APPROVE / APPROVE_WITH_ACTIONS / BLOCKED / REJECT]` | `[qualified independent Reviewer]` | `[L2 Independent Review Record path]` |
| L2 Independent Verification (R3) | `[required for L2; include only for an L2 WP]` | `[PASS / FAIL / BLOCKED / NOT_RUN]` | `[independent executor]` | `[same L2 record / test evidence]` |
| Owner residual-risk decision | `[if applicable]` | `[ACCEPT / REJECT / DEFER; include only when an Owner risk decision is applicable]` | `[Owner]` | `[decision ref]` |

For L2, link the completed `L2_Independent_Review_Record`; do not copy its AI review, findings, scenario matrix, or detailed test results into this report. Technical Review, Independent Verification, Owner risk acceptance, and Gate status remain separate.

## 8. Git, PR, Merge, and Post-Merge Smoke

Include this section for L0/L1 code WPs to record repository identity, including Starting and Final HEAD. For other WPs, include it only when repository/Git/PR/Merge/Smoke activity occurred or is required/blocked. Include only relevant event rows; omit unrelated stages. Record only verified actions. Authorization is granted in the WP, not by this report.

| Event | Actual result / identifier | Evidence |
|---|---|---|
| Repository / Worktree / Branch | `[exact repository path, worktree, branch; Starting HEAD SHA; Final HEAD SHA]` | `[read-only identity evidence]` |
| Base ref / Base SHA | `[exact ref + full SHA]` | `[source]` |
| Commit(s) | `[full SHA(s) + WP commit message(s); or NOT_PERFORMED]` | `[local log / PR]` |
| Push | `[remote + branch + verified remote SHA; or NOT_PERFORMED / NOT_AUTHORIZED]` | `[push result + remote ref verification]` |
| PR | `[PR number/link + Draft/Ready/Closed state; or NOT_CREATED / NOT_AUTHORIZED]` | `[PR link]` |
| Ready for Review confirmation | `[WP Owner + date; or NOT_CONFIRMED when relevant]` | `[approval evidence]` |
| Merge | `[human Integrator + strategy + Merge SHA; or NOT_MERGED]` | `[GitHub merge record]` |
| Post-Merge Smoke | `[PASS / FAIL / BLOCKED / NOT_RUN / NOT_APPLICABLE + reason]` | `[Merge SHA + environment + test evidence]` |

Rules:
- `Git Local Write`, `Push Feature Branch`, `WIP Push`, and `Create/Update PR` are separate WP permissions; missing permission means `NO`.
- One code WP normally maps to one PR. PR Review is bound to the exact Head SHA; a changed Head SHA requires review of the new Diff/affected evidence.
- Only the WP Owner may confirm Draft/WIP → Ready for Review.
- `Codex Merge: NO`. The designated human Integrator performs an authorized Merge after the approved Pre-Merge Gate. Squash Merge is the team default; verify actual repository settings before merging.
- Merge and Post-Merge Smoke are separate. For a pure documentation WP with no runtime behavior change, Smoke may be `NOT_APPLICABLE` only with the reason and Integrator confirmation required by the approved C3-05 rule.
- A report never grants permission to Push, create a PR, mark Ready, Merge, Revert, or change repository settings.

## 9. Build, Installer, Release, and Operations Handoff (conditional)

Include this section only when Build/Installer/Release/Operations work is in the approved WP scope, an actual action occurred, or a required action is blocked. If an in-scope action lacks separate permission, record `NOT_AUTHORIZED`. Otherwise omit the entire section; do not fill it with N/A.

| Item | Exact state / identity | Evidence / authority |
|---|---|---|
| Build / package | `[actual state / NOT_AUTHORIZED when applicable]` | `[E authorization + build log]` |
| Installer / artifact identity | `[filename, version, SHA256, signature/provenance if applicable]` | `[artifact evidence]` |
| Release Gate | `[Gate ID + exact state]` | `[authoritative Gate source]` |
| Target environment | `[environment / machine / version]` | `[environment evidence]` |
| Operator / installer | `[authorized person / role]` | `[operator evidence]` |
| Installation / upgrade / recovery check | `[PASS / FAIL / BLOCKED / NOT_RUN + reason when needed]` | `[test evidence]` |
| Operations acceptance | `[exact outcome and acceptance authority]` | `[real operator/customer evidence]` |
| Operations Readiness | `[exact source state; OPS_AVAILABLE only with real path, applicable Gate, and Owner/operator acceptance]` | `[authoritative operations record]` |

A code WP or Merge does not imply Build/Installer/Release completion. Formal Build, Installer, production deployment, and Release remain under E and require separate authorization.

## 10. Dependencies, blockers, and residual risks

Include this section only when an actual dependency, blocker, or residual risk needs to be recorded for the WP/handoff. Keep dependency types separate, consistent with the Version Delivery Plan; include only applicable categories and actual findings. Omit empty rows and this section when none apply.

| Category | Dependency / blocker ID | Current exact state | Impact on this WP / DU | Owner | Release trigger / next action | Evidence |
|---|---|---|---|---|---|---|
| Development Dependency | `[WP / contract / Gate / authorization]` | `[exact state]` | `[blocks start/continuation?]` | `[owner]` | `[trigger]` | `[ref]` |
| Integration / Acceptance Dependency | `[WP / DU / AC / environment]` | `[exact state]` | `[blocks integration/acceptance only?]` | `[owner]` | `[trigger]` | `[ref]` |
| Release / Operations Dependency | `[artifact / RE Gate / operator / customer window]` | `[exact state]` | `[blocks release/operations conclusion?]` | `[owner]` | `[trigger]` | `[ref]` |

| Finding / residual risk | Severity | Impact / boundary | Blocking? | Disposition / follow-up WP or Issue | Owner / trigger |
|---|---|---|---|---|---|
| `[finding ID]` | `[Critical / High / Medium / Low]` | `[fact]` | `[Yes / No]` | `[action / accepted risk ref]` | `[owner / due condition]` |

**Delivery Track non-blocking rule:** A Track is an organizing/roll-up dimension, not an indivisible delivery batch. Do not block a DU merely because its Track remains `IN_PROGRESS`. Apply only explicit DU-to-DU dependencies and the Release Gate to the exact DU/version/environment/action within its scope. Track Integration is recorded separately and does not become a universal prerequisite for every DU.

## 11. Actual effort and delivery timing (H measurement trial only)

Include this section only when this WP participates in the H measurement trial. Otherwise omit the entire section; do not write N/A. Update the authoritative WP row in the single Version Delivery Plan and link it here. Do not create a second time ledger or let this report become the source of truth.

- Version Delivery Plan path/version/WP row: `[link]`
- Actual active effort / elapsed lead time / waiting / rework record: `[exact row or evidence reference]`
- Any material variance from baseline estimate or forecast: `[brief reason + Owner decision / updated forecast ref]`

Do not invent effort figures or reconstruct time from Codex token/code duration.

## 12. Next action and handoff

Include this section when a next action, recipient, or handoff exists. If the WP is closed with no follow-up/handoff, omit the section.

| Next action | Action Owner | Trigger / due condition | Blocks what? | Evidence / destination |
|---|---|---|---|---|
| `[specific action]` | `[D1 / D2 / Owner / Integrator / Operator / other]` | `[event/date/condition]` | `[WP / DU / integration / release / operations / none]` | `[WP / PR / plan / artifact link]` |

- Handoff recipient: `[person / team / operations]`
- Handoff purpose: `[review / integration / operator acceptance / release / follow-up]`
- Known limitations communicated: `[Yes / No; link]`
- Version Delivery Plan updated at required event: `[Yes / No + exact path/version/WP row, when update is required]`
- Evidence location: `[WP / PR / Assurance Pack path]`

## 13. Final evidence and consistency checklist

Use this checklist at the handoff. Keep only checks applicable to this WP/report; remove inapplicable checklist lines rather than leaving them blank or marking them N/A.

- [ ] Report identifies exactly one WP and links to its authoritative source.
- [ ] Actual scope is compared with approved scope; unauthorized scope changes are disclosed.
- [ ] Changed files and artifacts are listed with exact identity and relevant SHA.
- [ ] Every reported test has an actual command/procedure, environment, tested SHA, result, and evidence; unrun checks are not marked PASS.
- [ ] AC/AS, Gate, Operations Readiness, WP Delivery State, and DU/Track/Version roll-up remain separate.
- [ ] L2 uses the existing L2 Independent Review Record; this report does not duplicate it.
- [ ] Git/PR/Merge/Smoke/Build/Release entries describe only actions that actually occurred and were authorized.
- [ ] Dependencies are classified as Development, Integration/Acceptance, or Release/Operations; no implicit Track-wide blocker is invented.
- [ ] H effort data, if applicable, is updated in the single Version Delivery Plan and linked here.
- [ ] Next action has a named owner and an observable trigger/due condition.
- [ ] Version Delivery Plan / WP row is updated when required; Rolling MD is not used as a duplicate WP ledger.

**Report prepared by:** `[name / role]`  
**WP Owner review / acknowledgement:** `[name / date / exact decision or PENDING]`  
**Designated Reviewer / Integrator / Operator (if applicable):** `[name / date / evidence]`

---

**Important:** This report is a factual delivery summary and evidence index. It does not itself close a WP, complete a DU, pass an AC/AS or Gate, mark `OPS_AVAILABLE`, authorize Merge, or authorize Build/Release. Those outcomes require their own named authority and source evidence.
