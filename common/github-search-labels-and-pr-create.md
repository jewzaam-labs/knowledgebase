# GitHub Issue Search, Labels and `gh pr create --head`

Observed live while building an automated PR-review service, against GitHub.com with `gh`. Items marked (docs) come from documentation.

## `GET /search/issues`

- `user:<owner>` returns PRs of every public repository of the owner, regardless of what a GitHub App installation can access. Narrow with `repo:<owner>/<name>` qualifiers (OR-ed).
- The documented 256-character query limit does not count qualifiers: a query with 47 `repo:` qualifiers and 1,837 characters worked. The upper bound is undocumented, so chunk long lists.
- At most 1000 results per query; 30 requests per minute.
- `archived:false` excludes archived repositories. A review posted before a repository was archived stays visible on it.

### `updated_at` as a change gate

- A push to a PR moves `updated_at` in search results to the push time within about 20 seconds (tested on a throwaway draft PR with no other event).
- Label changes, review requests, draft/ready changes and comments also move it. Resolving a review thread does NOT.
- So `updated_at` can gate "has this PR changed" polling, with a periodic full pass as a safety net for thread resolution.
- Cost: polling every listed PR each minute took about 2,400 core requests per hour for 40 PRs. Gating on `updated_at` made idle PRs free.

## Labels

- Adding a label name that does not exist in the repository through `POST /repos/{o}/{r}/issues/{n}/labels` creates the label implicitly, with the default colour `ededed` and no description.
- The response lists the issue's labels with `color` and `description`, so a client can detect a just-created grey label without an extra request, then `PATCH /repos/{o}/{r}/labels/{name}` (name URL-encoded) once.
- Label create, update and add need Issues: write OR Pull requests: write. `gh label create` and `gh label edit` do the same from the CLI.

## `gh pr create --head <user>:<branch>`

It fails with "Head sha can't be blank, Base sha can't be blank, No commits between ..., Head ref must be a branch" when the branch was pushed to a repository of that user that has the same name but is NOT a fork of the base repository. Check with `gh api repos/<user>/<repo> -q .parent.full_name`.
