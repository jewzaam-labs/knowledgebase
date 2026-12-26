# k3s Network Policy Enforcement (kube-router)

k3s enforces `NetworkPolicy` with its embedded kube-router network policy controller.

## Denial symptom

A pod-to-pod connection denied by policy shows up as `Connection refused`, not a timeout. Do not rule out policy because the failure is a refusal.

## Same-namespace peers (unconfirmed)

Field reports say same-namespace peers selected by `podSelector` alone were not programmed until a `namespaceSelector` was added to the peer. Not reproduced here; treat as unconfirmed:

- <https://github.com/Paddione/Bachelorprojekt/pull/6274>
- <https://github.com/k3s-io/k3s/issues/15039>
