# TDD Ahead, Audit Behind — TDC 1.0.0 workflow law

## 1. Activation and control-plane ownership

Activate only when the active execution contract contains this exact directive as a real instruction:

```text
WORKFLOW: TDD_AHEAD_AUDIT_BEHIND
```

The parent selects the workflow deliberately. Casual discussion of TDD/testing, quoted policy, examples, or the directive inside non-executing documentation does not activate it.

The receiving senior owns workflow interpretation. The Subordinate handoff is **not** a copy of this workflow or the senior prompt. The senior compiles the workflow into concrete execution facts: exact legitimate RED/start proof, exact implementation instruction, and exact worker-runnable GREEN/regression tests. Do not forward the workflow directive, TDC/versioning governance, review topology, or companion-skill prose to the Subordinate. **TDC compliance must not depend on downstream companion-skill availability.**

TDD Ahead belongs inside the implementation invocation whenever practical. Audit Behind belongs to the existing senior review/adjudication path. Do not add a TDD-specific model round trip.

## Senior reconnaissance precedes TDD execution

The Senior personally establishes the code/behavior seam before delegating the TDD implementation. It chooses the relevant test/reproducer surface and defines what legitimate RED means for the bounded task. Subordinate then executes the specified RED -> GREEN work. Do not use TDD as a vehicle for sending the implementation worker an open-ended debugging/repository-discovery task.

## 2. Non-negotiable RED safety

> **RED MUST NOT BE CREATED BY DEGRADING ACCEPTED IMPLEMENTATION.**

Create RED through a test, reproducer, assertion, fixture, probe, isolated harness, or other bounded evidence surface against the pre-implementation candidate. Never intentionally damage accepted production/source implementation merely to manufacture failure.

A failing test is evidence to validate, not implementation authority. Before coding to RED, establish that the failure represents the task contract rather than a bad fixture, stale assumption, environment failure, flake, or unrelated pre-existing defect.

## 3. TDD Ahead — one implementation invocation

### A. Provenance, environment, and baseline

The senior applies always-on Versioning Awareness before dispatch and preserves pre-existing/unrelated state. Before compiling the Subordinate contract, choose RED/GREEN evidence surfaces mechanically reachable from the worker's authorized environment. Host-only integration/database/frontend/service/live-environment gates remain senior/parent proof after return and normally stay out of the worker prompt. Do not make the worker provision inaccessible infrastructure merely to perform TDD. Baseline failures or capability mismatches are classified, not silently attributed to the task. If the worker-runnable baseline cannot be run, state why; do not fabricate GREEN.

### B. Establish legitimate RED or characterization

- **Bug repair:** reproduce the defect against pre-implementation state.
- **New behavior:** add a test/probe for the requested behavior that fails because the behavior is absent.
- **Behavior-preserving refactor:** do not manufacture RED. Establish/strengthen characterization and use `GREEN -> REFACTOR -> GREEN`.
- **No meaningful executable behavior:** return `TDD_NOT_APPLICABLE` for this phase and use task-appropriate proof.

### C. Validate RED

Confirm the failure maps to the actual requirement, fixture/environment are valid, evidence is not tautologically coupled to the worker's intended implementation shape, and the failure is not unrelated baseline damage. Repair bad evidence rather than distorting implementation to satisfy it.

### D. Implement to GREEN

After legitimate RED/characterization, make the bounded implementation change. TDD does not widen authority, scope, routing, senior-owned Versioning action, or the senior 50-LOC micro-repair allowance. Substantive implementation ownership remains unchanged.

### E. Regression

Prove focused RED is now GREEN, relevant pre-existing regression remains green except classified baseline failures, and protected invariants remain intact.

### F. Optional refactor while GREEN

Refactor only when useful to the authorized task and preserve GREEN. If the refactor breaks proof, repair or revert it before return.

### G. Cleanup and evidence receipt

Use normal provenance-aware cleanup. Return a compact receipt:

```text
TDD WORKFLOW: TDD_AHEAD_AUDIT_BEHIND
BASELINE: <green | classified pre-existing failures | unavailable + reason>
RED: <evidence + observed failure | TDD_NOT_APPLICABLE | characterization-only>
RED VALIDATION: <why it maps to contract>
GREEN: <focused proof>
REGRESSION: <relevant broader proof>
REFACTOR: <none | bounded change while green>
MUTATION/PROVENANCE: <task delta + preserved unrelated state>
CLEANUP: <transients removed / evidence retained>
UNRESOLVED: <none or exact concerns>
```

## 4. Audit Behind

The senior performs one independent audit through the **normal TDC topology**. For load-bearing Subordinate work this remains Senior review -> fresh independent Sonnet adjudication (verified native static review, or separately qualified isolated execution when required). Do not add another TDD reviewer.

Audit actual changed bytes and the real contract, not just the worker narrative. Validate baseline provenance, RED legitimacy, GREEN/regression quality, cleanup, Versioning action, and protected state.

Worker-authored implementation + worker-authored tests are one correlated evidence stream. Green tests do not close the contract by themselves. Where load-bearing risk warrants it, independently exercise a meaningful negative/adversarial/property/boundary/integration condition chosen from the real contract. Do not create redundant ceremony for trivial work.

## 5. Repair-loop control

Normal path is:

```text
one implementation invocation
-> normal senior audit/adjudication topology
-> acceptance
```

A concrete audit defect may receive one bounded repair contract and the affected proof/review needed for closure. Do not create an automatic endless RED/GREEN/review loop. Repeated inability to establish valid evidence requires replanning, decomposition, route/task-shape change when authorized, or checkpoint.

A senior may use the ordinary <=50-LOC micro-repair allowance when that is genuinely the right bounded fix; the workflow does not expand the cap. If such a senior patch changes load-bearing semantics after adjudication, re-audit the final changed bytes.

## 6. Authority boundaries

TDD Ahead is an implementation method, not acceptance authority. Audit Behind is an independent verification duty, not permission to absorb substantive implementation. All Versioning Awareness, execution-state reconciliation, cleanup, publication, and owner-authority laws remain active.
