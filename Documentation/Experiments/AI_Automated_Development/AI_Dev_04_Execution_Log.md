# 4. Execution Log

[[← 3. Strategies|AI_Dev_03_Strategies]] · [[Overview|AI_Automated_Development]] · Next: [[5. Results →|AI_Dev_05_Results]]

## Timeline

All times are BRT (UTC−3), taken from the session log, git and GitHub timestamps.

| Time | What happened |
|---|---|
| 2026-10-11 00:24 | Session starts. Agent checks access to Trello and the three repos |
| ~00:30 | Discussion: are GitHub issues cheaper than Trello for tracking progress? Answer: yes. Status lives next to code, `Closes #N` updates it automatically, and `gh` reads it cheaply |
| 00:40–00:46 | **Migration:** 54 issues in iOS and 50 in API, created by script with milestones, labels and back-links to Trello |
| ~00:46 | **Android tickets:** 51 parity issues written from the iOS analysis |
| 00:45 | First Android commit (CI workflow, GH-1) |
| 00:48 | First stacked PR (#34) and first CI run |
| mid-run | Developer suggests Sonnet for the ticket work and Opus for code. Not needed: the migration was a deterministic script, so it used no model tokens per card |
| mid-run | Developer asks for a **mock data source** → issue #82 and PR #83, inserted mid-stack |
| 01:22–02:16 | CI failures on the cart, admin and checkout-test layers (see Incidents); fixed in place and rebased up the stack |
| 02:28 | Last commit (GH-105, redact sensitive logs) |
| ~02:40 | Stack complete: 52 PRs. Agent finishes the CI checks and goes idle |
| 08:00–11:20 | Developer back: asks for a summary and a review strategy, then this wiki |

> **Observation:** the active work took about **2 h 15 min**, not the whole night. Once the
> backlog in scope was done, the agent stopped. The rest of the night's capacity went unused (see
> [[Lessons Learned|AI_Dev_06_Lessons_Learned]]).

## Decisions the agent made on its own

Under rule R5 (*"feel free to take decisions"*), the agent decided the following without asking.
They are the first things a reviewer should agree or disagree with.

| Decision | Rationale |
|---|---|
| Stack: Kotlin 2.0, Compose + Material 3, Hilt (KSP), type-safe Navigation Compose, Retrofit + OkHttp + kotlinx.serialization, Coil | Current mainstream Android stack; maps 1:1 onto the iOS architecture |
| MVVM, NavHost as coordinator, `Route`/`Screen` split | Mirrors iOS coordinators and keeps screens previewable and testable |
| JWT stored with AES-GCM via the Android Keystore | No plain-text tokens at rest |
| Enums that tolerate unknown values (`UNKNOWN` fallback) | Port of iOS AD-005: one new backend category must not break a list |
| Exact `BigDecimal` encoding for money | Encoding was dropping trailing zeros (`19.90` → `19.9`), found by a test and fixed |
| Flavors `live`/`mock` × build types `debug`/`staging`/`release` | Run without a backend; separate environments |
| Feature flags for unfinished dependencies | Ship the code without shipping a broken button |
| **Not** implementing Sign in with Apple (#57) | Blocked on a backend route and Apple developer configuration |
| Launcher icon and splash generated from the iOS assets | Same brand on both platforms |
| Ticket migration by script, not by model | Deterministic, resumable, and uses no model tokens per card |
| Card references rewritten as `PL-NNN` | Avoid false autolinks to unrelated issues |
| Two tickets opened on its own: #82 (mocks) and #105 (debug logs) | The work had no ticket; each PR must close one |
| Sensitive data redacted from debug network logs (#105) | Found while reviewing its own logging interceptor |
| CPF/CNPJ sent as digits only; deep-link format for password reset; pagination order | Open questions, listed in the PR descriptions for the reviewer |

## Incidents and how they were handled

Mistakes the agent made or ran into during the night. None of them reached `main`.

| Incident | Impact | Handling |
|---|---|---|
| `git commit -a` swept the developer's **uncommitted `.gitignore` edit** into a commit (GH-40) | A change that wasn't the agent's was about to be published | Split out with `reset --soft`, stashed around every later rebase, verified that no commit contains it. Local files moved to `.git/info/exclude`. Saved as a rule: *never `commit -a`* |
| Accidental `git rm --cached -r .idea` | Would have untracked IDE files | Reverted with `git reset` before committing |
| A shell command (`cat >` heredoc) waited on stdin and hung | Lost minutes | Task stopped; file rewritten with the editor tool |
| PR descriptions cited **guessed iOS issue numbers** | 20 PR descriptions linked the wrong issues | Corrected from the real migration map |
| ViewModels in tests were built before the test dispatcher was set | Flaky/failing unit tests in CI | `by lazy` construction plus `UnconfinedTestDispatcher` |
| A `/*` inside a KDoc comment | Compile error | Fixed in its layer |
| A checkout test asserted something weak | A passing test that proved little | Rewritten to assert real state |
| Rebases cancelled in-flight CI runs | Some PRs showed no completed check | Re-ran the cancelled runs |

Most of these are the kind of error a second reviewer catches quickly; see
[[Lessons Learned|AI_Dev_06_Lessons_Learned]].
