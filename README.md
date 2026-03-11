# Project Documentation

This is a simple project with documentation files.

## Files

- notes.txt - Project notes
- todo.txt - Task list

## Features

- Feature A: Completed
- Feature B: In progress

## Recent Updates

- Performance improvements planned
- Database optimization completed

## Git Debugging Exercise Submission
**Author:** Sameer Ali

### Overview of Issues & Fixes
- **Task 1 & 2: Mixed Changes**
  - **Issue:** Commit `2ee27fa` ("quick fix") grouped unrelated edits from `README.md`, `config.txt`, and `notes.txt`.
  - **Fix:** Used interactive rebase (`git rebase -i`), edited the commit, ran `git reset HEAD~1` to unstage files, and made 3 atomic commits: "docs: Update documentation structure", "feat: Add configuration file setup", and "docs: Add configuration notes".

- **Task 3: Incorrect Content in todo.txt**
  - **Issue:** Commit `fbfe04b` (previously `4a0530f`) broke `todo.txt` with mistaken content.
  - **Fix:** Ran `git revert --no-edit fbfe04b`. I chose `revert` instead of `reset` because it preserves public history. Resetting would rewrite upstream changes and disrupt team members' workflow.

- **Task 5: Leaked Secret**
  - **Issue:** `secrets.txt` contained a hardcoded `API_KEY`.
  - **Fix:** First, I removed the secret in the working tree and created a new commit. However, GitHub's Push Protection blocked the push because the credential was still technically visible in the git history. To resolve this completely, I used the official `git-filter-repo` tool to search and replace all instances of the secret with `[REDACTED]` across the *entire* commit history. This definitively scrubbed the key from existence.
  - **Production Strategy (Real World):** Deleting from the repository is never enough! In a real environment:
    1. **Rotate:** Immediately rotate/revoke the leaked API key at the provider (e.g., AWS, Stripe) - this is always step 1.
    2. **Audit:** Check server logs to detect any unauthorized access using the leaked key.
    3. **Rewrite History:** Use tools like `git filter-repo` or BFG Repo-Cleaner to safely scrub the key from past commits (and carefully force-push while coordinating with the team).
    4. **Automate:** Implement automated secret scanning (e.g., GitHub Advanced Security, pre-commit hooks) to block future leaks before they even make it to a branch.

- **Task 4 & 6: Merge Conflict and Branch Syncing**
  - **Commands:** `git checkout feature/login`, `git rebase main`. Followed by conflict resolution in `notes.txt` and `git rebase --continue`. Afterwards, I merged the rebased branch into `main` (`git merge --no-ff feature/login`) to integrate the work.
  - **Why Rebase over Merge (Task 6):** I opted for Rebase because it rewrites the commit history of `feature/login` to look as though it branched off the most recent version of `main`. This avoids a messy "merge commit" web and produces a clean, linear history, making it far easier to read and review. 

- **Task 7: Recovered Lost Commit (Bonus)**
  - **Discovery:** Ran `git reflog show feature/login` and found the detached commit hash `104d95f`.
  - **Content:** Running `git show 104d95f` revealed it contained the addition of `helpers.txt` (`feat: Add helper documentation`).
  - **Fix:** Checked out `feature/login` and ran `git cherry-pick 104d95f` to cleanly re-add the lost changes to the branch before finalizing the rebase.

### How to Avoid These Issues on a Team
1. **Meaningful Commits:** Require conventional commit messages and enforce atomic commits. Changes should do exactly one thing.
2. **Pull Requests (PRs) & Code Reviews:** Never apply fixes directly to `main`. Requiring PRs ensures an extra set of eyes catches merged secrets or mistaken inputs before they drop.
3. **Automated Tooling:** Use pre-commit hooks (like `husky` or `trufflehog`) to automatically block secrets and lint commit messages. 

### Challenges Encountered
- Handling the interactive rebase smoothly without dropping the existing upstream branching structure was slightly challenging, but resolving intermediate conflicts and properly skipping duplicated historical commits (`git rebase --skip`) aligned everything perfectly.
