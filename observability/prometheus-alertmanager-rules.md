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

## Recording rules on `rate()` depend on the poll interval

A recording rule built on `rate(counter[W])` makes alerts depend on how often the exporter's counter changes. Observed: an exporter polling every 1800 s with a 6-minute window gave rate 0 for most of each interval, so `absent(rate(...) > 0)` alerts fired falsely, and a critical variant routed to PagerDuty would have paged falsely. The window must be at least about 2x the poll interval; here fixed by polling every 300 s.

A rate limiter that counts per caller (all sources together, not per source) must be sized for the sum. Two sources polled every 300 s from one site make 576 requests/day; a 450/day cap starts returning 429 after about 19 hours.

## Alert label for domain filtering

Per-rule `labels:` are the portable choice (for example `domain: x`), so dashboards can filter `ALERTS{domain="x"}` instead of listing alertnames. Rule-group `labels:` need Prometheus 3.x and a prometheus-operator CRD that has the field; *to verify:* older Prometheus is reported to refuse to load such files.

## Resolve and notify latency

Observed with `group_wait` 0 s, `group_interval` 5 m and 1-minute rule evaluation:

- A new alert in a new group notified after about 40 s.
- Rule deleted or Prometheus otherwise stops sending the alert: Alertmanager expires it about 4 minutes later (`endsAt`), and the resolved notification waits for the group's next `group_interval` flush. Observed 5 to 8 minutes from drop to the resolved notification at PagerDuty.
- Condition turns false: Prometheus sends the resolve itself, so only the flush wait applies. Observed about 4.5 minutes.

## A ConfigMap as a manual test switch

`count(kube_configmap_info{namespace="monitoring",configmap="x"}) > 0` fires while the ConfigMap exists. kube-state-metrics exposes `kube_configmap_info` by default. Create the ConfigMap to fire a test alert, delete it to resolve.
