# SCF-VERSIONING-AWARENESS — Repository/build/release provenance and versioning law

## Always-on working-state awareness

Apply this law on **every project task**, even when no VERSION field is being changed. Before mutation and before acceptance/return, establish enough provenance to distinguish:

```text
pre-existing repository/system state
owner-created or unrelated dirty/untracked changes
previously accepted coordinates/state
task-created mutations
generated/build output and temporary artifacts
candidate vs accepted/integrated/live identity when relevant
```

Do not claim pre-existing material as newly created, silently overwrite unrelated owner work, or treat untracked/generated material as disposable without provenance. If ownership/provenance is uncertain, preserve it and report uncertainty rather than guessing.

Temporary build/scratch cleanup uses this same provenance boundary: remove task-created transient artifacts that are not accepted deliverables/evidence/runtime state; do not blindly delete pre-existing or ownership-uncertain files.

## Release/version classification

Versioning communicates **change/compatibility class**. It is not a milestone counter, maturity score, date field, build identity, worker-family selector, reasoning selector, or routing trigger.

Use the detailed release/version rules below whenever a task creates or changes a version, milestone, promotion/release state, release note, compatibility declaration, release artifact name, or exact build identity.

## Version discovery / unknown and proven-unversioned projects

Before assigning, changing, or validating a version, mechanically inspect the project's accepted version authority (for example authoritative package metadata, version files, release records/tags when the project uses them, current control documentation, or another owner-accepted source).

Keep these states separate:

```text
VERSION KNOWN
VERSION UNKNOWN
UNVERSIONED (PROVEN)
```

- `VERSION UNKNOWN` means the available accepted evidence did **not establish** a current version. Missing evidence is not proof that the project is intentionally unversioned.
- `UNVERSIONED (PROVEN)` requires **positive accepted authority** showing that the project intentionally has no version/version scheme.
- Neither state grants permission to invent `0.1.0`, assume SemVer, infer a version from milestones/repository age/commit count/artifact names, or silently establish a versioning scheme.

If a task requires establishing an initial version or versioning scheme from either `VERSION UNKNOWN` or `UNVERSIONED (PROVEN)`, ask the Owner before applying one.

Unknown is a valid evidence state. Proven unversioned is a different positive claim. Do not collapse them.

## Canonical release identity

Keep these dimensions separate:

```text
VERSION
MILESTONE
STATE
DATE
INTENDED PUBLIC RELEASE
BUILD IDENTITY
```

Preferred record shape:

```text
VERSION:                  <MAJOR.MINOR.PATCH>
MILESTONE:                <project capability label>
STATE:                    <qualification/promotion state>
DATE:                     <YYYY-MM-DD>
INTENDED PUBLIC RELEASE:  <Yes|No>
BUILD IDENTITY:           <git SHA / artifact SHA-256 / build ID / exact equivalent>
```

For Git-backed release artifacts, record both source commit and artifact SHA-256 when useful. For non-Git projects, use an exact artifact/tree manifest/hash or equivalent immutable identity.

VERSION and BUILD IDENTITY are independent dimensions. **Changing VERSION does not by itself require a new BUILD IDENTITY.** A new BUILD IDENTITY is required when the identified artifact's bytes, tree, commit, or equivalent immutable identity changes. If VERSION is embedded in that artifact, changing VERSION changes the artifact and therefore BUILD IDENTITY. If VERSION is external metadata and the identified artifact remains identical, BUILD IDENTITY may remain unchanged.

When VERSION is embedded in multiple shipped locations, a version change must update every required location consistently. Prefer validator-checked agreement across manifests, skill headers, compatibility records, package metadata, and any other authoritative embedding. A mixed-version release unit is not a successful promotion.

## Version-number law

For semantic-version-like `MAJOR.MINOR.PATCH`, the first numeric component is **MAJOR**. Increasing that first component is a **MAJOR promotion**. Every MAJOR promotion is owner-controlled and requires the Owner's explicit approval before it is applied, claimed, tagged, packaged, or published. This includes `0.x.x -> 1.0.0`; pre-1.0 status does not grant a worker authority to cross the `0 -> 1` boundary. A parent/worker may return a `MAJOR CANDIDATE` recommendation with compatibility evidence, but it must preserve the current version until owner approval.

Canonical numeric components are non-negative integers. **There is no policy cap or rollover width on MAJOR, MINOR, or PATCH.** `1.16852.123` is valid. `0.1000000.7` is valid. Never increment MAJOR merely because MINOR became large, and never increment MINOR merely because PATCH became large.

Use ordinary SemVer-compatible syntax for canonical versions: numeric components are dot-separated and do not use leading zero padding. Date is a separate field; do not encode the release date as a `-8-26` prerelease suffix. If a machine-facing SemVer string truly needs date/build metadata, `+YYYYMMDD` may be used as build metadata, but the canonical DATE field remains authoritative.

### Pre-1.0 capability-development projects

When the project intentionally uses a configured pre-1.0 capability ladder ([CONFIG:VERSIONING_POLICY]):

```text
0.X.0  new accepted architectural/capability milestone
0.X.Y  compatible correction to the accepted 0.X milestone; no new capability boundary
1.0.0  explicit supported/stable external or runtime contract begins
```

The milestone remains a separate field (for example `M12`, `R3` or `Phase 4`). Do not append the milestone or acceptance state to the canonical version merely to make the string descriptive.

The transition from any `0.x.y` development line to `1.0.0` is a **MAJOR / stability-epoch promotion** for the project's release process: it begins an explicit supported external/runtime contract and therefore requires the same independent compatibility qualification expected at a major contract boundary.

### 1.0.0 and later

Classify by supported-contract compatibility:

```text
PATCH  compatible correction; no new supported capability boundary
MINOR  backward-compatible new capability
MAJOR  incompatible supported-contract change
```

A large internal rewrite may remain MINOR/PATCH when the supported contract is preserved. A small change may require MAJOR when it breaks a supported contract.

**Version class never selects a worker family or reasoning level and never independently selects another routing path.** Subordinate-model routing obeys the active qualified runtime selection and Owner authority; version class does not alter that result. PATCH/MINOR/MAJOR may change required review rigor, especially at a MAJOR boundary, but the number itself is not a profile trigger.

Do not down-classify a breaking change to MINOR/PATCH to avoid a compatibility audit or other required process. When the compatibility class is genuinely contestable, preserve the current/intended version and return the decision with evidence rather than guessing downward for convenience.

### Backports and maintained release lines

Patch the release line actually being serviced. A fix to released `9.1.7` may become `9.1.8` even while `9.3.x` is the newest live line. Do not collapse an older-line hotfix into the newest-line numbering merely because a newer line exists. Cross-line support/backport policy remains project-specific.

## Candidate and promotion law

Version assignment and promotion are separate.

Preferred state vocabulary:

```text
PLANNED
IN DEVELOPMENT
CANDIDATE
TECHNICALLY ACCEPTED
INTEGRATED
LIVE / RELEASED
```

Projects may use a more specific state vocabulary when already established, but do not overload VERSION to encode it.

Before a version has ever become LIVE/RELEASED, candidate corrections that change the identified artifact normally keep the intended VERSION and produce a new BUILD IDENTITY. Do not burn `1.2.1`, `1.2.2`, etc. merely because candidate builds changed before `1.2.0` was released.

After a release is LIVE/RELEASED, do not silently replace its bytes. A compatible correction becomes a PATCH release; a new compatible capability becomes MINOR; an incompatible supported-contract change becomes MAJOR.

If STATE is embedded inside the product artifact itself, changing STATE changes the artifact bytes and therefore BUILD IDENTITY. Never claim byte identity survived a promotion when release metadata inside those bytes changed.

Promotion mechanics and qualification are governed by the active project promotion procedure when a promotion event is in scope. A version-classification result alone never grants promotion authority.

## Intended public release

`INTENDED PUBLIC RELEASE: Yes|No` records distribution intent only.

- `Yes` means the release is intended for eventual public distribution once the required release state/authority is reached.
- `No` means it is private/internal/experimental/infrastructure-only or otherwise not intended for public distribution.

**This field never grants publishing, hosting, deployment, sharing, submission, or public-exposure authority.** `Yes + CANDIDATE` means “planned for eventual public release,” not “publish now.” Actual publication remains separately owner/operator-authorized.

Changing intended-public-release intent does not by itself determine MAJOR/MINOR/PATCH. It changes release metadata; if embedded in the artifact, it also changes BUILD IDENTITY.

## TDC Senior behavior

Versioning Awareness is advisory classification law in Director and senior-parent contexts. It is **not** a required Subordinate prompt layer. It does not grant metadata-editing authority beyond the active task contract and it does not:

- promote a candidate;
- declare technical acceptance;
- authorize public release;
- select a worker family, reasoning level, or routing path by version class alone;
- change the milestone without task/owner authority;
- invent compatibility promises;
- rewrite historical accepted version identities merely to make them conform to current policy.

When evidence is insufficient to classify a compatibility change, preserve the current/intended version and return the uncertainty/decision instead of guessing a bump.

For every substantive TDC **senior-parent task**, the Director (or the Owner) supplies a task-specific **Versioning action**. The senior follows it unless current evidence proves it impossible or inconsistent, in which case it reports the conflict instead of silently selecting another bump. Accepted forms include `NO VERSION CHANGE`, an authorized PATCH/MINOR target, `VERSION CLASSIFICATION PENDING — DO NOT APPLY; RETURN RECOMMENDATION`, `MAJOR CANDIDATE ... OWNER APPROVAL REQUIRED; DO NOT APPLY`, an explicitly owner-approved MAJOR target, `VERSION UNKNOWN`, and `UNVERSIONED (PROVEN)`.

A Subordinate execution contract does **not** receive this field or the surrounding classification philosophy. If implementation includes an exact authorized version-file edit, the senior passes only the concrete file/value change and exact worker-runnable proof. The Subordinate does not choose PATCH/MINOR/MAJOR, establish a versioning scheme, or adjudicate publication/promotion authority.

`VERSION CLASSIFICATION PENDING` is appropriate when a current version is known but the correct PATCH/MINOR/MAJOR classification genuinely depends on the senior investigation. It is not permission to apply a bump; the senior returns a recommendation and evidence for the parent/owner decision.
