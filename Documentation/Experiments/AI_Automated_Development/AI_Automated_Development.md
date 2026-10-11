# AI Automated Development: one unattended night with Claude Code

> **Date:** 2026-10-10 → 2026-10-11 (BRT, UTC−3)
> **Agent:** Claude Code (Claude Opus), one long session on a VPS
> **Scope:** Trello backlog → GitHub issues in three repos; Android app built as stacked PRs
> **Status:** finished. **52 PRs** open for human review, none merged, **0 pushes to `main`**

## Hypothesis

> *Can the project move forward meaningfully while nobody is watching, if an AI agent runs
> overnight with a small set of rules that keep it from making dangerous changes?*

The Android app was far behind iOS: the repository held little more than a template. The iOS app
and the backend already had a large part of the product delivered, and the work left for every
platform was spread over a Trello board. The bet was to use otherwise idle hours, and the token
allowance of the current billing period, to bring Android close to iOS parity, then spend human
time **reviewing** instead of **writing**.

## Outcome at a glance

| | |
|---|---|
| Issues created | **157**: 54 iOS, 50 API, 53 Android |
| Android PRs | **52 stacked PRs** (#34 → #106), CI green on all of them |
| Android code | 297 files, **+18 393 / −441** lines, 45 unit-test files, 56 mock JSON fixtures |
| Active time | ~2 h 15 min (00:24 → ~02:40 BRT) |
| Direct pushes to `main` | **0** in all repositories |
| Code changed in iOS / API | none (by rule) |

## Sections

| # | Page | What it covers |
|---|---|---|
| 1 | [[Setup and Rules|AI_Dev_01_Setup_And_Rules]] | tmux + Remote Control on a VPS; the guardrails and what each one bought |
| 2 | [[Specs and Planning|AI_Dev_02_Specs_And_Planning]] | Trello, the iOS app and the API as specs; tickets first; phases and priorities taken from what was already built |
| 3 | [[Strategies|AI_Dev_03_Strategies]] | Mocks instead of waiting for the API, CI as the only compiler, stacked PRs, the in-repo agent guide |
| 4 | [[Execution Log|AI_Dev_04_Execution_Log]] | Timeline, decisions the agent took on its own, incidents |
| 5 | [[Results|AI_Dev_05_Results]] | PRs per area and per phase, lines, tests, CI numbers, open items |
| 6 | [[Lessons Learned|AI_Dev_06_Lessons_Learned]] | What we could have done better, and the checklist for the next run |
| 7 | [[Review Strategy|AI_Dev_07_Review_Strategy]] | How to review and merge the 52-PR stack |
