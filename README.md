# Merge queue demo

This repository shows GitHub merge queue. The required check is **Build**. On a pull request, Build sleeps for 60 seconds. In the merge queue, Build fails when the commit subject contains `fail`.

Run each workflow from the Actions tab with **Run workflow**.

- **Action - Open Good PRs** (`demo-good-prs.yml`): opens pull requests that pass Build and can merge through the queue. Set `count` (default 2).
- **Action - Open Bad PRs** (`demo-bad-prs.yml`): opens pull requests that pass Build on the pull request, then fail in the queue. The queue ejects them.
- **Action - Merge Conflict PRs** (`demo-conflict-pr.yml`): opens two pull requests that edit `File1.txt` and adds both to the queue. After one merges, the other conflicts and is ejected.
- **Action - Add PRs To Queue** (`add-prs-to-q.yml`): adds every open pull request to the merge queue.
- **Action - Close Open PRs** (`close-open-prs.yml`): closes every open pull request and deletes its branch.

## Urgent hotfix bypass

The ruleset on the default branch lets the repository Admin role bypass rules. An admin can merge one pull request directly and skip the queue:

```
gh pr merge <number> --squash --admin
```

Use that only for an urgent hotfix. Everyone else still waits for Build and the queue.

These workflows use the default Actions token. They do not use a secret. If Build does not start on a new pull request, close it and reopen it in the browser.
