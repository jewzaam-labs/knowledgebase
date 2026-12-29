# GitHub Actions: Reusable Workflows, Org Secrets, App Tokens

Prescriptive companion: [standards/build/gitops-image-bump.md](https://github.com/jewzaam/standards/blob/main/build/gitops-image-bump.md).

## Reusable workflow location and checkout of its own repo

- A reusable workflow callable from another repository must live directly in
  `.github/workflows/`; subdirectories are not supported. Callers reference it
  as `owner/repo/.github/workflows/file.yml@ref`.
- A reusable workflow can check out its own repository at its own commit with
  `repository: ${{ job.workflow_repository }}` and `ref: ${{ job.workflow_sha }}`
  (job context). `github.workflow_sha` is the caller's commit, not the reusable
  workflow's.
- A workflow that is only `on: workflow_call` never produces a `pull_request`
  check.

## Organization secrets on GitHub Free

Organization-level secrets and variables are not accessible by private
repositories on GitHub Free. The documentation says: "Organization-level
secrets and variables are not accessible by private repositories for GitHub
Free".

## `actions/create-github-app-token` v3

- `app-id` is deprecated in favour of `client-id`.
- Omitting `private-key` uses GitHub Actions OIDC. It is documented through
  Enterprise Cloud workload federation and requires a private App owned by the
  workflow repository's organization (not tried).
- A GitHub App's bot pushes branches into the target repository itself; an App
  has no fork.

## Ref choice and triggers

The caller's ref can be a SHA, tag or branch; the docs call the commit SHA the
safest for stability and security. The called workflow declares only
`on: workflow_call`; triggers, activity types and path filters stay in the
caller. Source: <https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows>
