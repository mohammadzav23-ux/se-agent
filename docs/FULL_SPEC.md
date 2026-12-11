# Full Spec: SeedVault — Community Seed Library Manager

**Team:** Solo project  **Date:** 2026-12-10  **Committer:** Mohammad Javed

**Roles:** Product Owner Mohammad Javed | Process lead Mohammad Javed | Architect Mohammad Javed | Quality lead Mohammad Javed | Prompt engineer Mohammad Javed

---

## 0. The idea (Chapter 1)
- The single main problem, and for whom (one sentence): Community seed libraries lend seed that may already be dead — onion seed dies in about a year, lettuce lasts six — and SeedVault tells the volunteer librarian, for every packet, whether it is viable, in its last expected year, or likely dead, so dead seed is never lent by accident.
- Who is harmed if this app fails, is wrong, or leaks data? Borrowers who plant dead seed lose a growing season; the library loses trust. There is no personal data to leak — borrowers are never named — so the worst failure is a wrong viability answer or a corrupted collection file, which is why corrupted data must error clearly and never be silently overwritten.
- Anything the app must never do (privacy, safety, legal): Never record borrower names or personal information; never use the network; never silently delete or overwrite collection data; never lend likely-dead seed without an explicit, recorded override.
- AI contribution: AI suggested several project ideas; I rejected account-based and marketplace ideas and chose SeedVault for its real domain rules (species lifespans, evidence overriding estimates).

## 1. Process and plan (Chapters 2 and 3)  Owner: Mohammad Javed
- Process model we chose and **why it fits this app**: Incremental development with plan-driven documents where they earn their keep. Seed-library requirements are stable and well understood, which argues for planning; interface and report details benefit from feedback after a first working slice, which argues for increments.
- Practices we actually use: sprints, board (this spec + workbook), retrospective, code review (self-review against checklists), tests on every change. No stand-up — solo, replaced by a written log.
- **Definition of Done** (checklist):
  - [ ] Requirement implemented in the service layer, not the CLI
  - [ ] At least one automated test per Must requirement, including a failure case
  - [ ] `python -m pytest` passes in under 10 seconds
  - [ ] README/run instructions updated if commands changed
  - [ ] AI contribution note written for anything AI-drafted
- Sprint plan (what is working at the end of each sprint):

| Sprint | Working software at the end | se-agent run? |
|---|---|---|
| 1 | Models, species profiles, add/list with derived status, JSON storage | Yes — first generation run |
| 2 | Lend with refusal/override, returns as new records, germination tests | Yes — refinement run |
| 3 | Report, search, validation hardening, full test suite, README | Only if defects remain |

- Biggest schedule risk and what we will do about it: Generated code that tangles rules into the CLI, making tests hard. Mitigation: the prompt fixes the layered structure and file responsibilities up front, and the traceability matrix is required output.
- AI contribution: AI drafted the sprint split; I moved germination tests into Sprint 2 (they are core value, not polish).

## 2. Requirements (Chapter 4)  Owner (Product Owner): Mohammad Javed
**Stakeholders and what each wants:**

| Stakeholder | Wants |
|---|---|
| Volunteer librarian | Fast, trustworthy viability answers at lending time; no dead seed lent by accident |
| Borrowers (indirect) | Seed that actually sprouts; never to be named or tracked in a system |
| Future maintainer | Rule changes in one place, guarded by tests |
| Instructor | Evidence of engineering process; reasonable generation-run cost |

**User stories**, each with acceptance criteria:
1. As a librarian, I want to add a donated packet with variety, species, harvest year, and quantity, so the collection stays current. *Acceptance:* adding "Cherokee Purple" tomato 2024 ×5 in 2026 lists it at age 2.
2. As a librarian, I want each packet's viability computed from species lifespan and age, so I never guess. *Acceptance:* tomato 2022 → test-soon and tomato 2021 → likely-dead in 2026.
3. As a librarian, I want lending likely-dead seed refused unless I explicitly override, so mistakes are deliberate and recorded. *Acceptance:* refusal leaves quantity unchanged; override records the loan as an override.
4. As a librarian, I want returns recorded as new current-year packets, so fresh seed starts a new lifecycle. *Acceptance:* a 2026 return appears as a new viable 2026 record; the old record is unchanged.
5. As a librarian, I want germination test results to override estimates, so evidence beats age. *Acceptance:* 9/10 sprouted revives a likely-dead packet to viable; 2/10 condemns a young packet to likely-dead.

**Requirements table** (IDs match the final project prompt exactly)

| ID | Type | Requirement (one testable sentence) | Priority | Acceptance test (input -> expected result) |
|---|---|---|---|---|
| R1 | F | Add a packet (variety, species, harvest year, quantity); each addition is its own record | Must | add "Cherokee Purple" tomato 2024 5 -> listed, age 2 in 2026 |
| R2 | F | Species lifespan table in one editable place; unknown species default 3 years | Must | unknown species packet uses 3-year lifespan |
| R3 | F | Status derived from age vs lifespan: viable / test-soon / likely-dead; never stored | Must | tomato 2022 -> test-soon; tomato 2021 -> likely-dead (2026) |
| R4 | F | List sorted test-soon, then viable, then likely-dead | Must | mixed collection lists in that order |
| R5 | F | Lend packets; likely-dead refused without explicit override; overrides recorded | Must | lend likely-dead -> error, quantity unchanged; with override -> loan recorded |
| R6 | F | Returns create new records with current year as harvest year | Must | return in 2026 -> new viable 2026 record |
| R7 | F | Germination tests recorded; evidence overrides estimate (≥70% viable, <30% likely-dead, else test-soon) | Must | 9/10 -> 90.0%, viable; 2/10 -> likely-dead |
| R8 | F | Collection report: counts by status, on loan, % viable; empty-safe | Must | empty collection -> clear message, no division by zero |
| R9 | F | Persist in one local JSON file; corrupted file errors clearly, never silently overwritten | Must | corrupt file -> error, file untouched |
| R10 | F | Reject invalid input with clear errors and no data change | Must | quantity 0 / "two" / year 2030 / 11-of-10 sprouted -> each rejected |
| R11 | F | Case-insensitive substring search on variety/species | Must | search TOMATO -> matches tomato packets |
| R12 | F | swap-list command: viable packets only, one-page handout | Should | swap-list shows no test-soon/likely-dead packets |
| R13 | F | Filter list by status or species | Should | list --status viable shows viable only |
| R14 | NF (maintainability) | Rules in one service layer; adding a species is a one-table edit | Must | new species added without touching logic code |
| R15 | NF (sustainability) | Python stdlib only, one JSON file, no network, no accounts | Must | runs offline on a clean machine with only Python |
| R16 | NF (performance/reliability) | Start and list 1,000 packets in under 1 second; atomic saves | Must | timed list of 1,000 packets < 1s |
| R17 | NF (privacy) | No personal information anywhere; loans are dates/quantities only | Must | data file contains no name fields |
| R18 | NF (testability) | Logic unit-testable without CLI/filesystem; year injected; suite < 10s | Must | service tests run with fixed year, no I/O |
| R19 | NF (extensibility) | New command = one dispatch entry; new report reads through service layer | Must | swap-list added without storage changes |

**Out of scope** (so nobody builds it by accident):
- Borrower accounts or names, fines, due dates
- Barcode/QR labels, online catalogue, notifications
- Graphical/web interface, cloud sync, deployment
- Botanical advice beyond the lifespan table

**Requirements we removed as unnecessary, and why:**
- Borrower accounts — privacy risk, no lending benefit (seed libraries run on trust)
- Fines/due dates — seeds return by season, not by deadline
- Barcode labels — hardware dependency for a text-first tool

**Open questions** (better listed than guessed):
- How many species should the shipped lifespan table cover?
- Is a printed swap-list worth more to a real seed library than status filtering?

**Check:** Vague words replaced with observables: "fast" → under 1 second for 1,000 packets (R16); "safe" → corrupted file errors and is untouched (R9); "private" → no name fields in the data file (R17).
- AI contribution: AI drafted requirement wording; I set the domain rules myself (evidence thresholds, return-creates-new-record, refusal-with-override) and removed the account/fine requirements it first suggested.

## 3. Models (Chapter 5)  Owner (Architect): Mohammad Javed

**Context model:** Inside the system: packet catalogue, viability computation, lending/return/test recording, reporting. Outside: the librarian (terminal input/output), the system clock (current year, injected), the JSON data file (read at start, atomically rewritten on change). Nothing else crosses the boundary — no network, no other users, no borrower identity.

**Use case — Lend a packet (most important story):**
1. Librarian runs `lend <packet-id> <quantity>`.
2. System loads collection, computes the packet's status.
3. If likely-dead and no override flag: refuse with explanation; nothing changes.
4. If quantity exceeds stock: refuse; nothing changes.
5. Otherwise decrement stock, append anonymous loan record (date, quantity, override flag), save atomically, confirm.

**Class / data model:**
- `SeedPacket` (id, variety, species, harvest_year, quantity) — many packets may share variety/species; each addition is a separate record.
- `SpeciesProfile` (species, lifespan_years) — lookup table; unknown species resolve to the default profile.
- `Loan` (packet_id, date, quantity, override) — belongs to one packet; carries no borrower.
- `GerminationTest` (packet_id, date, sown, sprouted) — belongs to one packet; the latest test's evidence overrides the age estimate.

**State model:** Packet status is derived, with two kinds of transitions that must not be conflated: *time transitions* (viable → test-soon at age = lifespan → likely-dead beyond) and *evidence transitions* (a germination test can move a packet to any status regardless of age; a later test supersedes an earlier one). Invariant: status is computed from age or latest evidence on every read, never stored.

**Consistency check:** R12 (swap-list) appears in no model element — resolved: it is a report view over existing data, needing no new entity; recorded here so the gap is deliberate. Conversely, `Loan.override` is required by R5 and present in the data model.
- AI contribution: AI proposed storing status as a field; I rejected it — stored status goes stale every January; derived status with evidence override is the design.

## 4. Architecture (Chapter 6)  Owner (Architect): Mohammad Javed
- Pattern we chose: Layered architecture — CLI → service (business logic) → storage (JSON), with a separate domain model and species-profile table.
- Which non-functional requirements drove it: R14 (rules in one layer), R18 (service testable without CLI/filesystem), R15 (stdlib only, one file), R17 (no names, no network).
- Alternatives we rejected, and why: Single-script app (rules, printing, and file access tangle — fails R14/R18); SQLite (dependency and schema burden a single-user JSON file doesn't need — fails R15 simplicity); web app (deployment and accounts nobody asked for).
- **If the app uses an AI model:** It does not. AI develops the app via se-agent; the app contains no AI feature, so there is no per-use cost or AI failure mode.

**Decisions log**

| # | Decision | Alternatives | Reason (tie to an R-number) | Consequence |
|---|---|---|---|---|
| D1 | Layered CLI/service/storage | Single script; MVC web | Testable rules, minimal dependencies (R14, R18) | More files, clearer boundaries |
| D2 | Status derived; evidence overrides | Stored status field | Age changes yearly; stored status goes stale (R3, R7) | Status computed on every read |
| D3 | JSON file, atomic save | SQLite; plain overwrite | Human-readable, user-owned, crash-safe (R9, R15) | Whole file rewritten per save (fine at this scale) |
| D4 | Current year injected into logic | Read clock inside rules | Deterministic tests (R18) | CLI supplies the year explicitly |
| D5 | No borrower identity | Accounts/names | Privacy by design (R17) | Loans are anonymous counts |

- AI contribution: AI suggested SQLite early; I rejected it for JSON on R15 grounds and recorded the reasoning above.

## 5. Design and implementation (Chapter 7)  Owner: Mohammad Javed
- Modules, and the owner of each:

| Module | Owner | Responsibility |
|---|---|---|
| models.py | Mohammad Javed | Packet, loan, germination-test records |
| profiles.py | Mohammad Javed | Species lifespan table + default |
| service.py | Mohammad Javed | All viability/lending/return/test/report rules; no printing, no file access |
| storage.py | Mohammad Javed | JSON load/save, atomic write, corrupted-file error |
| cli.py | Mohammad Javed | Argument parsing, dispatch table, formatting only |

- Where the logic lives **apart from the display**: `service.py` — pure functions over records, current year passed in; the CLI never computes status itself.
- Design patterns we will use, and where: Command dispatch table in the CLI (new commands are one entry, R19); data-table-driven species profiles (R14); pure-function service layer (R18).
- Code or libraries we will reuse, with their licenses: Python 3.12 standard library only; `pytest` (MIT) for tests. Nothing else to license.
- Branching and review rule: Solo — small commits with descriptive messages; tests green before commit; self-review against the Definition of Done.
- Technical debt we are knowingly accepting: Whole-file JSON rewrite on each save (acceptable to thousands of packets); lifespan table covers common species only, with a documented default.
- AI contribution: AI drafted module responsibilities; I fixed the rule that service.py does no I/O — that boundary is what makes R18 possible.

## 6. Testing (Chapter 8)  Owner (Quality lead): Mohammad Javed
**Requirement-to-test map** (every Must has at least one):

| Requirement | Test (file::name) | Type | How we will check it can fail |
|---|---|---|---|
| R1, R10 | test_service.py::add_and_validation | unit | Break quantity validation; test must go red |
| R2, R3 | test_service.py::status_boundaries (parameterized age = lifespan−1/lifespan/lifespan+1, two species) | unit | Change a lifespan value; boundary test must fail |
| R4 | test_service.py::list_ordering | unit | Reverse sort; test must fail |
| R5 | test_service.py::lend_refusal_and_override | unit | Remove refusal; test must fail |
| R6 | test_service.py::return_creates_new_record | unit | Merge into old record; test must fail |
| R7 | test_service.py::evidence_override_thresholds (69.9/70.0, 29.9/30.0) | unit | Shift threshold; test must fail |
| R8 | test_service.py::report_empty_and_counts | unit | Remove empty guard; division error must surface |
| R9 | test_storage.py::roundtrip_and_corrupted_file | component | Overwrite on corruption; test must fail |
| R11 | test_service.py::search_case_insensitive | unit | Make search case-sensitive; test must fail |
| R1–R11 | test_cli.py::add_list_lend_test_report_flow | system | Break a command; flow test must fail |

**The three most important tests, in plain language:**
1. Tomato harvested 2021, listed in 2026 → status `likely-dead`; harvested 2022 → `test-soon`. (The core promise: age math is right at the boundary.)
2. Lending a likely-dead packet without override → error and quantity unchanged; with override → loan recorded as override. (The safety rule cannot be bypassed silently.)
3. Germination test 9/10 on a likely-dead packet → 90.0% and status `viable`; 2/10 on a young packet → `likely-dead`. (Evidence beats estimate, both directions.)

- Edge cases we will try to break each Must with: quantity 0, negative, non-numeric ("two"); empty variety; harvest year in the future (2030); sprouted > sown (11/10); sown = 0; empty collection report; corrupted JSON; unknown species; age exactly at lifespan.
- User testing: A home gardener outside the project, asked to catalogue five packets and lend one at a mock swap; learn whether status words (viable/test-soon/likely-dead) are understood without explanation. Outstanding — recorded honestly.
- What we are deliberately **not** testing, and why: Terminal rendering across platforms (plain text, low risk); performance beyond 1,000 packets (R16 bound); botanical correctness of lifespans (domain data, documented as editable).
- Test command: `python -m pytest` — target ≥90% line coverage of service.py, suite under 10 seconds, no network, no real-date dependence.
- AI contribution: AI proposed test list; I added the threshold-boundary values (69.9/70.0) and the "break it to check it can fail" column discipline.

## 7. Evolution (Chapter 9)  Owner: Mohammad Javed
- The most likely future change: More species in the lifespan table, then the swap-list handout (R12) and status/species filtering (R13).
- Impact analysis: Species addition = one table entry in profiles.py plus one boundary test (~15 minutes). Swap-list = one service query + one dispatch entry + tests; storage and models untouched (~1 hour). Filtering = CLI parsing + service predicate (~1 hour).
- What design choice today would make that change easier: Already made — data-table profiles (R14), dispatch-table commands and service-layer reports (R19), derived status (no migration when rules change).
- AI contribution: AI suggested a plugin system for reports; rejected as over-engineering for a single-user CLI.

## 8. Decisions we are least sure about
- Lifespan values per species are rules of thumb, not measurements — the germination-test override exists precisely because estimates are uncertain, but the shipped table's coverage is a guess.
- Whether `test-soon` should trigger at age = lifespan or one year earlier for short-lived species (onion's whole life is one year).
- Whether anonymous loans will frustrate a real librarian who wants to know who has what — privacy was chosen deliberately, but it is the requirement most likely to be revisited.

## 9. Run plan and cost (se-agent)  Owner (Prompt engineer): Mohammad Javed
- Prompts in `prompts/` we will use, in order: The router coordinates all four chapter prompts — `ch05_process_model.md`, `ch06_architecture.md`, `ch07-design.md`, `ch08-software-testing.md` — from the single project prompt; no fixed sequence is imposed.
- Model: `gpt-6-luna` (course default for iteration).
- Planned runs:

| Run | Sprint | Prompts | Model | Estimated cost |
|---|---|---|---|---|
| 1 | 1–3 (single generation) | All four chapter prompts via router | gpt-6-luna | ≈ $0.03 typical ($0.02 light / $0.05 heavy) per cost_estimate.py |

- Before we request a run, we confirmed: project prompt checked with `review_prompt.py` (Strong evidence in 10 of 11 rubric categories) and `check_submission.py` (all PASS except solo filename pattern and length warning); Run Brief is 3,969 characters (≤ 4,000); prompt follows the 8-section template.

## 10. Run Brief
The Run Brief is a separate file: `docs/RUN_BRIEF.md` in this fork.
- Characters in our Run Brief: 3,969
- What we cut to fit, and why it was safe to cut: Process reasoning, stakeholder analysis, model diagrams, and the decisions log — the agents need requirements, constraints, and acceptance checks, not rationale. Everything a model must know (Must-dos R1–R11, constraints, out-of-scope, acceptance examples) is in the brief in words.

## 11. Presentation notes (six beats; every member speaks)
| Beat | Who | One sentence we will say |
|---|---|---|
| 1. Problem, user, Must-dos (Ch 4) | Mohammad Javed | SeedVault stops seed libraries lending dead seed by computing viability from species lifespan and age, with germination evidence overriding estimates. |
| 2. Process choice and Definition of Done (Ch 2, 3) | Mohammad Javed | Incremental sprints with plan-driven documents, because requirements are stable but interface details need feedback; done means tested in the service layer. |
| 3. Context model and one more model (Ch 5) | Mohammad Javed | Only the librarian, the clock, and one JSON file cross the boundary; packet status is a derived state with time and evidence transitions. |
| 4. One architecture decision (Ch 6) | Mohammad Javed | Layered CLI/service/storage over a single script or SQLite, forced by testability (R18) and sustainability (R15). |
| 5. Three most important tests (Ch 8) | Mohammad Javed | Status boundaries at age = lifespan, lending refusal with recorded override, and germination thresholds at 70%/30% — each checked to fail when the rule is broken. |
| 6. Likely change, Run Brief, cost plan (Ch 9, 4) | Mohammad Javed | New species are one-table edits by design; the Run Brief is 3,969 characters and one generation run costs about three cents. |
