# 5. Results

[[← 4. Execution Log|AI_Dev_04_Execution_Log]] · [[Overview|AI_Automated_Development]] · Next: [[6. Lessons Learned →|AI_Dev_06_Lessons_Learned]]

## Per repository

| | iOS | API | Android |
|---|---|---|---|
| Issues created | 54 | 50 | 53 (51 parity + #82 + #105) |
| Code changes | none | none | 52 stacked PRs, #34 → #106 |
| Commits | – | – | 56 |
| Diff vs `main` | – | – | 297 files, **+18 393 / −441** lines |
| Unit test files | – | – | 45 |
| Mock JSON fixtures | – | – | 56 |
| Direct pushes to `main` | 0 | 0 | 0 |

**Trello** was only read. Nothing on the board was changed.

## Android PRs per area of the project

| Area | PRs | Lines (+/−) | Pull requests |
|---|---:|---:|---|
| Foundation & app shell: CI, architecture, design system, l10n, network, session, models, toasts, root navigation, splash, tabs | **13** | +3 450 / −479 | #34, #35, #37, #39, #41, #58, #59, #60, #61, #62, #63, #64, #68 |
| Auth: login, sign-up, forgot password, Google sign-in, password reset | **5** | +1 963 / −28 | #65, #66, #67, #74, #96 |
| Catalog: home, product detail, variant tests, categories, category list, search, pagination | **7** | +2 380 / −24 | #69, #70, #71, #84, #85, #86, #103 |
| Profile: profile, real user data, edit, notifications/security/help | **4** | +1 564 / −35 | #72, #73, #95, #97 |
| Cart & checkout: local cart, cart screen, buy/add buttons, checkout, API-backed cart | **5** | +2 016 / −43 | #75, #76, #77, #89, #102 |
| Orders: orders tab, order detail with tracking timeline | **2** | +1 472 / −8 | #87, #88 |
| Payments (Asaas): method selection, pix, carnê, card, pending payment | **5** | +2 137 / −14 | #90, #91, #92, #93, #94 |
| Admin: user role, admin tab, product list, create/edit/delete, stock & images | **5** | +2 127 / −17 | #78, #79, #80, #81, #98 |
| Infra & quality: mock data source, environments, auth tests, cart/checkout tests, telemetry, log redaction | **6** | +1 506 / −15 | #83, #99, #100, #101, #104, #106 |
| **Total** | **52** | **+18 615 / −648** | |

> The per-PR line counts add up to more than the stack's net diff vs `main`
> (+18 393 / −441). Later PRs rewrote some lines that earlier PRs had added.

```mermaid
pie showData title Android PRs per area
    "Foundation & app shell" : 13
    "Catalog" : 7
    "Infra & quality" : 6
    "Auth" : 5
    "Cart & checkout" : 5
    "Payments" : 5
    "Admin" : 5
    "Profile" : 4
    "Orders" : 2
```

## Android PRs per phase (milestone)

| Milestone | Tickets | PRs | Not done |
|---|---:|---:|---|
| Fase 0 – Housekeeping | 12 | 12 | – |
| Fase 1 – Finish What Is Half-Built | 12 | 12 | – |
| Fase 2 – Catalog Polish | 12 | 12 | – |
| Fase 3 – Purchase Flow | 7 | 7 | – |
| Fase 4 – Payments (Asaas) | 5 | 5 | – |
| Fase 5 – Hygiene and Long Tail | 5 | 4 | #57 Sign in with Apple (blocked) |
| **Total** | **53** | **52** | **1** |

By priority, every `P0` and `P1` ticket has a PR. The only ticket left is `P3` (#57).

## Largest PRs

The biggest PRs are where review time should go first:

| PR | Ticket | +lines |
|---|---|---:|
| #81 | Admin: create, edit and delete product | 1 146 |
| #83 | Mock data source | 1 045 |
| #87 | Orders tab | 930 |
| #90 | Payment method selection | 814 |
| #66 | Sign-up screen | 661 |
| #76 | Cart screen | 659 |

Part of #83 and #87 is mock JSON rather than Kotlin.

## CI

| | Runs |
|---|---:|
| Succeeded | 54 |
| Failed | 13 (cart, admin and checkout-test layers, 01:22–02:16 BRT) |
| Cancelled (superseded by a newer push) | 26 |
| **Total** | **93** |

At hand-off, **every PR in the stack had a green check**.

## Open items that need a human

- [ ] Review and merge the stack ([[Review Strategy|AI_Dev_07_Review_Strategy]])
- [ ] Google OAuth web client ID
- [ ] Support contacts and privacy-policy URL (`support.xml`)
- [ ] Card tokenization approach with Asaas
- [ ] Backend endpoints matching the mock contracts: cart, orders, payments, categories, password reset, `PUT /profile`, `/profile/password`, stock `PATCH`
- [ ] Sign in with Apple (#57): backend route and Apple configuration
- [ ] First run on a real device (nothing has been run on a device yet)
