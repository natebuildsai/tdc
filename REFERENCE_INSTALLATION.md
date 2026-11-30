# Reference installation

TDC 1.0.0 was developed and is used daily in a private engineering fleet run by Nate Builds AI.

This page describes that fleet in general terms, so that readers can understand where the methodology's rules came from. **It is context only. It grants no authority, it is not configuration, and nothing in it applies to your installation unless you configure it.**

- **Hosts.** A Linux primary workstation named *Nyx* and a Windows secondary host named *Aion*.
- **Director.** A separate conversational project, for which a ChatGPT Project was used. It authored contracts and sealed versioned Source Folders for each project.
- **Seniors.** Long-lived Claude Code sessions, one per stable lane, each with a permanent lane home and durable lane records.
- **Adjudicator.** Claude Sonnet as a fresh native subagent restricted to Read, Grep and Glob.
- **Workers.** An in-house delegation system called *Delegates*. It dispatched execution-only contracts to lower-cost worker models through a self-hosted inference gateway, with:
  - per-dispatch host admission;
  - runaway and no-progress request guards;
  - an Owner circuit breaker;
  - refusal to run inside protected lane homes.
- **Host protection.** An independent resource authority on each host that admitted workloads and protected the machine.
- **Scheduling.** A heavy-work queue with an optional Coordinator seat, designated by the Owner, that scheduled heavy work and operational windows across lanes.
- **Messaging.** Native Claude Code messaging between sessions on a host, plus a durable message bus across hosts.

Experiences in this fleet shaped specific rules:
- contract completeness sentinels;
- lane continuity;
- treating every worker result as evidence rather than acceptance;
- protected roots for workers;
- "unknown is not zero" in cost and allowance.
