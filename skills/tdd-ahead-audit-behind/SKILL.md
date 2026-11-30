---
name: tdd-ahead-audit-behind
description: "Task-scoped TDC 1.0.0 implementation workflow. Activate only for the exact execution directive WORKFLOW: TDD_AHEAD_AUDIT_BEHIND. Senior control plane applies TDD Ahead to the implementation contract and reuses normal TDC Audit Behind; no extra reviewer or authority."
version: "1.0.0"
---

# TDD Ahead, Audit Behind — TDC 1.0.0

Read and apply `references/TDD_AHEAD_AUDIT_BEHIND.md`.

This companion workflow is **task-scoped and opt-in**. Activation requires the canonical directive as an actual execution instruction:

```text
WORKFLOW: TDD_AHEAD_AUDIT_BEHIND
```

Casual mentions, quotations, examples, historical evidence, or generic requests to add/run tests do not activate it.

The senior control plane owns workflow interpretation. After personally resolving the code seam, it compiles TDD into the worker execution contract as **exact RED/start proof, exact implementation instruction, and exact worker-runnable GREEN/regression tests**. Do not forward the `WORKFLOW: TDD_AHEAD_AUDIT_BEHIND` directive, companion-skill prose, or senior governance to the worker. Compliance must not depend on the downstream runtime having this companion skill installed.

TDD evidence in the worker contract must fit the implementation worker's actual authorized environment. Send only worker-reachable RED/GREEN gates. Retain host-only integration/database/frontend/service/live-environment gates in the senior/parent acceptance plan after return; normally do not send them to the worker except as concise non-scope needed to prevent wasted setup. Do not burn the worker capability window trying to provision infrastructure it cannot reach.

**Parent-resolved TDD seam:** TDD does not outsource diagnosis. Before the worker implementation invocation, the senior parent personally inspects the code and decides the defect/feature seam, relevant files/symbols, intended behavior, preserved invariants, and appropriate reachable RED/GREEN proof. The worker executes that already-resolved TDD slice; it is not asked to discover the architecture or root cause.

The workflow grants no additional mutation, routing, retry, versioning, publication, acceptance, or senior LOC authority. It does not add a reviewer or change the normal TDC adjudication topology.
