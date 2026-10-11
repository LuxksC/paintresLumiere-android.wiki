# 7. Review Strategy

[[← 6. Lessons Learned|AI_Dev_06_Lessons_Learned]] · [[Overview|AI_Automated_Development]]

How to review and merge the 52-PR stack.

1. **Run it first.** Check out the top branch (`GH-105/fix/claude/redact_sensitive_logs`) and run
   `mockDebug` on an emulator. With mocks, every screen works without a backend; any email and
   password logs in, as an admin. Then run `liveDebug` against the real API for login, catalog,
   product detail, profile and admin. Note which screens are wrong; those notes tell you which PRs
   need the closest look.
2. **Review the foundation carefully (#34–#64, #68).** Everything above depends on it. Changing it
   later means rebasing the whole stack:
   - architecture and `CLAUDE.md` (#35)
   - token storage (#59)
   - network and errors (#60)
   - unknown-enum handling (#61)
   - mocks (#83)
3. **Skim the feature PRs by their pattern.** Each one has a `Route`, a `Screen`, a `ViewModel`
   with an immutable `UiState`, and tests. Read the description, the ViewModel and its test.
   Skim previews, `strings.xml` and mock JSON.
4. **Review the API contracts with the backend:** the `assets/mocks/` JSON and the `data/*`
   models, together. Changing a contract is cheaper now than after the endpoint is built.
5. **Decide the open questions the PRs raise:**
   - #66: CPF/CNPJ sent as digits only
   - #89 and #102: checkout depends on the server-side cart
   - #93: how cards get tokenized with Asaas
   - #96: format of the password-reset link
   - #97: support contacts and privacy-policy URL
   - #103: catalog order when pages come from the server
6. **Merge bottom-up in batches** with `gh stack merge <pr> --yes`, which merges that PR and every
   unmerged PR below it. Never use `gh pr merge` on a PR in the middle of the stack. Suggested
   checkpoints: #64, #74, #81, #86, #94, then the rest. When a lower PR needs changes, fix it in
   that layer and rebase everything above.
7. **Before merging, test on a device the parts unit tests can't cover:**
   - real Google sign-in
   - deep links
   - the image picker
   - `FLAG_SECURE` on the card screen
