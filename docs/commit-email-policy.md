# Commit Email Policy

All commits to `cloudpilot-ai` repositories must be **authored with a company
email address** (`@cloudpilot.ai`). This keeps history attributable to verified
company identities and supports our SOC 2 controls.

## The rule

- The **author** email of every commit must end in `@cloudpilot.ai`.
- Personal emails (e.g. `@gmail.com`, `@qq.com`) and GitHub `noreply`
  addresses (`...@users.noreply.github.com`) are **rejected**.
- This is enforced org-wide by a GitHub Organization Ruleset
  (`commit_author_email_pattern`). A push that contains a non-compliant commit
  author is blocked.
- Only the **author** email is restricted, not the **committer** email — so
  merging through the GitHub UI (the Squash/Merge button, where the committer is
  GitHub) is not affected.

### Allowlisted automation

These bot accounts are exempt:

- `gitautomator[bot]`
- `dependabot[bot]`
- Cursor Agent (`cursoragent@cursor.com`)

## One-time setup

1. **Add and verify your company email on GitHub.**
   Settings → Emails → add `you@cloudpilot.ai` and verify it.
2. **Stop hiding your email.**
   Settings → Emails → uncheck **"Keep my email addresses private"**.
   Otherwise GitHub uses a `noreply` address for web edits and merge commits,
   which the ruleset rejects.
3. **Point git at your company email:**
   ```bash
   git config --global user.email "you@cloudpilot.ai"
   ```
   If a repository has its own override, clear it (run inside the repo):
   ```bash
   git config --unset user.email   # falls back to the global value
   ```
4. **Verify:**
   ```bash
   git config user.email            # should print you@cloudpilot.ai
   git log -1 --pretty='%an <%ae>'  # author on your latest commit
   ```

## Fixing commits already made with the wrong email

History that is already merged is **not** rewritten — the policy applies only to
new pushes. For local commits that are not yet merged, fix `user.email` first
(above), then rewrite the author:

```bash
# most recent commit only
git commit --amend --reset-author --no-edit

# a range of commits on a feature branch (resets author + author date)
git rebase <base-branch> --exec 'git commit --amend --no-edit --reset-author'
```
