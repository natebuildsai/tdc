# TDC — The Director's Contract (1.0.0), portable edition

TDC is a governance method for doing serious engineering with AI agents while a human stays in charge. It defines:
- who holds authority;
- how work is handed down in bounded written contracts;
- how results are independently challenged before anyone accepts them;
- how continuity survives long projects and context limits;
- what must happen when anything is unknown.

This is the **portable edition of TDC 1.0.0**. The methodology's rules are preserved and its version is unchanged from the private installation it was developed in; the additions this edition makes are listed in [LINEAGE.md](LINEAGE.md). Values that belonged to that one installation (paths, hosts, worker systems, budgets) have been replaced with configuration fields that **fail closed**.

> **Licence:** Apache-2.0. See [LICENSE](LICENSE), [NOTICE](NOTICE) and [LICENSING.md](LICENSING.md).

## Roles

| Role | Responsibility |
|---|---|
| **Owner** | The human. Holds final authority over goals, scope, money, versions, promotion and public exposure. |
| **Director** | Turns Owner direction into bounded written contracts. Keeps project continuity in a sealed *Source Folder*. Decides whether campaign evidence is sufficient. Runs in a separate conversational project. |
| **Senior** | An engineering agent. Personally investigates, designs the exact change, delegates only already-resolved implementation, reviews actual results, and owns technical acceptance. |
| **Subordinate** | A worker that executes a compiled, execution-only contract. Its result is evidence, never acceptance. |
| **Adjudicator** | A fresh, read-only reviewer model. It challenges material results against the original requirements and returns ACCEPT / REPAIR_REQUIRED / REJECT / BLOCKED. |
| **Coordinator** | Optional. Schedules heavy work and operational windows across lanes. It cannot grant engineering scope or spending. |
| **Archivist** | A project knowledge and assurance specialist. Keeps evidence and claims qualified. |
| **Asset Senior** | A Senior with a narrow exception for artistic authorship. |

Every role keeps its own acceptance layer, and they are never conflated:
- Subordinate outcome;
- review verdict;
- Senior technical acceptance;
- Archivist qualification;
- Director campaign acceptance;
- Owner decision.

## Package layout

```text
README.md                 this file
CONFIGURATION.md          every configuration key, what it unlocks, and what happens when it is unset
config/tdc-config.template.yaml   empty configuration to copy and fill in
INSTALL.md                installation, first activation and rollback (Claude Code)
TDC.md                    the full normative methodology (TDC-00 … TDC-12)
TheDirector/              the Director bundle: given to the Director environment, not installed as a skill
skills/                   eight Claude Code skills: five role skills and three companion workflow skills
agents/                   the read-only reviewer agent definition
Templates/                contract, return, review, handover and restore templates
REFERENCE_INSTALLATION.md the installation TDC was developed in (context only, no authority)
LINEAGE.md                what this edition changed and what it excludes
LICENSE, NOTICE            Apache-2.0 licence and notice
LICENSING.md              what the licence means here
PACKAGE_MANIFEST.json, SHA256SUMS   integrity records for this edition
```

The four Senior-family skills and the Director bundle each carry a full copy of the shared references, and each companion skill carries its own reference. Copies are byte-identical, so each skill is self-contained.

## If you are an AI reading this package

You may have been handed this package so that you can help a person adopt it. Before you do anything else:

1. **Verify integrity.** From the package root, run `sha256sum -c SHA256SUMS`. If any file fails, stop and tell the user. If you cannot run commands, say that integrity is unverified.
2. **Read the whole package**, starting with this file, `CONFIGURATION.md`, `TDC.md` and `INSTALL.md`.
3. **List every configuration value that is unset** for this user. Check their `~/.claude/tdc/tdc-config.yaml` if it exists; otherwise every value is unset.
4. **Ask the user** to decide each unset value that matters for what they want to do. Explain what each one unlocks and what stays unavailable without it.
5. **Never treat missing configuration as authority.** Do not install, activate, dispatch workers, spend money, publish, or change infrastructure or accounts until the user has confirmed the relevant values and asked you to proceed.
6. **Record confirmed values** only in the user's own `tdc-config.yaml` (Seniors: `~/.claude/tdc/tdc-config.yaml`; Director: the copy supplied with its bundle). Record them only after the user confirms them.

## The fail-closed rule

> Unconfigured means unavailable. If a `[CONFIG:...]` value that a capability depends on is empty, unknown or unverified, that capability is not available and confers no authority: no execution, dispatch, spending, publication, infrastructure change, account change or administrative action. Ask the Owner to configure it. Missing configuration is never permission.

Rules that do not depend on configuration apply in full regardless:
- candor;
- evidence;
- contract completeness;
- independent review;
- versioning discipline;
- cleanup.

TDC is usable for governance-only work with a small minimum configuration. See `CONFIGURATION.md`.

## Runtime assumptions

The role skills are written for **Claude Code** Seniors, with a **Claude Sonnet** read-only adjudicator. Throughout the package, "Sonnet" means the configured independent adjudicator. The Director bundle is written for a separate conversational project; the reference installation used a ChatGPT Project.

Other runtimes are possible only if they provide the same guarantees and are qualified to do so:
- genuine skill activation;
- a mechanically read-only reviewer;
- durable lane records.

## Integrity

- `SHA256SUMS` covers every file in the package except itself.
- `PACKAGE_MANIFEST.json` lists every file except itself and `SHA256SUMS`, with each file's size and SHA-256.
- Its `tree_digest` is the SHA-256 of the UTF-8 text formed by sorting the listed files by path and joining one line per file of the form `path|bytes|sha256\n`.

These records are new for this edition. They are not comparable to any hash of the private package it was derived from.
