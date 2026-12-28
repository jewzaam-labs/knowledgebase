# Argo CD Without Prune Leaves Removed Objects Live

An Argo CD Application without `syncPolicy.automated.prune` (or a sync that omits prune) does not delete live objects whose manifests were removed from git. The objects stay in the cluster and stay active (rules keep alerting, Deployments keep running). Delete them manually (`kubectl delete`), then confirm the Application is clean.

Related: [applicationset-safety.md](applicationset-safety.md), [job-sync-hooks.md](job-sync-hooks.md).

## A stuck sync operation blocks newer revisions

An automated sync operation that waits for an unhealthy Deployment stays `Running`, and newer git revisions queue behind it. A fix that lives in a newer revision can then never apply. Observed: a NetworkPolicy the crash-looping pod needed was in a newer revision. Terminate the operation (`argocd app terminate-op <app>`, or remove `/operation` from the Application), and the newer revision syncs.

A crash-looping pod also keeps its CrashLoopBackOff timer (up to 5 minutes); deleting the pod restarts it immediately.
