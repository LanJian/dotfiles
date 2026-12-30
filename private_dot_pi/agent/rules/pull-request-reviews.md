# Pull Request Reviews

## Checking Open Pull Requests

When asked to check my pull requests, find all my open pull requests across repositories.

Report unresolved comment threads as follows:

- Summarize long discussions.
- Summarize a long comment when it is the only comment in a thread.
- Show a short comment verbatim when it is the only comment in a thread.
- Skip a thread that I started with `For reviewers:` when it has no replies.
- Summarize a thread that I started with `For reviewers:` when it has replies.

## Reviewing Committed Ranges

The built-in `reviewer` is shellless.
`watchdog_diff` cannot inspect arbitrary committed ranges.
Prepare committed review inputs before launching the reviewer.

For every pull request, commit, or branch-range review:

1. Fetch the target refs.
   Resolve the exact base and head SHAs.
2. Materialize the committed diff in a readable artifact.
   Normally use `git diff --find-renames BASE...HEAD`.
3. Give the reviewer a filesystem snapshot at the target head.
   Prefer a managed worktree with `worktree: true` and `baseRef` set to the fetched head ref.
4. Create an explicit read-only worktree when managed isolation is unavailable.
   Launch the reviewer with that worktree as its `cwd`.
5. Pass the absolute diff-artifact path, base SHA, head SHA, comparison mode, relevant requirements,
   and issue context.
6. Verify that the artifact exists and is not empty.
   State explicitly when the range is intentionally empty.

Never launch the reviewer from an unrelated checkout with only ref names.
Never instruct it to run `git`, `gh`, or shell commands.

If the snapshot or diff cannot be prepared, report the blocker.
Perform the review in the lead session when practical.

For comparisons between ranges, create a separate artifact and SHA pair for each range.
Place the reviewer at the candidate result head.

For an uncommitted working-tree review, the reviewer can use `watchdog_diff` directly.
It does not need a committed-range artifact.
