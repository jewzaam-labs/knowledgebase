# OOMKilled containers, child processes and restart loops

Observed on a k3s cluster running a worker container that spawned a memory-hungry child process (`solve-field`).

- Recent kubelets with cgroup v2 kill every process of the container when it is OOMKilled (the cgroup's oom group). A runaway child therefore takes the parent worker down too, not only the child.
- A job queue that requeues jobs in state "running" at start turns this into a crash loop: the requeued job runs again and is killed again. `kubectl describe pod` shows the container restarting with `BackOff`, and `Last State: Terminated`, `Reason: OOMKilled`.
- An `emptyDir` survives container restarts within the pod (leftover job folders are still there) but not pod replacement.
- A container-level OOM restarts only that container; the other containers of the pod stay Ready.
