# GitHub search OR and GitHub App token behavior

Observed behavior of the GitHub REST search API and GitHub App installation tokens (checked live 2026-12-29).

## Search: OR needs advanced search

- `GET /search/issues` with a query containing `(draft:false OR label:x)` returns 0 results unless the request adds `advanced_search=true`. The github.com UI search accepts the same query without it.
- With `advanced_search=true`, repeated bare `repo:a repo:b` qualifiers are ANDed, so the query matches nothing. Without it (legacy search) they are ORed. Use one group: `(repo:a OR repo:b)`.
- The `commenter:` qualifier can lag a fresh comment by a long time: on 2026-12-30, `repo:<o>/<r> is:pr commenter:<login>` still missed a PR 90 minutes after `<login>` commented on it, although the PR's `updated_at` already equalled the comment time and `involves:` and `review-requested:` matched. Do not rely on `commenter:` for prompt discovery.
- A short sha prefix in a comment is no commit binding: a hostile author can grind a commit whose sha shares a 7- or 12-hex prefix. Require the full 40-hex sha.
- A group of 63 `repo:` terms (query length 2707 characters) still worked.

## App installation rate limits

- An installation's REST limit is 5000 per hour plus 50 per repository beyond 20, plus 50 per organization user beyond 20, capped at 12,500 ([docs](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)). An App installed on an org with 63 repos gets about 7150; one on a small user account gets 5000.
- The bucket belongs to the installation: every token minted for that installation shares it. A metric fed from `X-RateLimit-Remaining` without an owner/installation label mixes the buckets of several installations and looks like a sawtooth. Label it by installation or owner, never by token.

## Marking a draft ready from an App

- GraphQL `markPullRequestReadyForReview` answers HTTP 200 with `errors: [{message: "Resource not accessible by integration"}]` when the token has `pull_requests: write` but only `contents: read`. It needs `contents: write`. The GraphQL reference states no permission; the [mark-ready-when-ready](https://github.com/marketplace/actions/mark-ready-when-ready) action documents the same requirement for `GITHUB_TOKEN`.
- The 200 response carries no top-level `message` and no `X-Accepted-GitHub-Permissions` header, so read `errors[0].message`.
- After the App's permissions change, each installation keeps minting tokens with the old set until that installation accepts the change. The public `GET /apps/<slug>` shows the App's configured permissions, not what an installation grants; the `permissions` field of the `POST /app/installations/{id}/access_tokens` response shows what a token really has.
- Installation tokens are usually cached by the client for their one-hour lifetime. After an installation accepts new permissions, a running client keeps using the old token until it mints a new one; restarting the client mints one right away. The org page for accepting is `https://github.com/organizations/<org>/settings/installations`.

## Binding an approval to a commit

- There is no server-side push time for a pull request commit: GraphQL `Commit.pushedDate` returns `null`, and `committedDate` is set by the pusher, who can backdate it. Only `HeadRefForcePushedEvent` carries a server `createdAt`.
- The repository Events API `PullRequestEvent` payload for `labeled` carries the pull request as it is now (current `head.sha`), not as it was when the label was added. It cannot tell which head a label approved.
- A pull request review's `commit_id` is set by GitHub to the head at the moment the review is submitted. To approve one exact head (for example to permit an automated action), require a review by an allowed login, with a marker line, whose `commit_id` equals the current head.
