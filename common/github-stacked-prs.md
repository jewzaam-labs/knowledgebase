# GitHub stacked pull requests (`gh stack`)

Extension `github/gh-stack` v0.3.0 (official, MIT); the release was checked with `gh attestation verify -R github/gh-stack`.

- `gh stack link <bottom> <top>` links existing PRs into a stack.
- PRs from forks cannot be added to a stack (`Pull requests from forks cannot be added to stacks`), so the stacked branches must live in the upstream repository.
- After the bottom PR is merged, GitHub retargets the next PR to the default branch by itself. Rebasing it is only needed when GitHub reports a conflict; a force push restarts review.
