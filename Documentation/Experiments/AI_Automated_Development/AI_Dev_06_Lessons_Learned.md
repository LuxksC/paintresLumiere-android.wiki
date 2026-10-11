# 6. Lessons Learned

[[← 5. Results|AI_Dev_05_Results]] · [[Overview|AI_Automated_Development]] · Next: [[7. Review Strategy →|AI_Dev_07_Review_Strategy]]

## What worked

- **Writing the tickets before the code:** every PR maps to one ticket and can be judged against
  it.
- **Keeping Trello's phases and priorities:** the build order followed a plan the team had
  already agreed, and the three repos share milestones.
- **Mocks:** the backend schedule never blocked the app, and the mocks double as contract
  proposals.
- **CI from the first PR:** the agent could not compile locally, so CI caught every build, test
  and lint problem before the morning.
- **Stacked PRs:** each change is small, isolated and revertible, and the stack keeps the history
  linear.
- **Scripts for mechanical work:** the migration of 104 cards took six minutes and used no model
  tokens per card.

## What we could have done better

### Enforce the rules instead of only stating them

`main` had no branch protection, so rule R1 depended on the model behaving. Before the next run:

- **Protect `main` in every repo:** PRs required, the CI check must pass, no force pushes, and no
  bypass for admins.
- **Deny pushes to `main` in Claude Code's permission settings**, with deny rules in
  `.claude/settings.json` (for example, `Bash(git push origin main*)`).
- **Add a git `pre-push` hook or a Claude Code `PreToolUse` hook** that rejects pushes to
  `main`/`master`. The `git-guardrails-claude-code` skill (below) sets up these hooks.
- **Give the agent a token scoped to the target repo.** A fine-grained PAT can be limited to the
  Android repo plus read-only access to iOS and API, which turns R3 from a rule into a permission.

Then each rule has a second guard behind it.

### A stronger spec-driven process

Writing the tickets first worked, but the specs were drafted by the same agent that implemented
them, minutes before implementing them, and no human approved them first.

- **Use proven skills for this workflow.** Matt Pocock's
  [`mattpocock/skills`](https://github.com/mattpocock/skills) repo describes itself as *"skills for
  real engineers, not vibe coding"*. You install it in Claude Code with
  `claude plugin install mattpocock-skills@claude-plugins-official`. Its skills chain into the
  spec-driven pipeline we improvised:

  | Step | Skill | What it does | What we did instead |
  |---|---|---|---|
  | Sharpen the plan | `grill-me` / `grill-with-docs` | Interviews you about the plan or design until the open questions are answered. `grill-with-docs` also writes ADRs and a glossary along the way | The agent made the decisions alone (R5) and wrote them into PR descriptions |
  | Write the spec | `to-spec` | Turns the discussion into a spec and publishes it to the issue tracker | No spec document; the Trello cards and the iOS code served as one |
  | Split into tickets | `to-tickets` | Breaks the spec into *tracer-bullet* tickets, each declaring which tickets block it, with native blocking links on a real tracker | A Python script plus hand-written parity tickets; dependencies only as text |
  | Build | `implement-spec`, `tdd` | Implements the tickets, test-first (red-green-refactor) | Tests written with or after the code, some in separate test tickets (#19, #54, #55) |
  | Review | `code-review` | Reviews a branch on two axes in parallel subagents: **Standards** (does it follow the repo's coding standards?) and **Spec** (does it do what the issue asked?) | Self-review by the same session |
  | Open the PR | `pr` | Writes the PR body | Hand-written PT-BR template |
  | Guardrails | `git-guardrails-claude-code` | Installs Claude Code hooks that block dangerous git commands (push, `reset --hard`, `clean`, `branch -D`…) | Instructions only |
  | Close the loop | `retro`, `handoff` | Runs a retrospective on the session; compacts it into a handoff document for the next agent | This wiki, written on request |

  The `ask-matt` skill can also help choose which of these fits a situation.
- **Insert a human checkpoint after the specs.** Approve the issues before the coding phase
  starts, even if only by skimming titles and acceptance criteria. A wrong spec costs one
  comment; wrong code costs a review and a rebase.
- **Agree the API contracts first.** The mock JSON files are contract *proposals*. The next
  experiment should review them with the backend before the Android screens are built on them.

### Review agents during the work

All review happened in the main session, by the same model that wrote the code. Next time:

- **Run a review subagent** (or `/code-review`) on each PR, or on each batch of PRs, before moving
  up the stack. Several of the incidents were the kind a second reader catches at once: the
  guessed issue numbers, the weak test assertion, the money-encoding bug.
- **Split roles across models:** a cheaper model for mechanical work, a stronger one for
  architecture and review, and a separate session as the reviewer so it doesn't share the author's
  blind spots.
- **Give the reviewer its own checklist:** architecture rules from `CLAUDE.md`, accessibility,
  strings, test quality and security.

### Android-specific skills and guidelines

The agent relied on its general knowledge of Android plus the guide it wrote itself. Better:

- **Load an Android/Compose skill** with an agreed coding guideline:
  - Compose best practices: state hoisting, stability, `remember`, previews
  - Material 3 usage
  - Accessibility: content descriptions, touch targets
  - Testing patterns
- **Enforce the guideline in CI with static analysis:** `ktlint` or `detekt` for style, plus the
  Compose lint rules. CI only ran Android Lint.
- **Add UI verification CI can run:**
  - screenshot tests (Paparazzi or Roborazzi)
  - Compose UI tests
  - an emulator job

  The biggest gap in the result is that **no screen has run on a device yet**: everything is
  verified by compiling and by unit tests only.

### A build-capable machine

Every compile went through GitHub Actions. A one-character fix meant minutes of waiting, and the
CI failure cluster cost several push → CI → rebase cycles. A VPS that can run Gradle (or a
self-hosted runner with a warm cache) would shorten the feedback loop. It would also let the agent
run the app on an emulator and attach screenshots to each PR.

### Use the whole night

The agent finished in ~2 h 15 min and then sat idle until morning. Options:

- **A queue of follow-up work** in the initial instructions, for when the main task is done. For
  example: review your own PRs from the bottom up, add tests to the least-covered ViewModels,
  write screenshot tests.
- **`/loop` or scheduled wake-ups,** so the session checks CI, reviews and continues
  periodically.
- **A morning report written by the agent before stopping,** instead of on request.

### Smaller review units

One stack of 52 PRs is a lot to review, and a change requested near the bottom means rebasing
everything above it. Splitting the work into **one stack per epic** (foundation, auth, catalog,
cart and orders, payments, admin), each based on `main` after the foundation merges, would make
reviews smaller and keep a fix in one epic from touching the others.

### Measure the cost

Rule R4 bounded the cost, but we didn't measure it. Next time, record the token and plan usage at
start and end (`/cost`, `/usage` or a usage tracker), so the experiment can report cost per PR,
not only "it fit in the allowance".

### Keep a decision log

The agent's decisions are scattered across PR descriptions. iOS keeps numbered architecture
decisions (AD-005…). Android should too: an `ADR` folder or a wiki section, written by the agent as
it decides, gives the reviewer one place to agree or disagree.

### Isolate the agent's working copy

The agent worked in the same checkout as the developer's uncommitted changes, which caused the
`.gitignore` incident. A **dedicated clone or `git worktree`** for the agent removes that risk.

## Checklist for the next run

- [ ] Branch protection plus a `PreToolUse`/`pre-push` hook against `main` pushes; a scoped token
- [ ] Dedicated clone or worktree for the agent
- [ ] Specs phase with `grill-with-docs` → `to-spec` → `to-tickets`, followed by a **human approval** before code
- [ ] `tdd` for implementation and `code-review` (standards + spec) on each PR
- [ ] `git-guardrails-claude-code` hooks installed; `retro` + `handoff` at the end of the run
- [ ] API contracts (mocks) reviewed with the backend before UI work
- [ ] Android coding-guideline skill; `ktlint`/`detekt` and screenshot tests in CI
- [ ] A reviewer subagent per PR, or per batch of PRs (the `code-review` skill already uses subagents)
- [ ] One stack per epic instead of a single 52-PR stack
- [ ] A queue of follow-up tasks plus `/loop`, so the whole night is used
- [ ] Token usage recorded at start and end
- [ ] Decision log written during the run; morning report written automatically
