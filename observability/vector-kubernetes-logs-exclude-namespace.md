# Vector `kubernetes_logs`: Excluding a Namespace

Observed 2026-12-27. The `kubernetes_logs` source has an `extra_field_selector` option ([source reference](https://vector.dev/docs/reference/configuration/sources/kubernetes_logs/)). Setting it to `metadata.namespace!=<ns>` keeps that namespace's pod logs out of the pipeline, so they are never shipped (useful for a namespace whose logs can contain credentials).

```yaml
sources:
  k8s:
    type: kubernetes_logs
    extra_field_selector: "metadata.namespace!=<ns>"
```
