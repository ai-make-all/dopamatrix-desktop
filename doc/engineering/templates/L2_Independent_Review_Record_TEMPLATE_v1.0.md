# L2 Independent Review Record — TEMPLATE v1.0

> DopaMatrix standard reusable template  
> One record per L2 Work Package. Store it with the existing WP / PR / Assurance Pack.  
> Do not create a separate global review ledger. This template does not itself grant implementation, merge, release, or Gate approval.

## 0. Review Identity

| Field | Value |
|---|---|
| Version / Delivery Track | `[version / track]` |
| Delivery Unit (DU) | `[DU ID and name]` |
| Work Package (WP) | `[WP ID and name]` |
| L2 trigger / reason | `[why this task is L2: impact, irreversibility, security, data, concurrency, recovery, etc.]` |
| Primary Author / Writer | `[name / role]` |
| Independent Technical Reviewer | `[name / role]` |
| Reviewer competence scope | `[relevant technical domain and basis for competence]` |
| Owner | `[name / role]` |
| Review date | `[YYYY-MM-DD]` |
| Base SHA | `[full commit SHA]` |
| Reviewed Target SHA | `[full commit SHA]` |
| Review Pack ready at | `[time + timezone]` |
| Active Review start / end | `[time + timezone]` |
| Active Review duration | `[minutes; target ≤30]` |
| Applicable WP / Design / Contract / Decision | `[IDs, versions, links]` |

**Independence check**

- [ ] Reviewer is not the primary author/writer of this WP.
- [ ] Reviewer has the competence required for the risk domain.
- [ ] AI outputs are treated as analysis evidence, not as an independent human approval.
- [ ] The exact Target SHA reviewed here is fixed and identifiable.

If any required independence/competence condition is unmet, record `BLOCKED` and arrange a qualified reviewer, reduce scope, or defer the work.

## 1. Risk Basis and Critical Invariants

### 1.1 Critical invariants that must remain true

| ID | Invariant / required property | Why it matters | Source (requirement / design / contract) |
|---|---|---|---|
| INV-01 | `[e.g. tenant data must never cross tenant boundary]` | `[impact]` | `[source ID / link]` |
| INV-02 | `[invariant]` | `[impact]` | `[source ID / link]` |

### 1.2 Failure, abuse, and recovery scenarios

| Scenario | Expected safe behavior | Included in this review? | Evidence / reason if N/A |
|---|---|---|---|
| Normal | `[expected behavior]` | `[Yes/No]` | `[evidence or reason]` |
| Abnormal input / permission | `[expected rejection or safe handling]` | `[Yes/No]` | `[evidence or reason]` |
| Boundary / duplicate / capacity | `[expected behavior]` | `[Yes/No]` | `[evidence or reason]` |
| Fault / interruption | `[expected state after failure]` | `[Yes/No]` | `[evidence or reason]` |
| Recovery / restart | `[integrity and service usability after recovery]` | `[Yes/No]` | `[evidence or reason]` |
| Security / isolation | `[expected access and isolation behavior]` | `[Yes/No]` | `[evidence or reason]` |

### 1.3 Explicitly excluded from this WP

- `[out-of-scope item]`
- `[out-of-scope item]`

## 2. Review Pack and Verification Evidence

| Evidence | Reference / location | Result | Notes |
|---|---|---|---|
| Approved WP and scope | `[ID / link]` | `[READY / MISSING]` | |
| Design / decision / contract | `[ID / link]` | `[READY / MISSING / N/A]` | |
| Base-to-target Diff | `[PR / compare link / artifact]` | `[READY / MISSING]` | |
| Changed-file list | `[link / artifact]` | `[READY / MISSING]` | |
| Developer self-test | `[commands and result]` | `[PASS / FAIL / BLOCKED / NOT_RUN]` | |
| Automated tests | `[commands, environment, result]` | `[PASS / FAIL / BLOCKED / NOT_RUN]` | |
| Static / dependency / security checks | `[tool output / result]` | `[PASS / FAIL / BLOCKED / NOT_RUN / N/A]` | |
| Independent verification (R3) | `[test report / evidence]` | `[PASS / FAIL / BLOCKED / NOT_RUN]` | |
| Long-running / specialist verification | `[CI / stress / fault / recovery report]` | `[PASS / FAIL / BLOCKED / NOT_RUN / N/A]` | |

**Review admission rule:** If the WP/Design, Base SHA, Target SHA, key Diff, required test evidence, or qualified independent Reviewer is missing, do not start the timed review. Mark `BLOCKED / REVIEW_PACK_INCOMPLETE`.

## 3. AI Review Record

### 3.1 Codex initial review (read-only)

- Review session / model:
- Exact Target SHA examined:
- Files / symbols / Diff ranges examined:
- Findings (include file, symbol/line, reasoning, and evidence):
- Initial conclusion:

### 3.2 ChatGPT cross-review

- Exact source material provided:
- Independent questions / counterexamples raised:
- Potential omissions or incorrect assumptions:
- Findings added or challenged:
- Cross-review conclusion:

### 3.3 Codex focused evidence response

| Finding / question ID | Codex response | Source / test evidence | Resolved? |
|---|---|---|---|
| `[F-01]` | `[evidence-based response; do not use unsupported assurance]` | `[file / line / test output]` | `[Yes / No]` |

- Number of focused clarification round trips: `[0 / 1 / >1; if >1 explain why the standard timebox was exceeded]`
- AI disagreement and resolution:
- Unresolved AI findings:

**Rule:** Standard path allows at most one focused clarification round trip. If code changes, scope expands, or long-running verification must be added, stop this review as `BLOCKED`; fix/verify separately and review the new Target SHA.

## 4. Independent Verification (R3)

Map each material risk/invariant to an expected result, a verification method, and evidence derived from requirements/design—not only from the implementation.

| Risk / invariant ID | Expected result | Independent test method | Actual result | Evidence | Status |
|---|---|---|---|---|---|
| `[INV-01]` | `[expected]` | `[test / command / procedure]` | `[actual]` | `[log / report / artifact]` | `[PASS / FAIL / BLOCKED / NOT_RUN]` |

### 4.1 Verification scenario coverage

- [ ] Normal behavior
- [ ] Abnormal input / permission failure
- [ ] Boundary / duplicate / capacity
- [ ] Fault / interruption
- [ ] Recovery / restart, including post-recovery data integrity and business usability
- [ ] Security / isolation / unauthorized access

For each unchecked item, explain why it is not applicable or why it remains a blocker.

## 5. Targeted Manual Verification (if needed)

- Manual test required: `[Yes / No]`
- Reason:
- Tester:
- Exact version / Target SHA:
- Preconditions / test data:
- Steps:
  1. `[step]`
  2. `[step]`
- Expected result:
- Actual result:
- Evidence:
- Outcome: `[PASS / FAIL / BLOCKED / N/A]`

Manual verification is targeted; it does not replace required long-running fault, recovery, load, or specialist tests.

## 6. Findings and Disposition

| Finding ID | Severity | Location / evidence | Risk / impact | Required action | Owner | Blocks approval? | Status |
|---|---|---|---|---|---|---|---|
| F-01 | `[Critical / High / Medium / Low]` | `[path:symbol/line or artifact]` | `[impact]` | `[action]` | `[owner]` | `[Yes / No]` | `[Open / Fixed / Accepted]` |

Do not downgrade a missing critical test, data/security invariant failure, or unexplained high-risk behavior to a non-blocking action merely to meet the 30-minute target.

## 7. Technical Review Decision

Select exactly one:

- [ ] `APPROVE` — Critical invariants, implementation, and required verification evidence are consistent; no unresolved blocking findings.
- [ ] `APPROVE_WITH_ACTIONS` — Only non-blocking actions remain; each has an owner, due point, and explicit risk treatment.
- [ ] `BLOCKED` — Required evidence is missing, a critical finding remains, or verification has not passed.
- [ ] `REJECT` — The implementation materially violates the approved design/scope or cannot be accepted in its current form.
- [ ] `BLOCKED / NEEDS_DEEPER_REVIEW` — The issue cannot be responsibly resolved within the standard review window or reviewer competence.

Technical Reviewer conclusion:
- Rationale:
- Blocking findings:
- Non-blocking actions:
- Reviewer name / role:
- Reviewer confirmation / date:

## 8. Owner Risk Acceptance and Release Authorization

> This section is separate from the technical Review decision. A technical `APPROVE` does not automatically accept business risk, merge a PR, pass a Gate, or authorize release.

- Residual business risk:
- Owner risk decision: `[ACCEPT / REJECT / DEFER / N/A]`
- Accepted risk and reason:
- Required follow-up / owner / due point:
- Release / Gate authorization reference (if separately granted):
- Authorized decision-maker:
- Date:

## 9. Timebox and Final Record

| Item | Record |
|---|---|
| Review Pack ready | `[timestamp]` |
| Target SHA fixed | `[full SHA]` |
| Active Review start | `[timestamp]` |
| Active Review end | `[timestamp]` |
| Active Review minutes | `[number; target ≤30]` |
| Asynchronous machine/specialist test time (excluded from active Review) | `[duration and evidence]` |
| Timebox exceeded? | `[No / Yes; explain]` |
| Final technical status | `[APPROVE / APPROVE_WITH_ACTIONS / BLOCKED / REJECT]` |
| Owner risk acceptance | `[ACCEPT / REJECT / DEFER / N/A]` |
| Next action | `[merge review / fix / more verification / external review / defer]` |

**Re-review rule:** Any post-review code change that alters the reviewed Target SHA invalidates approval for the changed version. Record the new SHA and repeat the affected Review/verification. Do not reuse a previous SHA's approval for a different commit.

**Storage rule:** Save this completed record with the existing WP / PR / Assurance Pack. Do not create a separate global ledger.
