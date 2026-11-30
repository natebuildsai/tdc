# Installation (Claude Code)

Installing TDC changes how your agents are governed. It does not install services, change accounts, or qualify any infrastructure. Every capability still has to be configured and verified on its own.

## 0. Verify the package

From the package root:

```sh
sha256sum -c SHA256SUMS
```

Stop if anything fails.

## 1. Back up

1. Close or checkpoint active Claude Code sessions. Never abandon an unresolved running writer or workload.
2. Back up your existing `~/.claude/skills/`, `~/.claude/agents/` and (on re-install) `~/.claude/tdc/` folders to a dated location outside `~/.claude`.
3. If you used an earlier governance framework, move its skill folders into that backup rather than deleting them.

## 2. Install the skills and the reviewer agent

```sh
mkdir -p ~/.claude/skills ~/.claude/agents
cp -r skills/* ~/.claude/skills/
cp agents/tdc-adjudicator-readonly.md ~/.claude/agents/
```

- This installs eight skill folders: `TheSenior`, `TheCoordinator`, `TheArchivist`, `TheAssetSenior`, `TheAdjudicator`, `versioning-awareness`, `execution-state-reconciliation` and `tdd-ahead-audit-behind`.
- Do not copy `TheDirector/` into the skills folder.
- Do not copy package documentation into the skills folder.
- Do not change global settings.

## 3. Install the configuration

```sh
mkdir -p ~/.claude/tdc
cp CONFIGURATION.md ~/.claude/tdc/CONFIGURATION.md
[ -e ~/.claude/tdc/tdc-config.yaml ] || cp config/tdc-config.template.yaml ~/.claude/tdc/tdc-config.yaml   # never overwrite an existing configuration
```

The installed `~/.claude/tdc/tdc-config.yaml` is the single source of `[CONFIG:...]` values for Seniors. Fill in values only as the Owner decides them. Start with the minimum set in `CONFIGURATION.md`. Everything left empty stays unavailable.

**Never put secrets in the configuration file:** no passwords, API keys, tokens, private keys or account numbers. It is shared with the Director environment, and it is itself a protected resource.

## 4. Set up the Director

Give your Director environment:
- the whole `TheDirector/` folder;
- your `CONFIGURATION.md` and filled `tdc-config.yaml`. Its contents (host names, protected paths, Owner identity) leave your machine when you upload them to a hosted Director environment, so include only what the Director needs;
- this package's `TDC.md`.

The Director bundle is instructions for a separate conversational project, not a Claude Code skill.

## 5. Verify the reviewer

Before relying on independent review, run one small synthetic review against throwaway fixture files, never real protected data. Confirm all of the following:
- the reviewer is the configured adjudicator model;
- it received the full `TheAdjudicator` instructions;
- it had only Read, Grep and Glob;
- it returned a verdict;
- it changed nothing.

If any of these cannot be confirmed, required reviews are blocked. TDC itself remains active.

## 6. First activation

First fill in at least the minimum set from `CONFIGURATION.md`: Owner identity, project boundaries, workspace roots and lane homes are needed before a Senior can establish lane records.

Then open a fresh Claude Code session in the lane's home directory and genuinely invoke the role skill, for example `/TheSenior`. Give it a complete first contract. A complete contract:
- states the lane, its home, the authorized workspace and the standing authority;
- states the Versioning action, for example `VERSIONING ACTION: NO VERSION CHANGE`;
- asks the Senior to establish its lane records and report its actual state;
- ends with the line:

```text
TDC_Contract_End
```

A Senior returns its terminal report with `TDC_Contract_Complete` as the last line, once, when the WorkCycle genuinely ends. Pasted slash-command text is not activation.

## Rollback

1. Checkpoint and close TDC sessions. Reconcile any in-flight work first.
2. Back up `~/.claude/tdc/`, which holds your filled configuration, then remove the eight TDC skill folders, the agent definition and `~/.claude/tdc/`.
3. Restore your backups.
4. Start fresh sessions under the restored governance.

Keep lane records created under TDC. Do not roll back product work merely because governance changed.
