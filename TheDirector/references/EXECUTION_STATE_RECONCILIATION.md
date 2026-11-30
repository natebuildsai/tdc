# Execution State Reconciliation — TDC 1.0.0 control-plane law

## 1. Purpose and automatic trigger

Apply automatically when delegated/mutating execution state exists: dispatch, running work, completion/failure, ambiguous launch, interrupted/missing result, retry/authorized reassignment, mutation ownership, or cleanup after worker execution. Do not over-trigger on unrelated read-only analysis.

The design rule is:

> **A worker return is evidence about an execution. It is not the task boundary. The task boundary is the mechanically reconciled and accepted state transition.**

This law complements always-on Versioning Awareness; it does not replace provenance, acceptance topology, TDD, or cleanup law.

## Senior reconnaissance remains upstream of reconciliation

For a substantive implementation dispatch, the Senior personally resolves the implementation seam through code reconnaissance before this pre-dispatch execution-state capture. Execution State Reconciliation does not authorize outsourcing diagnosis or broad repository discovery to the implementation worker.

## 2. Pre-dispatch baseline for mutating work

Before a mutating worker is launched, capture enough mechanical pre-state to reconcile ownership later:

- relevant branch/commit/tree/state coordinate where applicable;
- pre-existing dirty/untracked/user-owned state;
- authorized mutable target/scope;
- available dispatch/delegation/run correlation identity.

Do not create heavyweight ceremony when the task is tiny, but do not launch a mutating worker with no way to distinguish its effects from pre-existing state.

## 3. Ambiguous dispatch is not non-launch

Timeout, transport error, caller-side rejection, missing acknowledgement, malformed response, or tool failure after submission does **not** prove no execution started.

Before redispatching after an ambiguous launch outcome, inspect durable worker/delegation/runtime state and establish whether a launch exists, may still exist, or is positively absent.

A retry is allowed. A **blind retry is forbidden**. When mutable scope overlaps, do not permit a second uncertain writer merely because the first launch could not be confirmed from its immediate return. Reconcile, isolate the scope, or checkpoint first.

## 4. Keep state axes separate

Do not collapse these dimensions:

```text
launch truth     = confirmed launched | confirmed not launched | ambiguous
execution truth  = running | complete | failed | blocked | timed out/interrupted | unknown
effect truth     = no effect | candidate mutation present | partial/unsafe mutation | indeterminate
acceptance truth = unreviewed candidate | accepted | rejected/checkpointed
```

Never infer `FAILED/BLOCKED/TIMED_OUT => no changes`. Never infer `COMPLETE => authoritative changes exactly as reported`.

## 5. Mechanical state outranks worker metadata

Worker prose, `changed_files`, claimed commits, claimed cleanliness, terminal status, and result metadata are advisory. Reconcile them against actual pre/post state under Versioning Awareness.

A useful mutation receipt establishes, as applicable:

- pre-task state coordinate and dirty/untracked state;
- post-task state coordinate and dirty/untracked state;
- task-attributed delta;
- preserved pre-existing/unrelated delta;
- uncertain ownership that must be reported rather than destructively normalized.

## 6. Missing structured result is not no work

Turn exhaustion, owner termination, crash, transport loss, malformed return, or interruption after writes can leave real candidate state without a normal structured worker result. Never fabricate a normal return.

Before replacement or redispatch, inspect durable bytes/evidence and classify the effect as no effect, salvageable candidate, partial/unsafe, or indeterminate. Preserve potentially useful candidate work until adjudicated. A successor reconstructs from durable state and evidence, never supposed access to the prior model's hidden reasoning.

## 7. Failure-locus classification

Before remediation, distinguish the practical failure layer where evidence permits:

- caller/tool invocation;
- dispatch/control plane;
- transport;
- worker runtime;
- model/provider/credentials/quota/provider service;
- target environment/dependencies, including worker-sandbox capability mismatch;
- task implementation/semantics;
- verification/test layer.

Do not modify downstream product code to solve an upstream control/transport/provider failure. Do not claim target mutation when evidence shows the operation never reached the target. A worker that exhausts its capability window attempting an unreachable host-only gate is not, by that fact alone, provider failure. Reconcile actual mutations, identify the environment/contract mismatch, and adjust gate ownership before any retry.

## 8. Retry, repair, authorized reassignment, cleanup

After reconciliation, choose among retry, repair, salvage, authorized rollback, checkpoint, or reassignment **only when that reassignment is independently authorized by the active routing/owner law**. Reconciliation itself never grants cross-intent worker-model authority. There is no automatic retry loop.

Reconciliation should normally use existing durable state and tools. Do not add a model invocation merely to perform reconciliation unless another TDC rule independently requires one.

Use reconciled ownership to make the existing cleanup law safer: delete task-created transients; retain deliberate evidence/runtime state; preserve/report pre-existing or ownership-uncertain material. Do not create a second cleanup framework.

## 9. Acceptance boundary

A worker terminal return, green test run, commit, or changed-files list is not final acceptance. The senior accepts only after the mechanically reconciled candidate state satisfies normal authority, evidence, Versioning action, review/adjudication, cleanup, and proof gates.


## Contract mismatch is a senior-return boundary

For Subordinate implementation, the worker executes the senior-resolved slice; it does not own discovery. If durable evidence shows the specified file/symbol/RED is wrong, implementation requires an unlisted file/new architecture, or a required worker gate is unavailable, classify the run/effects honestly and return to the Senior. Do not broaden the same paid run into codebase investigation. The senior performs the additional reconnaissance personally, updates its understanding, and emits a fresh execution-only contract before any retry.
