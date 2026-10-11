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
  `main`/`master`.
- **Give the agent a token scoped to the target repo.** A fine-grained PAT can be limited to the
  Android repo plus read-only access to iOS and API, which turns R3 from a rule into a permission.

Then each rule has a second guard behind it.

### A stronger spec-driven process

Writing the tickets first worked, but the specs were drafted by the same agent that implemented
them, minutes before implementing them, and no human approved them first.

- **Use proven skills for this workflow.** Matt Pocock publishes a set of Claude Code skills
  (PRD writing, PRD → issues, test-driven implementation, and having the agent question the plan
  before building it). They make the agent write a PRD, split it into vertical-slice issues and
  implement each one test-first.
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
- [ ] Specs phase with a PRD → issues skill, followed by a **human approval** before code
- [ ] API contracts (mocks) reviewed with the backend before UI work
- [ ] Android coding-guideline skill; `ktlint`/`detekt` and screenshot tests in CI
- [ ] A reviewer subagent per PR, or per batch of PRs
- [ ] One stack per epic instead of a single 52-PR stack
- [ ] A queue of follow-up tasks plus `/loop`, so the whole night is used
- [ ] Token usage recorded at start and end
- [ ] Decision log written during the run; morning report written automatically
