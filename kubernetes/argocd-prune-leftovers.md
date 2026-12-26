# Argo CD Without Prune Leaves Removed Objects Live

An Argo CD Application without `syncPolicy.automated.prune` (or a sync that omits prune) does not delete live objects whose manifests were removed from git. The objects stay in the cluster and stay active (rules keep alerting, Deployments keep running). Delete them manually (`kubectl delete`), then confirm the Application is clean.

Related: [applicationset-safety.md](applicationset-safety.md), [job-sync-hooks.md](job-sync-hooks.md).
