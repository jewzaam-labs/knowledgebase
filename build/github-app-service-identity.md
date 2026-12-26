# GitHub App as a Headless Service Identity, Fine-Grained PAT Limits, Draft PRs and Statuses

Facts from running an automated PR-review service against GitHub.

## App installation token

- Sign a JWT with RS256: `iat` = now-60 s, `exp` <= 10 minutes ahead, `iss` = App ID.
- `POST /app/installations/{id}/access_tokens` with the JWT returns a 1 hour token and `expires_at`.
- Installation tokens cannot call `GET /user`.
- RS256 without a library: `openssl dgst -sha256 -sign <key file>` keeps the key out of argv (only the path is passed).
- Current UI: App settings > Credentials > Key pairs > New key downloads the PEM (older UI: "Private keys > Generate a private key"). A client secret is not needed. Source: docs.github.com "Managing private keys for GitHub Apps".

## Bot login

- A bot's REST review author is `<login>[bot]`; GraphQL `author.login` for bots is reported without the `[bot]` suffix (unverified live; handle both).
- Observed: the App `slug` from `GET /app` (`...-bot`) differed from the bot account's real login (`automated-review[bot]`, type Bot). Do not derive the reviewer login from the slug: learn it from your own post (a review carrying a run tag and marker) or configure it explicitly.

## Fine-grained PAT limits

- An organisation-owned token needs its repositories selected explicitly. A public repository that is not selected is read-only: label and status writes return 403 `Resource not accessible by personal access token`.
- Maximum 50 repositories per token (or "All repositories" of one organisation).
- An organisation may require owner approval for permission changes (suspected, not confirmed).

## Draft PRs and commit statuses

- Automatic reviews triggered by "ready for review" do not run while the PR is a draft. Converting a PR to draft before its review posted cancelled the review.
- Commit statuses cannot be deleted, only superseded by a newer status of the same context. To clear a "running" status, post `success` with a neutral description.

## Installation scope

Observed with a GitHub App installed on an organization (all repositories) and on a user account (selected repositories).

- A private GitHub App can only be installed on the account that owns it. To install an organization-owned App on a personal account it must be made public (docs).
- `GET /apps/{slug}` answers 404 for a private App and for a wrong slug, so a 404 does not prove the App is private. The bot login is `<slug>[bot]`.
- Each installation has its own id and its own rate-limit bucket.
- A client configured with ONE fixed installation id uses that installation for every owner. Here the user account was listed with the organization's repositories, and every search result for it was outside "its" installation. Look the installation up per owner (`GET /orgs/{org}/installation`, `GET /users/{user}/installation`); never pin one id for several owners.
- `repository_selection` (`all` | `selected`) is a required field of the installation object. `GET /installation/repositories` (installation token) lists what the installation can access (`total_count`, `repositories[]`, paginated 100).

## Requesting reviewers

- `POST /repos/{o}/{r}/pulls/{n}/requested_reviewers` needs Pull requests: write. An App that can post reviews already has it.
- It answers 422 when the requested user is not a collaborator.
- A PR author who is not a collaborator (a fork PR into a personal repository) cannot request reviewers; an App with the permission can do it for them.
- Collaborators on personal-account repositories get write access; there is no triage role.
