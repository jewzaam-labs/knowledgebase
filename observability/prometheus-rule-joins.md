# Prometheus Rule Joins

Behavioral facts for PromQL binary operators in recording and alerting rules. Observed on a k3s cluster running kube-prometheus-stack, where a rule group stopped evaluating after one join was wrong.

## Arithmetic and comparison joins need explicit group_left

- `a * on() b` where `a` has N series and `b` has one series fails on every evaluation with `multiple matches for labels: many-to-one matching must be explicit (group_left/group_right)`.
- Prometheus allows many-to-one only with an explicit `group_left` or `group_right` (<https://prometheus.io/docs/prometheus/latest/querying/operators/>).
- Fix: `a * on() group_left b`. The result keeps the labels of `a`.
- The same shape breaks every join whose left side is one series per device, such as `device:<x>:is_connected * on() max(...)`.

## Set operators do not fail this way

- `and`, `or` and `unless` are set operators. Groups that use `AND on()` stayed healthy on the same cluster while the arithmetic join in the sibling group failed.

## Finding the failing group

- `PrometheusRuleFailures` (stock kube-prometheus-stack rule, critical) fires per group: `sum by (rule_group) (increase(prometheus_rule_evaluation_failures_total[1h])) > 0`.
- The error text is in `/api/v1/rules` as `lastError` for the failing rule. It was empty once the fix was live, so read it while the group is failing.
