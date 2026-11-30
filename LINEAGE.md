# Lineage

This is the **portable edition of TDC 1.0.0**, licensed under Apache-2.0. The methodology version is unchanged: **1.0.0**. No new version number has been assigned.

## What this edition changed

- **Installation values became configuration fields.** Paths, host names, the worker system, the inference gateway, the admission and queue interfaces, and worker model intents were replaced with `[CONFIG:KEY]` fields defined in `CONFIGURATION.md`.
- **Configuration fails closed.** A new section, TDC-00, and a matching rule in the four Senior-family skills and the Director skill state two things: unset configuration means an unavailable capability and no authority; and only the Owner may widen a configured value.
- **The worker interface was generalized.** The installation-specific worker reference became `skills/TheSenior/references/WORKER_INTERFACE.md`. It keeps every rule:
  - reconnaissance first;
  - explicit authorized intent;
  - no model shopping or fallback;
  - the circuit breaker as a hard denial;
  - admission on every dispatch;
  - reconciliation before retry;
  - worker output as evidence only.

  It makes override recognition explicit (`WORKER INTENT OVERRIDE: <intent>`).
- **Operations were generalized** onto a configured host resource authority, heavy-work queue and Coordinator. Missing host protection now explicitly forbids heavy work. For hosts without an admission mechanism, the host resource authority may be an Owner-attested standing admission.
- **Tightened for portability:**
  - explicit dispatch preconditions, including confirmed protected resources;
  - a dispatch whose billing class is unknown counts as paid;
  - with no allowance view configured, substantial native reviews need an Owner attestation of allowance, which may be standing and scoped.
- **Predecessor references were generalized.** In this package, "predecessor" means the governance framework that TDC 1.0.0 superseded in the reference installation. That framework's text is not included.
- **Decision identifiers.** Identifiers such as D-011 or D-030 refer to the reference installation's decision ledger. They are kept for lineage; the ledger itself is not included.
- **New documents** for adopters: README, CONFIGURATION, a configuration template, INSTALL, this lineage note, LICENSE, NOTICE, LICENSING and REFERENCE_INSTALLATION.

## What this edition excludes

- Historical migration material: the predecessor framework's text, migration ledgers and build evidence.
- Internal validation and installation-audit evidence.
- The private installation's activation guide and integration status.
- Project-specific details of the private fleet.

## Integrity

`SHA256SUMS` and `PACKAGE_MANIFEST.json` are new for this edition. They describe these bytes only and do not match the private package's hashes.
