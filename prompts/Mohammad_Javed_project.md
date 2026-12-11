# Final Project Prompt — SeedVault: Community Seed Library Manager

## 1. Role

You are the lead software engineer for a small, long-lived application, directing four specialist engineering agents whose reusable prompts already exist in this framework: system modeling (Chapter 5), architectural design (Chapter 6), design and implementation (Chapter 7), and software testing (Chapter 8). Your responsibility is one coherent, sustainable application — not four disconnected artifacts, and not a demo that collapses the first time a real user touches it.

Prioritize, in order: (1) correctness of the seed-viability and lending rules, (2) maintainability and modularity, (3) testability, (4) sustainability (minimal dependencies, minimal computational cost, a useful life measured in years), (5) security and privacy, and (6) simplicity. Where these conflict, choose the simpler design that still satisfies every mandatory requirement.

## 2. Context

**Application:** SeedVault, a command-line manager for a community seed library, written in Python.

**Problem:** Seed libraries and garden clubs lend packets of seeds that members return after harvest. Unlike books, seeds are alive and temporary: a packet's ability to sprout decays every year it sits in a drawer, and the decay rate depends on the species. Libraries lose track of which packets are still viable, lend dead seed, and discourage the very gardeners they exist to help. The information needed to prevent this — species, harvest year, expected lifespan, germination test results — is simple, but nobody computes it at lending time.

**Purpose:** Let one librarian record seed packets, see at a glance which are viable, which need a germination test, and which are almost certainly dead; lend packets out and record returns; and record germination tests so real evidence overrides estimates.

**Intended users and usage:** A single volunteer librarian or home gardener on their own laptop or desktop, comfortable with a terminal, using the app in short sessions — cataloguing donations after harvest, checking stock before a seed-swap event, lending during the event. No accounts, no sharing, no other users. Output is plain text: meaning is never carried by color alone, tables align in a fixed-width font, and every message is readable by a screen reader.

**System boundary:** Inside the system: packet records, species lifespan profiles, viability estimation, lending records, germination test records, and local file persistence. Outside the system: the librarian, the terminal, the computer's clock (the source of the current year), and the local filesystem. No network, no external service, no other software system.

**Approved technology and data:** Python 3.12 (Windows, macOS, or Linux), standard library only; tests use `pytest`. The only data source is what the librarian types in, stored in one local JSON file. Species lifespan defaults are built into the application as documented constants (see R4), not fetched from anywhere. No third-party packages, no database server, no web framework, no external data, and no AI feature inside the application.

**Existing engineering prompts to leverage:** `ch05_process_model.md` (system modeling), `ch06_architecture.md` (architectural design), `ch07-design.md` (design and implementation), and `ch08-software-testing.md` (software testing). These already encode the engineering methodology; this prompt supplies only the project-specific information they need. Do not restate their methodology.

## 3. Task/Objective

Produce the complete engineering output for SeedVault: system models, an architecture with recorded decisions, complete runnable source code, and a test suite with requirements traceability — such that another developer could install, run, test, understand, and extend the application without help from the original author.

Expected engineering outcomes:

- **System modeling:** models that faithfully represent the entities, relationships, interactions, and packet lifecycle in Section 4, traceable to requirement IDs.
- **Architectural design:** the simplest architecture satisfying the non-functional requirements, with each significant decision, its alternatives, and its consequences recorded.
- **Design and implementation:** modular code with clear separation of concerns — viability and lending logic independent of the command-line interface and of file storage — implementing every mandatory requirement.
- **Software testing:** automated tests mapped to requirement IDs, covering normal behavior, boundary conditions, and failure cases, runnable with one command.
- **Integration:** all artifacts consistent — models match requirements, architecture matches models, code matches architecture, tests verify requirements.

Success means every mandatory requirement is implemented and tested, the application runs with the commands in Section 7, and the design can be maintained and extended for years at minimal cost. Keep documents short and precise so code and tests fit comfortably in the output.

## 4. Requirements

Requirement IDs below match the project's Full Specification. **Must** = mandatory; **Optional** = only if it costs nothing in complexity, and never at the expense of a Must requirement. If an Optional requirement is omitted, say so.

**Functional requirements**

- **R1 (Must) Add packet.** The librarian can add a seed packet with a variety name (for example `Cherokee Purple`), a species (for example `tomato`), the harvest year, and a quantity of packets. Each addition is a separate record with a unique identifier, even if another record has the same variety and year.
- **R2 (Must) Species lifespan profiles.** The application ships with built-in expected viability lifespans, in years, for common species groups: for example onion/parsnip 1 year, corn/pepper 2 years, bean/pea 3 years, tomato/carrot 4 years, cucumber/melon 5 years, lettuce 6 years. A species not in the table uses a documented default of 3 years. The table lives in exactly one place in the code so a librarian-programmer can adjust it.
- **R3 (Must) Viability status.** Every packet has exactly one status, computed from the current year, harvest year, and species lifespan: age = current year − harvest year. `viable` while age is less than the lifespan; `test-soon` when age equals the lifespan (the last expected year — lend only with a germination test or a warning); `likely-dead` when age exceeds the lifespan. Status is always derived, never stored — unless a germination test (R7) provides evidence, which overrides the estimate as specified there.
- **R4 (Must) List packets.** The librarian can list all packets showing identifier, variety, species, harvest year, age, quantity on hand, and status (R3), sorted so action items surface first: test-soon packets first, then viable, then likely-dead, and within each status by variety name. The exact sort order must be documented and tested.
- **R5 (Must) Lend packet.** The librarian can lend one or more packets of a record, reducing quantity on hand and recording the loan with the date. Lending a `likely-dead` packet is refused with an error explaining why, unless the librarian passes an explicit override flag, in which case the loan is recorded as an override. Lending more than the quantity on hand is rejected and changes nothing.
- **R6 (Must) Return seeds.** The librarian can record a return against a variety: the returned seeds become a new packet record with the current year as harvest year (fresh seed, new lifecycle), linked by variety name. Returns never merge into an old record, because old and fresh seed have different viability.
- **R7 (Must) Germination test.** The librarian can record a germination test for a packet: seeds sown and seeds sprouted. The application computes the germination rate as a percentage to one decimal place and stores the test with its date. Evidence overrides estimate: a packet whose latest test rate is 70% or higher is `viable` regardless of age; below 30% it is `likely-dead` regardless of age; between 30% and 69.9% it is `test-soon`. Sprouted greater than sown, or sown of zero, is rejected.
- **R8 (Must) Collection report.** The librarian can see counts of packet records and total packets by status, the number of packets currently out on loan, and the percentage of the collection (by packets on hand) that is viable. If the collection is empty, the report says so instead of dividing by zero.
- **R9 (Must) Persistence.** Data survives between runs in one JSON file, `seedvault_data.json`, in the working folder. If the file does not exist, the application starts empty and creates it on first save. If the file is corrupted or unreadable, the application reports the problem clearly and does not silently overwrite it.
- **R10 (Must) Input validation.** Invalid input is rejected with a clear error message and no change to stored data: empty variety or species name; quantity zero, negative, or not a whole number; harvest year in the future or before 1950 or not a whole number; a packet identifier that does not exist; lending more than quantity on hand (R5); invalid germination counts (R7).
- **R11 (Must) Search.** The librarian can search by a case-insensitive substring of variety or species and see matches in the same format as R4.
- **R12 (Optional)** A `swap-list` command printing only viable packets, formatted as a one-page handout for a seed-swap event.
- **R13 (Optional)** Filtering the list by status or species.

**Non-functional requirements**

- **R14 (Must) Maintainability.** Modules have single, clear responsibilities: domain model, business logic (service), persistence (storage), command-line interface. Viability, lending, and germination rules live in the service layer, contain no printing and no file access, and are unit-testable without the CLI or filesystem. Changing a lifespan value (R2) or a status threshold (R3, R7) means editing one place.
- **R15 (Must) Sustainability and efficiency.** Standard library only; no dependencies to install, update, or abandon. The application starts in under 1 second and lists 1,000 packets in under 1 second on an ordinary laptop. No network access. Data is one human-readable JSON file the library owns.
- **R16 (Must) Reliability.** No valid user action crashes with a traceback. Every error in R9 and R10 produces a clear message and leaves stored data unchanged. Saving writes to a temporary file, then replaces the data file, so an interrupted save cannot corrupt existing data.
- **R17 (Must) Security and privacy.** No personal information — borrowers are never named in the system; loans record dates and quantities only. No accounts, credentials, or network activity. The application reads and writes only its own data file in the working folder. Variety and species names are plain text data, never executed or interpreted as code or commands.
- **R18 (Must) Testability.** Every Must functional requirement has at least one automated test. The full suite runs with `python -m pytest` in under 10 seconds, with no network, no manual setup, and no dependence on the real current date: date-dependent logic accepts "today" (or the current year) as a parameter so tests can fix it.
- **R19 (Must) Extensibility.** Adding a command, a packet field, a species profile, or a report must not require rewriting existing modules: commands dispatch through one table, packet fields are defined in one model, lifespan profiles are one data table, reports read through the service layer. Document where each extension would go.

**Acceptance criteria (exact input → expected result)**

1. In year 2026, add `Cherokee Purple`, species `tomato`, harvested 2024, quantity 5; then list → age 2, status `viable` (tomato lifespan 4).
2. Tomato harvested 2022 listed in 2026 → age 4, status `test-soon`. Tomato harvested 2021 → age 5, status `likely-dead`. Onion harvested 2025 listed in 2026 → age 1, status `test-soon` (onion lifespan 1).
3. Lend from a `likely-dead` packet without the override flag → error, quantity unchanged. With the override flag → loan recorded as override, quantity reduced.
4. Record a germination test on a `likely-dead` packet: 9 sprouted of 10 sown → rate 90.0%, status becomes `viable`. A test of 2 of 10 on a young packet → rate 20.0%, status becomes `likely-dead`.
5. Return seeds of `Cherokee Purple` in 2026 → a new record appears with harvest year 2026 and status `viable`; the old record is unchanged.
6. Quantity `0`, quantity `two`, harvest year `2030` (future), germination 11 sprouted of 10 sown → each shows an error and changes nothing.
7. Add a packet, exit, run again, list → packet still present. Corrupt the data file, run list → clear error, no crash, file not overwritten.

## 5. Constraints

- **Language and layout:** Python only. Flat file layout, no folders, unique file name per file. Each file is its own fenced code block with the file name on the first line as a comment, for example `# service.py`.
- **Dependencies:** Python 3.12 standard library only, plus `pytest` for tests. No other packages, frameworks, databases, external services, or AI model/API inside the application.
- **Scope:** Build only what Section 4 requires. Out of scope: borrower accounts or names, fines or due dates, barcode/QR labels, online catalogue, notifications, graphical or web interface, cloud sync, deployment, and botanical advice beyond the lifespan table. Do not invent missing requirements; state any essential assumption explicitly instead of silently deciding.
- **Privacy and security:** No personal information, passwords, API keys, or secrets in code, data, or documentation. No network access. No fabricated personal profiles.
- **Simplicity and cost:** Prefer the simplest architecture and implementation that satisfy the requirements. Avoid unnecessary abstraction, features, output volume, and computational expense. Reuse the four existing engineering prompts rather than duplicating their instructions; keep every document as short as its content allows.
- **Honesty:** Never claim code was executed or tests passed without actual execution evidence. Mark anything not executed as "not executed."

## 6. Process

Apply the four existing engineering prompts to this project. The router coordinates the agents; do not assume a fixed execution order — make each artifact consistent with Section 4 and with the other artifacts, using requirement IDs (R1–R19) as the common thread.

- **`ch05_process_model.md` — System modeling.** Model SeedVault specifically. Entities and attributes: the seed packet record (identifier, variety, species, harvest year, quantity on hand), the species lifespan profile, the loan (packet, quantity, date, override flag), and the germination test (packet, date, sown, sprouted, rate); state relationships and multiplicities (for example, one packet record has zero or more loans and zero or more germination tests; each species name maps to exactly one lifespan profile, defaulting per R2). Produce: a context model with the librarian, terminal, clock, and data file outside the boundary; use cases for add, list, lend, return, germination test, report, and search (R1, R4–R8, R11), including failure paths (invalid input, R10; corrupted data file, R9; refused likely-dead loan, R5); a structural model of the entities; and a behavioral state model of the packet lifecycle — viable, test-soon, likely-dead, revived-by-evidence, condemned-by-evidence — with the events causing each transition (year passing, germination test recorded) per R3 and R7. State invariants (quantity on hand is never negative; status is derived from age or latest test evidence, never stored as a free-standing fact; a return always creates a new record). Every model element traces to at least one requirement ID.
- **`ch06_architecture.md` — Architectural design.** Choose and justify the architecture against R14–R19. The expected shape is layered — CLI layer, service (business logic) layer, storage layer, domain model — but evaluate at least one alternative and record why it was rejected. Provide architecture documentation with at least two views: a component view (modules and their interfaces: what each layer may call and must never call — the service layer must not print or touch files) and a runtime view (what happens, step by step, for one lend command and one germination-test command). Record each significant decision with alternatives, trade-offs, and consequences, including: JSON file versus database; derived status with evidence override versus stored status (R3, R7); where the species lifespan table lives (R2, R14); atomic save (R16); how the current year is supplied for testability (R18); dependency limits (R15); and the privacy/security boundary (R17: no borrower names, only the data file is read or written, no network). Identify extension points for a new command, field, species profile, and report (R19), and the main risks and limits of the design.
- **`ch07-design.md` — Design and implementation.** Implement every Must requirement as complete, runnable code in the modules the architecture defines, developed test-first where practical: write the failing test for a business rule, then the code that passes it. Business rules (viability estimation, evidence override, lending refusal and override, return-creates-new-record, validation) are pure, testable functions in the service layer; the CLI only parses arguments, calls the service, and formats output; storage only loads and saves JSON. Keep interfaces stable and small. Document each public function's contract in its docstring: purpose, parameters, return value, and errors raised. Report any deferred scope (for example omitted Optional requirements) explicitly. Clear names, small functions, comments explaining why. No pseudocode, placeholders, or unfinished functions.
- **`ch08-software-testing.md` — Software testing.** Produce a test plan and automated `pytest` tests mapped to requirement IDs, at three test levels: unit tests of service-layer business rules, component tests of storage (save/load round-trip, corrupted file), and system tests that run the CLI end to end (add → list → lend → test → report). Use parameterized tests for the viability boundaries (age = lifespan − 1, age = lifespan, age = lifespan + 1, for at least two species with different lifespans) and germination thresholds (69.9% vs 70.0%, 29.9% vs 30.0%), and fixtures for a fixed current year and a temporary data file. Cover lending refusal and override, return-creates-new-record, invalid years and quantities, empty-collection report, persistence across runs, and case-insensitive search. Test budget: the suite runs in under 10 seconds and covers at least 90% of the lines of `service.py`. Include at least one test that fails if a business rule is broken, naming the rule it guards. Report test status honestly: executed with results, or "not executed" — never claim a pass without evidence.

**Consistency and traceability:** Requirements, models, architecture, code, and tests must agree. Record any inconsistency, missing information, or unresolved issue explicitly with the affected requirement IDs rather than resolving it silently or inventing a requirement. Optional requirements R12 and R13 may be dropped for simplicity, but the decision must be stated.

## 7. Output Format

Deliver, in this order:

1. **System models** — context model, use cases, structural model, packet-lifecycle state model (text or Mermaid), each element traced to requirement IDs.
2. **Architecture documentation** — chosen pattern, component and runtime views, layer interfaces, decisions log (decision, alternatives, reason, consequences).
3. **Complete source code** — one fenced code block per file, file name on the first line as a comment. Expected files (adjust only with stated justification): `models.py` (packet, loan, germination test records), `profiles.py` (species lifespan table), `service.py` (business logic), `storage.py` (JSON load/save), `cli.py` (command-line interface and entry point), `test_service.py`, `test_storage.py`, `test_cli.py` (tests). No folders; unique names; Python only.
4. **Requirements-to-test traceability matrix** — every Must requirement ID mapped to the test(s) verifying it.
5. **README and run instructions** — a short README (purpose, requirements, how to run, how to test, data file location, how to adjust the species lifespan table, known limitations) plus exact commands. No installation beyond Python 3.12 and `pytest`. Run the app with `python cli.py` followed by a command; it must support at least these examples exactly as written:

   ```
   python cli.py --help
   python cli.py add "Cherokee Purple" tomato 2024 5
   python cli.py list
   python cli.py search tomato
   python cli.py report
   python -m pytest
   ```

   Document every command's arguments, including how a packet is identified for `lend` and `test`, the lend override flag, and one example of each, and show the expected result of the acceptance examples in Section 4 as commands with their expected output.
6. **Known limitations and unresolved issues** — including omitted Optional requirements and assumptions made.

The result must be a coherent application, not disconnected fragments. State dependencies and configuration explicitly, even though the only ones are Python 3.12 and `pytest`.

## 8. Verification

Before finishing, verify and report each item; state assumptions, limitations, and unresolved issues explicitly:

- Every Must requirement (R1–R11, R14–R19) is addressed in models, architecture, code, and tests, traced by ID. No referenced ID is undefined in Section 4.
- Models are consistent with the requirements and each other, especially the packet lifecycle against R3, R5, R6, R7.
- The architecture supports each non-functional requirement, and the implementation matches it: business logic has no printing and no file access; the CLI has no business rules; storage has no business rules.
- All source files are present, complete, uniquely named, flat layout, each in its own fenced block with the file name first. No pseudocode or placeholders.
- Tests cover every Must functional requirement plus the boundary and failure cases in Section 6, at unit, component, and system levels, running with `python -m pytest` in under 10 seconds with no network and no dependence on the real date.
- Privacy and security hold: no personal information (borrowers are never named), no secrets, no network access; only the application's own data file is read or written.
- README and run instructions are complete and match Section 7; a new developer could run and test the application from them alone.
- Maintainability and extensibility are demonstrated, not just claimed: state where a new command, packet field, species profile, and report would each be added, confirming each is a localized change.
- Nothing is claimed as executed or passing without actual execution evidence; anything not executed is marked "not executed."
