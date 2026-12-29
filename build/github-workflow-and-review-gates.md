# GitHub Workflow Triggers and Code Owner Review

## pull_request_review_thread is not a workflow trigger

`pull_request_review_thread` is a webhook event, not a workflow trigger; it
appears nowhere in the "Events that trigger workflows" docs. A workflow listing
it under `on:` fails to load. Every push then shows a failed run with the
message "This run likely failed because of a workflow file issue", and the
workflow file path as the run name.

## Self-approval and code owners

- A PR author cannot approve their own PR.
- With "require review from code owners" on, a file owned only by the author
  can never get code-owner approval, except through admin bypass.
- CODEOWNERS with several owners on one path needs approval from any one of
  them.

## Jobs that never start: payment failure or spending limit

When an organization's payment fails or its spending limit is reached, jobs
never start. The check-run annotation reads "The job was not started because
recent account payments have failed or your spending limit needs to be
increased." Read it with
`gh api repos/<o>/<r>/check-runs/<job id>/annotations`;
`gh run view --log-failed` returns "log not found" for such a job.
