# Branching Model

FormAI Walkthroughs holds a credit notice and a shared deck, maintained by the owner and co-owner. The process is light: one protected branch, short-lived work branches, and every change landing through a pull request merged with a merge commit.

## The branches

```
main ──────●──────────●──────── protected, always current
            \        /
             docs/...             work branches, short-lived,
                                  deleted after merge
```

| Branch | Role | Rules |
|---|---|---|
| `main` | The current notice and deck | Protected. Every change arrives as a pull request. No force-push. |
| `docs/<topic>` | Credits, wiki and notice wording | Branch from `main`, pull request back to `main`. |
| `feat/<topic>` | A new shared file, such as another example project | Branch from `main`, pull request back to `main`. |

Examples from the history: `add-walkthrough-project`, `docs/family-update`.

## Workflow

1. `git switch main && git pull`, then `git switch -c docs/<topic>`.
2. Make the change by hand and read every credit against its source.
3. Commit with Conventional Commits (`docs: ...`, `feat: ...`). One author and committer, `nodemode-ai <mackin@nodemode.ai>`; no attribution lines; no emoji.
4. `fpush` signs the commits, opens the pull request into `main` and merges it with a **merge commit**. Never squash and never rebase-merge.
5. Delete the branch after the merge.

## Versioning and tags

The repository is not versioned and has no release. If tags are ever added they read `v` then three dot-separated integers, always with dots (`v1.0.0`), on `main` only.

## GitHub protection settings

Set once in the GitHub UI under Settings, Branches (or a ruleset):

- Default branch: `main`
- `main`: require a pull request, allow merge commits only, block force pushes, block deletions

## The wiki

Edit pages in `.docs/wiki/` on a `docs/*` branch. `.github/workflows/wiki.yml` publishes the folder to the GitHub wiki on every push to `main` that touches it. The GitHub wiki needs one page created by hand once before the first publish.
