For all Clinikk dev work, Linear is the source of truth.

1. Before writing code, confirm a relevant Linear issue or project exists.
   If none exists, ask — or create one when scope is clear.
   Never start coding work that has no Linear ticket attached.

2. Keep Linear issues manager-readable:
   - Clear, outcome-oriented title
   - Correct labels (area, type, priority)
   - Single assignee
   - Due date when committed
   - Current status
   - Short, useful progress updates

3. Avoid sub-tasks unless the work is independently trackable by a different
   owner or timeline. Otherwise keep checklist items in the parent issue.

4. Linear issue IDs always start with `CLI-` (e.g. `CLI-1212`).
   Name branches `CLI-<NUMBER>-short-slug`, e.g. `CLI-123-fix-login`.

5. After any substantive change (PR opened, blocker found, decision made):
   - Update issue status
   - Comment outcome and next steps
   - Link the PR or branch on the issue

6. Cross-repo coordination:
   For features that span multiple repos (e.g. service + middleware + portal),
   the Linear issue must list every repo touched and link every PR.
   Do not merge one repo's PR if it depends on a peer PR that isn't ready.

7. Never bypass safety tooling:
   - No `--no-verify` on commits
   - No `--no-gpg-sign` / `-c commit.gpgsign=false`
   - No `git push --force` on shared branches (use `--force-with-lease` only
     on your own feature branch, and only when you understand why)
   If a hook or check fails, fix the underlying cause.
