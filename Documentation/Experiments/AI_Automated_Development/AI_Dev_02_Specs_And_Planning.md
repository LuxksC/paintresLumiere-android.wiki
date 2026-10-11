# 2. Specs and Planning

[[← 1. Setup and Rules|AI_Dev_01_Setup_And_Rules]] · [[Overview|AI_Automated_Development]] · Next: [[3. Strategies →|AI_Dev_03_Strategies]]

## Sources the agent worked from

There was no formal spec document. The agent built its understanding from these sources, in order
of authority:

1. **The Trello board "Paintres Lumière":**
   - 135 cards in the *Backlog* column, labeled `[iOS]`, `[Backend]` or `[Android]`.
   - Each card has a description, acceptance criteria, a **phase** and a **priority**, and
     references other cards by number (`#207`).
   - The *Done* columns show what iOS and the backend had already shipped.
2. **The iOS app:** the reference implementation. The main parity spec came from:
   - its code
   - its `.specs/features/*/spec.md` documents
   - its architecture decisions: AD-005 (tolerate unknown enum values), AD-006 (DI fails loudly)
     and AD-007 (PT-BR as the base language)
3. **The API (`paintresLumiere-api`):** real endpoints and payloads for what already existed
   (auth, catalog, profile, admin products). Where an endpoint didn't exist yet, the agent
   proposed the contract as a mock (see [[Strategies|AI_Dev_03_Strategies]]).
4. **The GitHub issues it created first** (below). Once written, they became the spec for each
   PR.

## Tickets first: a lightweight spec-driven flow

Before writing any Android code, the agent turned the backlog into GitHub issues.

### Migrating Trello → GitHub (iOS and API)

- **Deterministic script, not the model.** A Python script read the Trello export and created the
  issues with `gh`. It used no model tokens per card.
- **Resumable.** A `done` file let the script continue after a failure, with retry and back-off
  on API errors.
- **Traceable.** Every issue carries a `trello` label and a footer linking back to its card.
- **No false links.** A second pass rewrote card references like `#207` as `PL-207`, so GitHub
  wouldn't autolink them to unrelated issues in the same repo. Where a reference matched a migrated
  card, the pass added a link to its issue.

Result: **54 issues in iOS** and **50 in API**, created in six minutes (00:40–00:46 BRT).

### Phases and priorities taken from what was already built

The Trello board was already planned in **phases**, and each card had a **priority**. Those
phases describe the *state of the product*. The early ones finish what is half-built; the later
ones depend on features that don't exist yet.

| Milestone | Meaning on the board |
|---|---|
| Fase 0 – Housekeeping | Groundwork that everything else needs |
| Fase 1 – Finish What Is Half-Built | Features already started or delivered on one platform |
| Fase 2 – Catalog Polish | Catalog, categories, admin: the backend already serves most of it |
| Fase 3 – Purchase Flow | Cart, checkout, orders: new backend work needed |
| Fase 4 – Payments (Asaas) | Payment methods via Asaas |
| Fase 5 – Hygiene and Long Tail | Tests, environments, telemetry, nice-to-haves |

The idea was to **keep the board's plan instead of inventing a new one**:

- **Migrated cards kept their values.** Each iOS and API issue got its card's phase as a
  **milestone** and its priority as a **label** (`P0` critical … `P3` low). The same six
  milestones and four labels were created in all three repos.
- **Android tickets were placed by what already exists elsewhere.** Android tickets were aligned with
  the phase and priority of their iOS counterparts, adjusted for what the backend already serves:
  - **Already built on iOS and backed by a live API** (login, catalog, product detail, profile):
    early phases (0–1), mostly `P0`/`P1`.
  - **Built on iOS but waiting for backend endpoints** (cart, orders, payments): the same later
    phase as the backend card it depends on (3–4), so Android never gets ahead of its contract.
  - **Android-only groundwork** (CI, architecture, design system, network layer): Fase 0, since
    nothing else can start without it.
- **The build order mostly followed the plan.** The stack starts with all of Fase 0 and Fase 1.
  After that, phases were interleaved where one feature needed another: the cart (Fase 3) came
  before admin (Fase 2), because the product-detail buttons needed it. The mock data source
  unblocked the phases whose API doesn't exist yet.

As a result, **one milestone view per repo shows how far each platform has progressed in the same
phase**. For example, the progress of *Fase 3 – Purchase Flow* can be compared directly across
iOS, API and Android.

Android ticket distribution:

| Phase | Tickets | P0 | P1 | P2 | P3 |
|---|---:|---:|---:|---:|---:|
| Fase 0 – Housekeeping | 12 (10 + #82, #105) | 5 | 7 | – | – |
| Fase 1 – Finish What Is Half-Built | 12 | 5 | 4 | 3 | – |
| Fase 2 – Catalog Polish | 12 | – | 6 | 5 | 1 |
| Fase 3 – Purchase Flow | 7 | 5 | 2 | – | – |
| Fase 4 – Payments (Asaas) | 5 | 2 | 3 | – | – |
| Fase 5 – Hygiene and Long Tail | 5 | – | – | 3 | 2 |
| **Total** | **53** | **17** | **22** | **11** | **3** |

### The Android parity tickets

Each Android ticket (in PT-BR, like the rest of the board):

- describes what iOS does and how it should look on Android
- lists acceptance criteria
- links to the iOS and API issues it mirrors or depends on

### One ticket → one branch → one PR

- **Branch:** `GH-{issue}/{type}/claude/{description}`
- **Commit subject:** `GH-{n} {type}: …` (English)
- **PR description:** PT-BR, ending with `Closes #N`, so merging the PR closes the ticket

The issues served as the spec. Each PR can be checked against one ticket, and progress shows up in
GitHub without anyone updating Trello by hand.
