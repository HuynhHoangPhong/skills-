---
name: team-git-workflow
description: Manage everyday Git and GitHub work across branches, commits, pushes, pull requests, conflicts, and post-merge cleanup. Use when the user asks to plan or perform team Git workflows, review changes, commit and push completed tasks, or clean merged branches.
---

# Team Git Workflow

Follow the repository's existing contribution rules, branch conventions and base branch; use the defaults below when none exist. Inspect actual state and explain relevant findings in the user's language. Adapt commands to the situation; never run a fixed command sequence blindly.

## Inspect and plan

- Check the current branch, status, staged and unstaged changes, upstream, remotes and relevant base or PR state. Distinguish the user's existing changes from the requested work.
- Before switching or pulling, identify local changes and divergence. Preserve them; do not discard, overwrite, stash, reset or rewrite history without authorization.
- Choose a branch for a coherent task. Default to lowercase, hyphen-separated names such as `feature/booking-search`, `fix/login-error` or `docs/setup-guide`. Describe the work, not an AI tool or model. Follow existing team naming rules when present.

## Commit and push

- Split work into meaningful, reviewable commits; keep changes that must work together in one commit. Run checks appropriate to the changes and report failures or skipped checks. Stage only intended files and inspect the staged diff, including accidental secrets and generated files.
- Use the repository's commit convention or default to `type: imperative description`, for example `feat: add booking search` or `fix: prevent duplicate bookings`. Describe the change, not the AI or model.
- Before each commit and push, present the intended files and change summary, check results, exact commit command, destination remote and branch, and exact push command. Wait for the user's explicit approval covering both commit and push; approval for one does not authorize the other. A clear earlier approval for that exact scope is sufficient. If the staged content or destination changes materially, present it again before proceeding.
- Push only the approved branch and remote. Never assume permission to push to a shared base branch, force-push or amend published history. Report commit and push results separately; if either fails, inspect and explain before retrying.

## Pull, PR and cleanup

- Fetch or pull the correct remote and branch. Use fast-forward-only when applicable; if histories have diverged, explain and choose the appropriate authorized integration method. Inspect conflicts and both sides; resolve intentionally and verify the affected behavior.
- For a PR, summarize purpose, changes and validation using the repository's template. Create or modify it only when requested or authorized.
- After confirming the PR was merged, identify its actual base and branch; update the base safely and inspect local work. Check whether the remote branch still exists and whether it contains newer or unmerged work. Delete only the intended branch when safe and requested or authorized; tolerate a branch already deleted on GitHub. Prune stale remote-tracking references when appropriate.
- Squash or rebase merges may not satisfy `git branch -d`; verify PR merge and any later commits rather than assuming safety. Never force-delete a branch or discard unmerged work without explicit authorization. Report what was retained or deleted.
