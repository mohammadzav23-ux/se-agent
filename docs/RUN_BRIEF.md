# Run Brief: SeedVault — Community Seed Library Manager

## What we want
A command-line app that helps a community seed library track seed packets, know which are still alive, and lend responsibly. Seeds decay — onion seed dies in about a year, lettuce lasts six — so SeedVault computes viability from species and harvest year, refuses to lend likely-dead seed without an explicit override, and lets germination tests override estimates with evidence.

## Users
One volunteer librarian or home gardener on their own laptop, comfortable with a terminal, in short sessions: cataloguing donations, checking stock before a seed swap, lending during it. No accounts; borrowers are never named.

## Must do
1. Add a packet: variety, species, harvest year, quantity. Each addition is its own record.
2. Built-in species lifespan table (onion 1 yr … lettuce 6 yrs; unknown species default 3 yrs), editable in one place.
3. Viability status computed from age vs. lifespan: `viable`, `test-soon` (last expected year), `likely-dead`. Derived, never stored.
4. List packets sorted so action items surface: test-soon first, then viable, then likely-dead.
5. Lend packets; lending likely-dead seed is refused unless an explicit override flag is passed, and overrides are recorded.
6. Returns become brand-new records with the current year as harvest year — fresh seed never merges into old stock.
7. Record germination tests (sown/sprouted); evidence overrides estimate: ≥70% viable, <30% likely-dead, in between test-soon.
8. Collection report: counts by status, packets on loan, percentage viable; empty collection handled safely.
9. Persist everything in one local JSON file; a corrupted file produces a clear error and is never silently overwritten.
10. Reject invalid input (empty names, zero/negative/non-numeric quantity, future harvest year, sprouted > sown) with clear errors and no change to stored data.
11. Case-insensitive substring search on variety/species.

## Should do (if time allows)
- A `swap-list` command printing only viable packets as a one-page handout.
- Filtering the list by status or species.

## Constraints
- Platform / technology: Python 3.12, standard library only, `pytest` for tests. No backend, no network, no AI feature inside the app.
- Data: one human-readable JSON file in the working folder; no personal information anywhere — loans record dates and quantities only.
- Cost: generation run in the few-cents range on the course model; the app costs nothing to run.
- Accessibility/privacy: plain-text output, meaning never by color alone; no credentials or external services.

## Out of scope (so nobody builds it by accident)
Borrower accounts or names, fines and due dates, barcode/QR labels, online catalogue, notifications, graphical or web interface, cloud sync, deployment, botanical advice beyond the lifespan table.

## Quality expectations
Layered design: model, service (all rules; no printing, no file access), storage (JSON only), CLI (parsing/formatting only). Logic unit-testable without CLI or filesystem; current year passed in so tests are deterministic. Atomic saves.

## Acceptance criteria
- Tomato harvested 2022, listed in 2026 → `test-soon`; harvested 2021 → `likely-dead`; onion harvested 2025 → `test-soon`.
- Lending likely-dead seed without override → error, quantity unchanged; with override → loan recorded as override.
- Germination test 9/10 on a likely-dead packet → 90.0%, status becomes `viable`; 2/10 on a young packet → `likely-dead`.
- Return in 2026 creates a new 2026 record; the old record is unchanged.
- Quantity `0`, quantity `two`, harvest year `2030`, 11 sprouted of 10 sown → each errors, nothing changes.
- Data survives between runs; corrupted data file → clear error, no crash, file untouched.

## Open questions
- More species in the lifespan table, or is a documented default plus easy editing enough for v1?
- Is a printed swap-list worth more to a real seed library than status filtering?
