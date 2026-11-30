# Configuration

> Unconfigured means unavailable. If a `[CONFIG:...]` value that a capability depends on is empty, unknown or unverified, that capability is not available and confers no authority: no execution, dispatch, spending, publication, infrastructure change, account change or administrative action. Ask the Owner to configure it. Missing configuration is never permission.

**Examples in this file are illustrations only. They are never configured values.** A value counts as configured only when it appears in the user's own `tdc-config.yaml` and has been confirmed by the Owner.

## Where configuration lives

- **Seniors (Claude Code):** `~/.claude/tdc/tdc-config.yaml`. Key definitions live in `~/.claude/tdc/CONFIGURATION.md`. Both are installed per `INSTALL.md`.
- **Director:** the same two files, supplied to the Director environment together with the `TheDirector/` bundle.
- A contract or lane record may **narrow** a configured value for one assignment, for example a lower budget or a smaller set of hosts. Only the Owner may widen a value: by updating the configuration, or by an explicit, recorded Owner exception.
- **Keep secrets out of the configuration.** Never put passwords, API keys, tokens, private keys or account numbers in `tdc-config.yaml`; refer to where they are kept instead. Treat the configuration file itself as a protected resource that workers must not reach.
- Values are free-form strings or YAML lists. An empty string means unset.
- A missing file, a missing key or an empty value means **unset**.

## Required, optional and minimum sets

**Minimum set for governance-only use** (contracts, Senior investigation, static independent review; no workers, no spending, no heavy host work):

`OWNER_IDENTITY`, `PROJECT_BOUNDARIES`, `DIRECTOR_ENVIRONMENT`, `SENIOR_RUNTIME`, `WORKSPACE_ROOTS`, `LANE_HOMES`, `PROTECTED_RESOURCES`, `ADJUDICATOR`, `ADJUDICATOR_AGENT_DEFINITION`.

With only the minimum set, the following stay unavailable:
- worker dispatch;
- spending;
- heavy host work;
- Coordinator scheduling.

The Senior's personal micro-repair allowance does **not** grow to compensate for a missing worker interface. The explicit task-specific Owner exception for Senior implementation (TDC-04) remains available; it never arises from missing configuration.

**Minimum additional set for worker dispatch:**
- `HOSTS`;
- `HOST_RESOURCE_AUTHORITY`;
- `WORKER_INTERFACE`, `WORKER_DEFAULT_INTENT` and `WORKER_ALLOWED_INTENTS`;
- `PROTECTED_RESOURCES`, confirmed;
- for any dispatch that may incur charges, `FINANCIAL_AUTHORITY`, `BUDGETS` and `WORKER_CIRCUIT_BREAKER`.

A dispatch whose billing class is unknown counts as paid.

**Minimum additional set for heavy host work** (full test suites, substantial builds, benchmarks): `HOSTS` and `HOST_RESOURCE_AUTHORITY`.

| Key | Needed for | Optional? |
|---|---|---|
| OWNER_IDENTITY | all authority | required |
| PROJECT_BOUNDARIES | all project work | required |
| DIRECTOR_ENVIRONMENT | Director role | required |
| SENIOR_RUNTIME | Senior roles | required |
| HOSTS | host-specific work | required for host work |
| WORKSPACE_ROOTS | any file mutation | required |
| LANE_HOMES | lane continuity | required |
| SOURCE_FOLDER_ROOT | Source Folder custody | required for Source Folders |
| SOURCE_FOLDER_DELIVERY_LOCATION | Source Folder import | required for imports |
| HOST_RESOURCE_AUTHORITY | heavy work and admission | required for heavy work |
| HEAVY_WORK_QUEUE | heavy-work scheduling | optional |
| COORDINATOR | the Coordinator role | optional |
| COORDINATION_WORKSPACE | the Coordinator role | optional |
| MESSAGING_INTERFACE | cross-lane messaging | optional |
| WORKER_INTERFACE | Subordinate dispatch | required for dispatch |
| WORKER_DEFAULT_INTENT | Subordinate dispatch | required for dispatch |
| WORKER_ALLOWED_INTENTS | Subordinate dispatch | required for dispatch |
| WORKER_CIRCUIT_BREAKER | paid dispatch | required for paid dispatch |
| INFERENCE_GATEWAY | gateway-specific realization | optional |
| FINANCIAL_AUTHORITY | any spending | required for spending |
| BUDGETS | any spending | required for spending |
| AI_ALLOWANCE_VIEW | allowance checks | optional (Owner attestation substitutes) |
| PROTECTED_RESOURCES | containment | required |
| ADJUDICATOR | independent review | required |
| ADJUDICATOR_AGENT_DEFINITION | independent review | required |
| ISOLATED_REVIEW_VEHICLE | execution-based review | optional |
| VERSIONING_POLICY | project-specific version ladders | optional |

## Keys

Each entry gives the key's meaning, an *illustrative example*, what the key unlocks, and what happens if it is unset.

### OWNER_IDENTITY
- **Meaning:** the human Owner who holds final authority, and how that Owner is recognized in contracts.
- *Illustrative:* `Jane Example (owner of the "acme-tools" workspace)`.
- **Unlocks:** every authority grant, because authority flows only from the Owner.
- **If unset:** no contract can be treated as Owner-authorized; only read-only orientation is possible.

### PROJECT_BOUNDARIES
- **Meaning:** the projects TDC governs and the authorized workspace of each.
- *Illustrative:* `acme-tools: /srv/work/acme-tools`.
- **Unlocks:** project-scoped work.
- **If unset:** no project mutation is authorized.

### DIRECTOR_ENVIRONMENT
- **Meaning:** where the Director runs.
- *Illustrative:* `a dedicated conversational project with file upload`. The reference installation used a ChatGPT Project.
- **Unlocks:** the Director role.
- **If unset:** there is no Director, and contracts must come directly from the Owner in the same complete form.

### SENIOR_RUNTIME
- **Meaning:** the runtime that executes Senior skills.
- *Illustrative:* `Claude Code`.
- **Unlocks:** Senior roles.
- **If unset or unqualified:** no Senior activation.

### HOSTS
- **Meaning:** machines on which Seniors operate, with operating system and resource notes.
- *Illustrative:* `workstation-1 (Linux, 16 GB RAM)`.
- **Unlocks:** host-specific work.
- **If unset:** host-dependent work is unavailable.

### WORKSPACE_ROOTS
- **Meaning:** directories under which project work, worktrees, builds and scratch may be created.
- *Illustrative:* `/srv/work`.
- **Unlocks:** file mutation.
- **If unset:** no mutation outside the Senior's own lane records.

### LANE_HOMES
- **Meaning:** the permanent home directory of each stable Senior lane.
- *Illustrative:* `/srv/lanes/<lane>`.
- **Unlocks:** durable lane continuity.
- **If unset:** a lane cannot claim durable continuity, so work is limited to single-session tasks.

### SOURCE_FOLDER_ROOT
- **Meaning:** the canonical storage root for Director-authored Source Folders.
- *Illustrative:* `/srv/source-folders`.
- **Unlocks:** Source Folder consultation and import.
- **If unset:** Seniors do not assume any Source Folder exists.

### SOURCE_FOLDER_DELIVERY_LOCATION
- **Meaning:** where the Owner delivers new Source Folder generations.
- *Illustrative:* `the Owner's downloads directory`.
- **Unlocks:** commissioned imports.
- **If unset:** no import.

### HOST_RESOURCE_AUTHORITY
- **Meaning:** the independent mechanism that protects each host and admits workloads (capacity, protection, workload accounting).
- **What qualifies:** either an installed admission mechanism, or an **Owner-attested standing admission** for hosts without one. A standing admission is a statement recorded in the configuration. It names the host and the workload classes the Owner admits there (for example, "this project's test suite and builds, one at a time"), with any limits. Under a standing admission the Senior still checks actual host load where it practically can, and stops on visible distress. A standing admission is the Owner's permission and accepted risk, not mechanical host protection. Worker dispatch is admitted under it only if the admission names worker dispatch. Seniors never author or edit admission or attestation values; only the Owner does.
- *Illustrative:* `a local admission daemon with a ready/admit interface`, or `standing admission: workstation-1, project test suites and builds, one at a time`.
- **Unlocks:** heavy work and worker admission (worker dispatch only where a standing admission names it).
- **If unset:** host protection is unknown and heavy work is not authorized.

### HEAVY_WORK_QUEUE
- **Meaning:** a shared queue that schedules heavy work across lanes.
- *Illustrative:* `a queue CLI with request/ready/wait/complete`.
- **Unlocks:** queued, coordinated scheduling of heavy work.
- **If unset:** do not invent one; rely on the host resource authority's own admission at launch.

### COORDINATOR
- **Meaning:** whether the optional Coordinator role exists, and how its seat is designated.
- *Illustrative:* `enabled; Owner designates the seat`.
- **Unlocks:** the Coordinator role.
- **If unset:** no Coordinator. Deterministic machinery and contracts continue; no lane may elect itself Coordinator.
- **If enabled without `HEAVY_WORK_QUEUE`:** the Coordinator schedules through its records and messaging only. Queue-specific duties are unavailable, and the Coordinator never grants admission.

### COORDINATION_WORKSPACE
- **Meaning:** the Coordinator's permanent workspace.
- *Illustrative:* `/srv/coordination`.
- **Unlocks:** durable Coordinator records.
- **If unset:** no Coordinator records.

### MESSAGING_INTERFACE
- **Meaning:** how lanes message each other.
- *Illustrative:* `Claude Code native SendMessage; a durable message bus for other hosts`.
- **Unlocks:** durable and cross-host messaging.
- **If unset:** lanes may use the Senior runtime's native same-host session messaging (for example, Claude Code's SendMessage) where the runtime provides it. Durable or cross-host messaging is unavailable; otherwise lanes communicate through the Owner.

### WORKER_INTERFACE
- **Meaning:** the execution interface for Subordinate work, through which a Senior dispatches compiled execution-only contracts.
- *Illustrative:* `an MCP server exposing preflight/dispatch/inspect`. The reference installation used its own system, described in REFERENCE_INSTALLATION.md.
- **Unlocks:** Subordinate dispatch.
- **If unset:** no dispatch; substantive implementation waits.

### WORKER_DEFAULT_INTENT
- **Meaning:** the logical worker intent used when a contract names none. It must be one of `WORKER_ALLOWED_INTENTS`.
- *Illustrative:* `balanced-code`.
- **If unset or not allowed:** no dispatch.

### WORKER_ALLOWED_INTENTS
- **Meaning:** the logical worker intents that may be selected. Another allowed intent is selected only by the directive `WORKER INTENT OVERRIDE: <intent>` or a clear authorized Owner/task imperative.
- *Illustrative:* `[balanced-code, fast-code]`.
- **If unset:** no dispatch.

### WORKER_CIRCUIT_BREAKER
- **Meaning:** the Owner-controlled switch that hard-denies paid dispatch.
- *Illustrative:* `a CLI status/enable/disable switch`.
- **If unset or its state is unknown:** paid dispatch is denied.

### INFERENCE_GATEWAY
- **Meaning:** an optional gateway beneath the worker interface that owns exact model, provider and reasoning realization.
- *Illustrative:* `a self-hosted routing gateway`.
- **Unlocks:** gateway-dependent realization.
- **If unset:** only gateway-dependent capabilities are unavailable. Seniors never choose providers themselves either way.

### FINANCIAL_AUTHORITY
- **Meaning:** who may authorize spending, and on which accounts or billing classes.
- *Illustrative:* `Owner only; paid API on account X`.
- **Unlocks:** any spending.
- **If unset:** no spending of any kind.

### BUDGETS
- **Meaning:** Owner budget posture and limits.
- *Illustrative:* `per-task ceiling; monthly ceiling`.
- **If unset:** no spending.

### AI_ALLOWANCE_VIEW
- **Meaning:** a read-only view of AI subscription and API allowance: fresh, stale or unknown status, shared usage and reset times.
- *Illustrative:* `a local status command`.
- **If unset:** allowance is unknown, which is not zero and not exhausted. Substantial native review launches proceed only on an Owner attestation of available allowance. The attestation may be standing and scoped, for example `up to 3 substantial reviews per day for project acme-tools`, recorded in the configuration.

### PROTECTED_RESOURCES
- **Meaning:** credentials, continuity records, Source Folders, lane homes and acceptance evidence that workers must never reach.
- *Illustrative:* `~/.ssh, lane homes, the Source Folder root`.
- **Default protection:** the configuration file itself is always protected.
- **If unset:** treat every lane home, credential store, Source Folder location and the configuration file as protected, and do not dispatch workers until the list is confirmed.

### ADJUDICATOR
- **Meaning:** the independent review model. Throughout the package, "Sonnet" means this.
- *Illustrative:* `Claude Sonnet via a native read-only subagent`.
- **If unset:** required independent review is unavailable, so load-bearing work cannot be accepted.
- **Changing the model:** the reviewer model is fixed in `agents/tdc-adjudicator-readonly.md` (`model:`) and named in `skills/TheAdjudicator/SKILL.md`. Using a different adjudicator means editing both, and then re-verifying the reviewer per INSTALL.md.

### ADJUDICATOR_AGENT_DEFINITION
- **Meaning:** the installed read-only reviewer agent definition.
- *Illustrative:* `the package's agents/tdc-adjudicator-readonly.md, after installation`.
- **If unset or its tool restriction is unverified:** do not rely on the review.

### ISOLATED_REVIEW_VEHICLE
- **Meaning:** an optional, separately qualified isolated environment in which a reviewer may execute tests.
- **Unlocks:** execution-based review.
- **If unset:** reviews are static, and execution proof stays with the Senior.

### VERSIONING_POLICY
- **Meaning:** an optional project-specific version ladder, for example a pre-1.0 capability ladder.
- **If unset:** use only the general Versioning Awareness rules. A missing version is reported as `VERSION UNKNOWN`, never invented.
