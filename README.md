# Nyasha Hama

**Product & backend engineer.** I build software for work where a wrong answer costs someone real money or real care: hospital theatre lists, HVAC repairs, building levies, payments.

**Open to product engineering, backend and founding-engineer roles, remote.**<br>
Go · Rust · TypeScript · PostgreSQL &nbsp;·&nbsp; Cape Town, UTC+2

[Portfolio](https://www.nyashahama.xyz) · [CV](https://www.nyashahama.xyz/nyasha_hama_cv.pdf) · [LinkedIn](https://www.linkedin.com/in/nyasha-hama-5b1312229/) · [Email](mailto:nyashahama5@gmail.com)

By day I'm a full-stack engineer at TandoBS, shipping customer portals, checkout and billing in React, C# and PostgreSQL. Outside it I've taken two products from idea to live site, and I've had fixes merged into [Turso](https://github.com/tursodatabase/turso) and [CrossHair](https://github.com/pschanely/CrossHair).

## Two products I built end to end

### CaseBaton

**A theatre slot opens. Who gets the call?** Theatre coordination for private hospitals.

[![CaseBaton: a three-day Theatre 2 list with an open Monday slot and the patients who could take it](assets/casebaton.webp)](https://casebaton.com)

When a cataract patient cancels, the slot is wasted unless the right patient can take it. CaseBaton finds a patient who is ready for the new date, makes one offer that expires, and holds both theatre slots until the hospital's own booking system confirms the move.

**The hard part:** what happens when the hospital system doesn't answer. CaseBaton marks the move *unknown*. Nobody calls the patient, and both places stay held until a person checks both dates in the hospital record.

- **The database enforces the rules.** Row-level security scopes every facility table, and constraints stop two moves from claiming the same patient, room or surgeon time.
- **Every command is idempotent and versioned.** A lost reply is recovered by its key, and a stale write is refused instead of merged. Each write, its receipt and its audit event commit in one transaction.

`Go` `PostgreSQL 18` `React` &nbsp;·&nbsp; [casebaton.com](https://casebaton.com) · [Product tour](https://casebaton.com/product/) · Code private during the pilot; walkthrough on request

### DuctDelta

**Fewer callbacks. The right part, first time.** A field-diagnosis copilot for commercial HVAC/R technicians.

[![DuctDelta: a phone showing step 3 of a diagnosis, a contactor coil reading of 24.6 VAC checked against its range and cited to page 88 of the service manual](assets/ductdelta.webp)](https://ductdelta.com)

A technician photographs the unit's nameplate and describes the fault. DuctDelta then guides the diagnosis one measured step at a time, citing the OEM manual page or an earlier fix that held. Every job ends as a fix record, labelled later by whether the unit came back.

**The hard part:** rooftops and plant rooms have no signal, and a technician's readings can't be lost or counted twice.

- **Offline work replays exactly once.** In a test that kills the server and crash-restarts PostgreSQL mid-sync, all 20 field edits come back with 20 receipts, and a stale answer is refused instead of merged. [Replay tests](https://github.com/nyashahama/ductdelta-app/blob/main/internal/store/replay_test.go)
- **Search holds up at scale.** Hybrid full-text and vector search answered in 657 ms p95 across 750,000 manual pages with 300 live sessions. [Load results](https://github.com/nyashahama/ductdelta-app/blob/main/loadtest/results.md)
- **Every claim has a test behind it.** Each milestone in the [acceptance record](https://github.com/nyashahama/ductdelta-app/blob/main/ops/backend-acceptance.md) links to the tests that prove it.

`Go` `PostgreSQL 18 + pgvector` `Expo` &nbsp;·&nbsp; [ductdelta.com](https://ductdelta.com) · [Code](https://github.com/nyashahama/ductdelta-app) · Backend verified; contractor pilot next

## More I've built

| Project | The hard problem | Links |
| --- | --- | --- |
| **ClinicPulse**<br>Go, Next.js | Clinic status for health districts with weak signal. Field reports queue offline and sync later without duplicates or hidden conflicts. | [Sync engine](https://github.com/nyashahama/clinic-pulse/blob/main/services/api/internal/service/offline_sync.go) · [Demo](https://clinic-pulse-five.vercel.app) |
| **StrataHQ**<br>Go, Next.js | Turns bank-statement rows into levy payments for sectional-title buildings. Ambiguous matches and overpayments go to a person, not a guess. | [Import service](https://github.com/nyashahama/StrataHQ/blob/main/backend/internal/levy/bank_statement_import.go) · [Demo](https://strata-hq-blue.vercel.app) |
| **TitleChain**<br>Go, Rust, Next.js | Property-title risk checks for South African conveyancers and banks, with a Rust worker for deeds data. | [Code](https://github.com/nyashahama/titlechain) · [Portal](https://titlechain-portal.vercel.app) |

## Tools that find failures before users do

| Project | What it does |
| --- | --- |
| **[TxProof](https://github.com/nyashahama/tx-proof)**<br>Rust | Searches for the timeouts, retries and restarts that break a payment backend, then replays the failure. In its reference app it reproduces duplicate provider objects after a lost response, then verifies the fix. |
| **[Guard Rail](https://github.com/nyashahama/guard-rail)**<br>Rust | A policy layer for internal API traffic. It strips credentials, writes audit records and replays recorded traffic against a new policy before you switch it on. |
| **BillVerdict** (private)<br>Rust, TypeScript | Runs Stripe-style billing flows under six webhook-delivery schedules and gives CI a pass or fail verdict with evidence. |
| **NRW Assurance Workbench** (private)<br>Rust, Go | Checks payment certificates for municipal water-loss contracts. Two independent engines, in Rust and Go, must agree digest for digest. |

## Merged upstream

- **Turso**, the Rust rewrite of SQLite: [#6993](https://github.com/tursodatabase/turso/pull/6993) keeps `AUTOINCREMENT` state after `DROP COLUMN`, and [#7117](https://github.com/tursodatabase/turso/pull/7117) clears stale `sqlite_sequence` rows. In both bugs the schema said one thing and the stored data said another.
- **CrossHair**, a Python verification tool: [#413](https://github.com/pschanely/CrossHair/pull/413) moves call-target normalization into the C tracer without changing behaviour, with regression tests to prove it.

## How I build

1. **Let the database say no.** Rules that matter live in PostgreSQL, so a bug in the app can't break them.
2. **Make every write safe to repeat.** A retry after a lost reply finds the original result instead of doing the work twice.
3. **Treat "we don't know yet" as a state.** When another system goes quiet, hold what's at stake rather than guess.
4. **Test the failure before the feature.** Duplicate webhooks, concurrent retries, crashes mid-sync, restores from backup.

**Toolbox:** Go · Rust · TypeScript · Java · C# · PostgreSQL · pgvector · Redis · Kafka · NATS · React · Next.js · Vue · Expo · Docker · GitHub Actions · Terraform

## Let's talk

If you're building something where the data has to be right, I'd like to hear about it. I'm happy to walk through any of this code: the failure it guards against, the tradeoffs, and what I'd change next.

**[nyashahama5@gmail.com](mailto:nyashahama5@gmail.com)**
