# Git Workflow

Commits MUST use conventional commit format.
Commit messages SHOULD fit on one line.

Example:

```text
feat: add encryption system
```

You SHOULD use `git town sync` instead of pulling, pushing, merging,
or rebasing a parent branch directly.

You SHOULD use `git town hack <branch-name>` to create a feature branch from the default branch.
When a different base branch is required, check it out first.
Then use `git town append <branch-name>`.

Branch names SHOULD start with `jack/` and use kebab case.

Example:

```text
jack/my-feature
```
