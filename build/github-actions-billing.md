# GitHub Actions: Included Minutes, Budgets, Usage Report, Plan Limits

Facts about a GitHub Free organization, read 2026-12-29.

## Included minutes and rates

- Free plan: 2,000 included Actions minutes per month. Team plan: 3,000
  minutes per month ($4 per user per month). Standard runners are free for
  public repositories. Source: <https://github.com/pricing>
- Per-minute rates (SKU `actions_linux` / `actions_windows`): Linux 2-core
  $0.006, Windows 2-core $0.010. Source:
  <https://docs.github.com/en/billing/reference/actions-runner-pricing>
- Budgets come in AI credits, product-level and SKU-level types. A budget with
  "Stop usage when budget limit is reached" enabled is a hard cap: once it is
  exhausted, additional usage is blocked. Source:
  <https://docs.github.com/en/billing/how-tos/set-up-budgets>

## Symptom when the quota or budget is exhausted

Observed: every job fails within 2-3 seconds without starting. The check run
message reads "The job was not started because recent account payments have
failed or your spending limit needs to be increased." This is a billing block,
not a code failure; re-running does not help until the quota resets or the
budget is raised.

## Usage report CSV

Organization Settings > Billing and licensing > Usage > Get usage report.
Observed columns: `date, product, sku, quantity, unit_type,
applied_cost_per_quantity, gross_amount, discount_amount, net_amount,
username, user_id, organization, repository, workflow_path, cost_center_name`.
One row per day, repo, workflow and sku (`actions_linux`, `actions_windows`,
`actions_storage`). `net_amount` can be 0 on every row while `gross_amount`
shows the true usage. The REST billing usage endpoints need the `admin:org`
scope; without it they return 404.

## Private repos on the Free plan

- Observed: no rulesets or branch protection; the API returns 403/404.
- Merge queue: "Pull request merge queues are available in any public
  repository owned by an organization, or in private repositories owned by
  organizations using GitHub Enterprise Cloud." Source:
  <https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue>

## Self-hosted runners

Free for private repos on a Free organization today. GitHub's 2025-12-16
changelog announced a $0.002 per minute Actions cloud platform charge for
self-hosted runner usage, then carried the update: "We're postponing the
announced billing change for self-hosted GitHub Actions to take time to
re-evaluate our approach." Not reinstated nor formally cancelled as of
2026-12-29 on that page. Source:
<https://github.blog/changelog/2025-12-16-coming-soon-simpler-pricing-and-a-better-experience-for-github-actions/>
