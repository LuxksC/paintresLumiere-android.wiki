# 1. Setup and Rules

[[← Overview|AI_Automated_Development]] · Next: [[2. Specs and Planning →|AI_Dev_02_Specs_And_Planning]]

## Setup: tmux + Remote Control on a VPS

```mermaid
flowchart LR
    U[Developer<br/>laptop / phone] -- Remote Control --> S
    subgraph VPS
      T[tmux session] --> S[Claude Code session]
      S --> R1[paintresLumiere-android]
      S --> R2[paintresLumiere-iOS<br/>read-only by rule]
      S --> R3[paintresLumiere-api<br/>read-only by rule]
    end
    S -- gh CLI --> GH[GitHub<br/>issues · PRs · Actions]
    S -- Trello MCP --> TR[Trello board]
    GH -- CI results --> S
```

- **VPS + `tmux`:** Claude Code ran inside a `tmux` session on a VPS, so closing the laptop or
  losing the SSH connection would not stop it. The session ran on through the night.
- **Remote Control:** the session had *remote-control* enabled, so the developer could follow it
  and send messages from another device. Several instructions were sent mid-run this way (see
  [[Execution Log|AI_Dev_04_Execution_Log]]).
- **Workspace:** `/home/lucas/PaintresLumiere` holds the three repositories side by side, so the
  agent could read the iOS code and the API while writing Android.
- **Tools available to the agent:**
  - `git`
  - the GitHub CLI (`gh`), including the
    [`gh stack`](https://github.com/LuxksC/paintresLumiere-iOS/blob/main/.claude/skills/gh-stack/SKILL.md)
    extension
  - a Trello MCP server
  - Python for scripting
- **A limit that shaped the run:** the VPS **cannot build Android**: it doesn't have the resources
  to run Gradle and the Android SDK. Every compile, test and lint check had to happen in GitHub
  Actions (see [[Strategies|AI_Dev_03_Strategies]]).

## Rules given before the run

The developer gave the following rules in plain language before going to sleep.

| # | Rule (as given) | Why |
|---|---|---|
| R1 | *"Don't make any commit to the main branch of any repository, this is forbidden."* | Nothing reaches the product without a human review |
| R2 | *"All the changes you make to the code should result in PRs stacked pointing to the main branch."* | Linear, reviewable history; every change can be reverted or reworked on its own |
| R3 | *"For now, don't make changes in the iOS and Backend code, focus your efforts on the Android project."* | Limits the blast radius to the repo that needed it most; iOS and API stay as stable references |
| R4 | *"You can use all the tokens left till the next reset."* | The cost is bounded by the current period's allowance. In the worst case the experiment wastes tokens that would otherwise go unused, never money beyond the plan |
| R5 | *"Feel free to take decisions around the project."* | The agent shouldn't block waiting for answers nobody would give before morning |

## Rules added during the run

| # | Rule | Effect |
|---|---|---|
| R6 | *"Use github cli tool if needed."* | `gh` became the single interface to issues, PRs and CI |
| R7 | Build against **mocked JSON** when the API doesn't exist yet. Group the mocks, and decode them through the **same logic** as real API responses, so the app can run on either | The `mock` build flavor ([[Strategies|AI_Dev_03_Strategies]]) |

## What each rule bought us

- **Bounded cost (R4):** no pay-per-use API key and no extra spend. The experiment's price was the
  period's leftover allowance.
- **No risk to `main` (R1/R2):** everything sits in PRs. If the whole night's work were wrong,
  closing 52 PRs would undo it.
- **Linear history (R2):** with `gh stack`, each PR targets the one below it and the bottom one
  targets `main`. Each PR's diff shows only its own ticket, and merging bottom-up keeps `main`
  linear.
- **Contained scope (R3):** iOS and API received **issues only**, no code.

> ⚠️ **These rules were instructions, not enforcement.** `main` had no branch protection during the
> run (it still has none at the time of writing), and the agent's push access was not restricted.
> The agent kept to the rules, but nothing would have stopped a push to `main`. See
> [[Lessons Learned|AI_Dev_06_Lessons_Learned]].
