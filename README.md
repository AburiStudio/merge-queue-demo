# Merge queue demo

This repository shows a GitHub merge queue on `main`. The required check is **Build**. Build sleeps for 30 seconds on a pull request and in the queue. In the queue, Build fails when the commit subject contains `fail`. The sleep keeps each queue entry visible long enough to watch.

The queue page is [the merge queue for `main`](https://github.com/AburiStudio/merge-queue-demo/queue/main). The ruleset is [merge queue](https://github.com/AburiStudio/merge-queue-demo/rules/28686684).

## Release pull request demo

These two workflows show a release pull request next to the queue. Wait until the queue is empty before you merge the release pull request.

| Step | Workflow |
| --- | --- |
| Open or update the release pull request from `demo-release` into `main` | [Action - Open Release PR](https://github.com/AburiStudio/merge-queue-demo/actions/workflows/demo-open-release-pr.yml) |
| Simulate a slow release update | [Action - Slow Release Update](https://github.com/AburiStudio/merge-queue-demo/actions/workflows/demo-slow-release-update.yml) |

1. Run **Action - Open Release PR**. It creates or updates branch `demo-release` and writes `RELEASE.txt`. It opens the pull request titled **Release pull request**. When the token cannot open a pull request, the job log prints a compare link. Open that link and create the pull request.
2. Run **Action - Slow Release Update** after that pull request is open. It posts a check named **Release PR is current** as a failure on the current head, waits 30 seconds, pushes one new commit that appends a timestamp to `RELEASE.txt`, then posts that check as a success on the new head.
3. While the update runs, the release pull request shows **Release PR is current** as failed. After the update finishes, the new head shows the same check as passed.
4. Watch [the merge queue for `main`](https://github.com/AburiStudio/merge-queue-demo/queue/main) if other pull requests are waiting. Merge the release pull request only when that queue is empty.

## Try a flow

Open the workflow and click **Run workflow**.

| Flow | Workflow |
| --- | --- |
| Two pull requests that pass and can merge | [Action - Open Good PRs](https://github.com/AburiStudio/merge-queue-demo/actions/workflows/demo-good-prs.yml) |
| Pull requests that pass on the pull request, then fail in the queue | [Action - Open Bad PRs](https://github.com/AburiStudio/merge-queue-demo/actions/workflows/demo-bad-prs.yml) |
| Two edits to the same file, both sent to the queue | [Action - Merge Conflict PRs](https://github.com/AburiStudio/merge-queue-demo/actions/workflows/demo-conflict-pr.yml) |
| Add every open pull request to the queue | [Action - Add PRs To Queue](https://github.com/AburiStudio/merge-queue-demo/actions/workflows/add-prs-to-q.yml) |
| Close every open pull request and delete its branch | [Action - Close Open PRs](https://github.com/AburiStudio/merge-queue-demo/actions/workflows/close-open-prs.yml) |
| Open or update the release pull request | [Action - Open Release PR](https://github.com/AburiStudio/merge-queue-demo/actions/workflows/demo-open-release-pr.yml) |
| Simulate a slow release update | [Action - Slow Release Update](https://github.com/AburiStudio/merge-queue-demo/actions/workflows/demo-slow-release-update.yml) |
| The required check | [CI](https://github.com/AburiStudio/merge-queue-demo/actions/workflows/ci.yml) |

To have Actions open pull requests without the organization approval banner, create a fine-grained personal access token limited to this repository with Contents read and write and Pull requests read and write. Save it as the repository secret PR_TOKEN under Settings, Secrets and variables, Actions. If the secret is missing, the workflows use the Actions token, and the job log prints a compare link. Open that link and create the pull request yourself. After the pull request exists, use **Merge when ready**, **Action - Add PRs To Queue**, or **Action - Slow Release Update** as usual. If Build does not start on a new pull request, close the pull request and reopen it.

## Settings on this repository

| Setting | Value here | What it does |
| --- | --- | --- |
| Merge method | Squash | A queued pull request lands on `main` as one commit. |
| Build concurrency | 5 | Up to five queued pull requests can request checks at the same time. |
| Minimum group size | 1 | A single pull request is enough to merge. The queue does not wait for a batch. |
| Maximum group size | 5 | One merge group can contain up to five pull requests. |
| Wait to meet the minimum | 1 minute | Used only when the minimum group size is greater than 1. It does nothing while the minimum is 1. |
| Require every entry in the group to pass | On (`ALLGREEN`) | Every pull request in the group must pass Build. GitHub calls this "Only merge non-failing pull requests" and "Require all queue entries to pass required checks". |
| Status check timeout | 60 minutes | A required check that does not finish in this time is treated as a failure, and the pull request leaves the queue. |
| Require branches to be up to date | Off | The queue retests each pull request on a temporary branch. The pull request branch does not have to be updated first. |
| Approvals | 0 | You can add your own pull request to the queue. A real repository should keep its review rules. |
| Bypass | Repository admins | An admin can merge from the pull request page and skip the queue. See below. |

GitHub creates a temporary branch named `gh-readonly-queue/main/pr-<number>` for each queue build. Build on that branch is the run that decides the merge. The pull request's own Build run is not enough.

## One pull request at a time

Use these values when only one queued build should run, and only one pull request should land per build. That is the right setup when required checks are slow and a failed entry should not throw away other in-flight queue builds.

| Setting | Value |
| --- | --- |
| Build concurrency | 1 |
| Minimum group size | 1 |
| Maximum group size | 1 |
| Wait to meet the minimum | 0 |
| Require every entry to pass | On |
| Merge method | Squash |
| Status check timeout | Longer than the slowest required check |

Build concurrency `1` is the switch that stops a second queue build from starting. Maximum group size `1` keeps that build to a single pull request. With both at `1`, pull request A finishes or fails before pull request B starts.

This demo leaves both numbers at `5` so you can watch a group. Change them on the [ruleset](https://github.com/AburiStudio/merge-queue-demo/rules/28686684) when you want the line of one.

If you want one build at a time but several pull requests in that build, keep build concurrency at `1` and raise the maximum group size. One green Build can then merge the whole group. With "require every entry to pass" on, one failing pull request removes the group, and GitHub rebuilds the group without that pull request.

## Add a pull request to the queue

**Merge when ready** adds the pull request to the queue. It does not skip the queue.

1. Open the pull request.
2. Click **Merge when ready**.
3. Click **Confirm merge when ready**.

You can click **Merge when ready** before Build finishes. GitHub holds the pull request and adds it to the queue when Build passes.

You can also run [Action - Add PRs To Queue](https://github.com/AburiStudio/merge-queue-demo/actions/workflows/add-prs-to-q.yml) after Build is green on each open pull request. That workflow runs `gh pr merge --squash` for every open pull request. Run it before Build is green and the command fails for those pull requests.

## Bypass from the GitHub website

Repository admins can skip the queue. No terminal is required.

1. Open the pull request while signed in as a repository admin.
2. In the merge box, select **Merge without waiting for requirements to be met (bypass branch protections)**.
3. Click **Squash and merge**, then confirm.

The pull request merges immediately. It does not enter the queue, and it does not wait for Build.

If that checkbox is missing, the account is not a repository admin. The ruleset grants bypass to the Admin role.

The same bypass from a terminal, for an admin:

```bash
gh pr merge <number> --squash --admin
```

Use the bypass for an urgent fix. Everyone else still uses **Merge when ready**.

## Examples

### Two pull requests merge through the queue

1. Run [Action - Open Good PRs](https://github.com/AburiStudio/merge-queue-demo/actions/workflows/demo-good-prs.yml) with count `2`.
2. The workflow opens each pull request. Each one adds a new `File<number>.txt` containing `Hello World!`. If the secret is missing, open the compare link from the job log and create the pull request.
3. Wait about one minute. Build passes on both pull requests.
4. On each pull request, click **Merge when ready**, then **Confirm merge when ready**.
5. Open [the queue](https://github.com/AburiStudio/merge-queue-demo/queue/main). GitHub runs Build on `gh-readonly-queue/main/pr-<number>`.
6. Both pull requests merge to `main` after those runs pass. With the current limit of 5, GitHub may test them together as one group.

### A pull request fails in the queue and leaves

1. Run [Action - Open Bad PRs](https://github.com/AburiStudio/merge-queue-demo/actions/workflows/demo-bad-prs.yml) with count `1`.
2. The workflow opens the pull request. The commit subject is `fail`. Build on the pull request still passes, because the failure step runs only for `merge_group`. If the secret is missing, open the compare link from the job log and create the pull request.
3. Click **Merge when ready**.
4. The queue runs Build again. That run exits with code 1.
5. GitHub removes the pull request from the queue. `main` does not change.
6. Pull requests behind it stay in the queue. GitHub starts a new group without the failed pull request.

The title says which result to expect. A good pull request is `Demo pull request #N (passes)`. A bad one is `Demo pull request #N (fails in the queue)`.

**Action - Open Bad PRs** sets the commit subject to `fail`. Build on the pull request still passes. The queue runs Build again, and that run exits 1 when the commit subject contains `fail`.

## When a pull request leaves the queue

GitHub writes the removal on the pull request timeline. Open the pull request and read the latest entry. It names the reason, such as failing checks or a merge conflict, and links the failed Build run.

The person who opened the pull request, and anyone watching it, gets that event in their GitHub notifications. This repository does not send any other alert.

[The queue for `main`](https://github.com/AburiStudio/merge-queue-demo/queue/main) lists pull requests that are still waiting. A removed pull request disappears from that list. It stays open, so you can send it again with **Merge when ready** after the problem is fixed.

### Two pull requests edit the same file

1. Run [Action - Merge Conflict PRs](https://github.com/AburiStudio/merge-queue-demo/actions/workflows/demo-conflict-pr.yml).
2. The workflow opens both pull requests. Both branches change `File1.txt`. If the secret is missing, open the compare links from the job log and create each pull request. Then click **Merge when ready** on both (or run **Action - Add PRs To Queue** after Build is green).
3. The first pull request merges.
4. The second pull request no longer applies on `main`. GitHub removes it from the queue as a conflict.

### An admin skips the queue

1. Run [Action - Open Good PRs](https://github.com/AburiStudio/merge-queue-demo/actions/workflows/demo-good-prs.yml) with count `1`.
2. Open the pull request as a repository admin. If the secret is missing, open the compare link from the job log and create the pull request first.
3. Select **Merge without waiting for requirements to be met (bypass branch protections)**.
4. Click **Squash and merge**.
5. The pull request is merged and does not appear in [the queue](https://github.com/AburiStudio/merge-queue-demo/queue/main).

### Reset the repository

Run [Action - Close Open PRs](https://github.com/AburiStudio/merge-queue-demo/actions/workflows/close-open-prs.yml). It closes every open pull request and deletes the branch. A pull request that was waiting in the queue leaves the queue when it is closed.

## Docs

- [Managing a merge queue](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue)
- [Merging a pull request with a merge queue](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/merging-a-pull-request-with-a-merge-queue)
- [Require merge queue (ruleset settings)](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets#require-merge-queue)
