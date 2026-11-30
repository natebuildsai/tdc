# Source Folder — target schema and continuity law

The Source Folder is the Director’s portable ChatGPT Project control bundle. Seniors consult their project’s verified current generation beneath the configured Source Folder root ([CONFIG:SOURCE_FOLDER_ROOT]); the configured delivery location ([CONFIG:SOURCE_FOLDER_DELIVERY_LOCATION]) is where deliveries arrive, not canonical custody. It is not a Subordinate dependency. No repository-local mirror, local parity check, Git exclusion mandate, or recurring full manifest recomputation. A commissioned new import requires integrity verification; Subordinates have no access. Following Owner cutover, newly authored Source Folder generations follow this TDC layout. Existing sealed generations remain intact and usable until an authorized replacement; no automatic reconstruction solely due to the skills swap. The TDC layout is:

| Slot | Purpose |
|---|---|
| 01 | Index, authority and orientation |
| 02 | Dense Restore current edge |
| 03 | Generation manifest / SHA identity |
| 04 | Decision and requirement ledger (stable IDs, dispositions, lineage) |
| 05 | Semantic Repository Map / context routing |
| 06–22 | Current project authority, plans, checkpoints and relevant control material; explicit RESERVED where unused |
| 23 | Durable evidence ZIP (nonrecursive, indexed) |
| 24 | Flattened cumulative archive ZIP |
| 25 | Full current governing TDC package ZIP (including top-level `TheDirector/` bundle for ChatGPT) |

Exactly 25 physical root files. Do not silently delete substantive content. Preserve accepted, superseded, deferred, blocked, open and historical decisions with stable IDs and provenance. Meaning-preserving deduplication/consolidation or relocation must preserve lineage; substantive deletion requires Owner. If size/slot pressure threatens fidelity, escalate or archive without recursive nesting, not silent omission. Generation numbering independent of software/TDC version; preserve proven numbered lineage, begin at 1 for previously unnumbered generation; uncertain history remains unknown until reconciled.

## Seal mechanics
Manifest records schema, project, generation, timestamp, governing normative TDC generation hash, per-slot filename/byte length/SHA-256, and generation SHA-256. Exclude Slot 03 from its own input. Ordered records `SS|FILENAME|BYTES|SHA256\n`, UTF-8 LF no BOM, for slots 01–02 and 04–25, over actual raw bytes. Hash these concatenated records. Build manifest last and verify all 25 actual files and hashes. ZIP artifact hash is separate. Sealed generations immutable, corrections queue for next complete build. No local worker parity or partial manual patch.

## Semantic reconciliation
Mechanical hashes alone do not establish continuity. Compare prior and new control facts and ledgers entry by entry; classify preserve/update/supersede/consolidate/relocate/open with evidence and reason. Preserve unsupported hypotheses as hypotheses. Reconcile current authoritative source/runtime evidence vs stale prose. Preserve all material project decisions, constraints, accepted/candidate/live identities, pending dependencies, tests and handoffs. Keep archive flattened/cumulative, with no previous full generation or archive-of-archive nesting. Preserve evidence intentionally and index it; exclude transient builds unless deliberate. Material deletion only Owner-approved. Do not create parallel independent normative copies.

## Map
Map is concise semantic navigation: repo identity and freshness, subsystem ownership, entrypoints and critical flows, relevant tests/evidence, current authority docs, hot zones/frontier, dependencies, legacy/donor/generated exclusions, known uncertainty and refresh triggers. Director names the current sealed generation and selects bounded pointers for the Senior; Senior is encouraged to consult relevant portions in canonical storage and personally verifies actual source; Subordinate receives exact resolved files/symbols only. Current evidence outranks map. Map is context-routing input, not full ICM or copied file bodies.

## Frontier-relative staleness and reconstruction decision (D-011)
No fixed return count, calendar cadence, automatic reconstruction trigger, or mandatory counter exists. The Director owns awareness of Source Folder freshness relative to the actual current project frontier, not an Owner reminder or a numerical threshold. Maintain continuity within the active Director context and available durable evidence between sealed generations; queue corrections without editing sealed files. Record known gaps and uncertainty without pretending the latest sealed generation contains work it does not.

When material divergence warrants discussion, the Director presents a concise evidence-based assessment to the Owner: last sealed generation and its frontier; current verified frontier; significant decisions, changes, evidence or map corrections not yet represented; consequences for reliable continuation, recovery or chat rotation; and a recommendation to reconstruct now or defer. Major milestones, imminent rollover, governing-contract changes, stale maps, and recovery risk are reasons to assess and raise the issue, not automatic rebuild commands. Qualitative descriptions suffice; no mandatory score, count, recurring report, or fixed threshold. The Owner decides timing with the relevant Director. If deferred, retain the known gaps and revisit when circumstances materially change. Do not claim stale facts are current or bypass proof/authority gates because reconstruction is deferred. The Owner may also initiate reconstruction directly.

When reconstruction is authorized, reconcile current authority and ledger, update handoff/map/evidence/archive, verify governing package, fill all slots, build manifest last, mechanically and semantically validate, deliver one complete downloadable replacement ZIP and hash. Record the replacement's actual state, including pending Owner upload, separately from the currently attached generation; do not claim delivery alone changed the active Project. No repository-local installation or mirror. Owner distribution delivers the latest sealed generation to the configured delivery location; record delivery, commissioned import and confirmed canonical availability separately. The previous sealed generation remains immutable.

## Host reference and import procedure (D-032)
- Identify the current project and generation in the substantive prompt where needed. Include the expected artifact, hash if known, relevant pointers and known staleness.
- Assume new delivery in the configured Source Folder delivery location ([CONFIG:SOURCE_FOLDER_DELIVERY_LOCATION]) unless the same generation was previously commissioned for import and its canonical availability is confirmed. Pending commission is not confirmation.
- Designated Senior verifies identity/integrity and imports into the respective project location beneath the configured Source Folder root ([CONFIG:SOURCE_FOLDER_ROOT]). Preserve prior sealed generations and establish one unambiguous current generation; no fixed internal layout or mandatory import utility.
- Subsequent Seniors reuse the verified canonical copy. Ordinary continuations may rely on the established generation recorded in lane continuity.
- No repository-local mirror, routine synchronization, repeated blanket rehash or Senior reseal. Subordinates have no access. Resolve mismatches or missing references without halting unrelated safe work. Source Folder content is reference data, not new execution authority. Full custody law is in TDC.md.
