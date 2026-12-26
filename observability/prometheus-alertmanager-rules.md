# Prometheus Rules and Alertmanager Paging Behavior

Facts observed on a 3-node k3s homelab running kube-prometheus-stack, Argo CD and PagerDuty. Items marked *expected* were not verified against a running system or the docs.

## Invalid PrometheusRule blocks the whole Argo CD sync

The prometheus-operator admission webhook (`prometheusrulevalidate.monitoring.coreos.com`) runs promtool-equivalent validation on every `PrometheusRule`. A rule that fails is rejected at admission.

Example: `time() < 1800000000` fails with `comparisons between scalars must use BOOL modifier`. `time()` returns a scalar; use `vector(time()) < 1800000000`.

With Argo CD the rejection fails the sync of the whole Application: it shows OutOfSync with `Rules are not valid`, and unrelated changes in the same Application are not applied either. Run `promtool check rules` on the rule groups before merging.

## Alertmanager identifies alerts by labels

An alert is its label set. Observed: an alert deleted and re-raised with identical labels within a couple of minutes (before Alertmanager expired the old one) produced no new PagerDuty notification. A new `alertname` or label value is a new alert and pages.

Timers: `group_wait` applies to a new group. `group_interval` and `repeat_interval` only gate alerts that join, or stay in, a group that was already notified.

A PagerDuty service in maintenance mode silently drops events; nothing in Alertmanager shows a failure.

## Deleting a rule

A rule removed from Prometheus stops being sent to Alertmanager. *Expected, not verified:* Alertmanager resolves it after the alert's `endsAt` / `resolve_timeout`, and with `send_resolved` (default true for `pagerduty_configs`) sends a resolved event.

## Python exporters that sleep between polls

An exporter that polls once and then sleeps a configured refresh interval fails for the whole interval if its first request races a dependency that is still starting (the gauge stays absent or stale until the next poll). Order startup (Argo CD sync waves) or use a short interval.
