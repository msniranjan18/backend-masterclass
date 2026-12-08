# Kubernetes Debugging Field Guide: Errors, Mishaps and Fixes

**A runbook for the Kubernetes failures you will actually meet: how to localise them, prove the cause, fix them, and prevent the repeat.**

*(Interpreted "kis related" as "K8s related". Companion to `docker-debug.md` for the container layer and `kubernetes-advance.md` for the internals this guide leans on.)*

---

## How to use this guide

Every scenario follows the same shape: **Symptom** (what you see), **Why** (the mechanism, so you can reason about variants), **Diagnose** (commands that confirm or kill a hypothesis), **Fix**, **Prevent**. Read Part 1 once; afterwards jump by symptom through the index in Part 2.

**Honesty note.** The commands and behaviours come from documented Kubernetes behaviour and common operational practice. They were **not run against a live cluster while writing** (none was available). Behaviour that varies by release or distribution is tagged **(verify)**. Destructive commands (force delete, finalizer removal, `--grace-period=0`, node drains) are marked; read them twice before running in production.

**Assumed baseline:** Kubernetes 1.30-1.35 era, containerd runtime, cgroup v2, a CNI plugin, `kubectl` with cluster-admin for diagnosis. Managed services (EKS/GKE/AKS) hide the control plane: the Part 8 checks then become "read the provider's control-plane logs/metrics and open a ticket".

---

# Part 1. Method

## 1.1 The three questions

```
   user ---kubectl---> API server ---> etcd                       CONTROL PLANE  (accepts, stores, schedules, reconciles)
                         |  ^
          controllers ---+  +--- scheduler                        "Did my object get accepted and acted upon?"
                         |
                      kubelet (node) ---> containerd ---> runc    NODE           "Did the pod start and stay up on its node?"
                         |
                  CNI / CSI / kube-proxy / CoreDNS                PLUMBING       "Can it talk to things, and mount things?"
                         |
                      your containers                             WORKLOAD       "Is the app itself correct?"
```

Every incident belongs to one band first. The pod's `status` and its **events** tell you which:

| Pod state | Band | Meaning |
|---|---|---|
| `Pending`, no node assigned | control plane (scheduler) | Nobody has found it a node |
| `Pending`/`ContainerCreating`, node assigned | node + plumbing | kubelet is stuck on image, volume, CNI or secrets |
| `CrashLoopBackOff`, `Error`, `OOMKilled` | workload / resources | It started and died |
| `Running` but not `Ready` | workload / probes | App up, readiness failing |
| `Running`, `Ready`, but unreachable | plumbing | Service, DNS, NetworkPolicy, Ingress |
| `Terminating` forever | node or finalizers | Something refuses to let go |

## 1.2 The first-five-minutes triage (read-only)

```bash
# What is wrong, cluster-wide, right now?
kubectl get nodes -o wide
kubectl get pods -A --field-selector=status.phase!=Running,status.phase!=Succeeded
kubectl get events -A --sort-by=.lastTimestamp | tail -40
kubectl get events -A --field-selector type=Warning --sort-by=.lastTimestamp | tail -40

# Control plane health
kubectl get --raw='/readyz?verbose' | tail -20
kubectl get --raw='/livez?verbose'  | tail -20
kubectl get componentstatuses 2>/dev/null   # deprecated; prefer /readyz
kubectl -n kube-system get pods -o wide

# One broken pod, in the order that finds causes fastest
kubectl describe pod P -n NS            # read the EVENTS block at the bottom first, then State / Last State / Conditions
kubectl logs P -n NS -c C               # current container
kubectl logs P -n NS -c C --previous    # the crashed instance (what you want for CrashLoopBackOff)
kubectl get pod P -n NS -o yaml         # status.containerStatuses[*].lastState.terminated {exitCode, reason}
```

`describe` events are kept only about an hour by default; if you arrive late, the evidence may be gone, so **capture first** (`kubectl get pod P -o yaml > P.yaml`, `describe`, logs) before restarting or deleting.

## 1.3 Debugging containers that have no tools

```bash
# Ephemeral debug container sharing the target's namespaces (GA since 1.25); no restart, no image change
kubectl debug -it POD -n NS --image=nicolaka/netshoot --target=CONTAINER
# Debug a COPY of the pod (change command, image, or drop probes) without touching the original
kubectl debug POD -n NS -it --copy-to=POD-debug --container=C --image=busybox -- sh
# Shell on a NODE (privileged pod, host filesystem under /host)
kubectl debug node/NODE -it --image=ubuntu
chroot /host                                                 # then: journalctl -u kubelet, crictl ps, df -h

kubectl exec -it POD -- sh                                   # when the image has a shell
kubectl port-forward svc/NAME 8080:80                        # reach a Service without Ingress in the way
kubectl run dbg --rm -it --image=nicolaka/netshoot --restart=Never -- bash    # a throwaway pod in the SAME namespace
```

## 1.4 Who and what can I do? (RBAC and identity)

```bash
kubectl auth whoami                                  # recent versions (verify) ; otherwise: kubectl config view --minify
kubectl auth can-i create deployments -n NS
kubectl auth can-i get secrets -n NS --as=system:serviceaccount:NS:SA
kubectl api-resources --verbs=list --namespaced -o name   # every kind in play
kubectl explain pod.spec.containers.resources         # schema and docs for any field, from the live API
```

## 1.5 Safe change habits

```bash
kubectl diff -f manifest.yaml                         # what WOULD change
kubectl apply --dry-run=server -f manifest.yaml       # runs real validation + admission, changes nothing
kubectl rollout history deploy/X ; kubectl rollout undo deploy/X [--to-revision=N]
kubectl get deploy X -o yaml > backup-X.yaml          # snapshot before surgery
```

---

# Part 2. Symptom index

| Symptom | Go to |
|---|---|
| `Pending` / `FailedScheduling` | 3.1 |
| `ImagePullBackOff` / `ErrImagePull` | 3.2 |
| `CrashLoopBackOff` | 3.3 |
| `OOMKilled` / exit 137 | 3.4 |
| `CreateContainerConfigError` / `CreateContainerError` | 3.5 |
| `ContainerCreating` stuck | 3.6 |
| `Init:` states stuck/failing | 3.7 |
| Pod `Evicted` | 3.8 |
| `Terminating` forever | 3.9 |
| Running but never Ready / probe failures | 3.10 |
| Deployment rollout stuck / wrong replicas | 4.1 |
| "field is immutable" | 4.2 |
| HPA shows `<unknown>` / won't scale | 4.3 |
| Job / CronJob not running or running twice | 4.4 |
| StatefulSet stuck | 4.5 |
| DaemonSet pods missing on some nodes | 4.6 |
| `exceeded quota` / LimitRange / PodSecurity rejects | 4.7 |
| Service has no endpoints / connection refused | 5.1 |
| DNS failures | 5.2 |
| NetworkPolicy blocks traffic | 5.3 |
| Ingress 404/502/503/504 | 5.4 |
| LoadBalancer `<pending>` | 5.5 |
| Resets / errors during deploys | 5.6 |
| MTU, conntrack, kube-proxy | 5.7 |
| PVC `Pending` | 6.1 |
| `Multi-Attach error` | 6.2 |
| Mount/permission/subPath problems | 6.3 |
| Node `NotReady` | 7.1 |
| Node pressure (disk/memory/PID) | 7.2 |
| Drain stuck | 7.3 |
| Certificates expired | 8.1 |
| API server slow / 429 / etcd errors | 8.2 |
| Admission webhook blocks everything | 8.3 |
| Namespace/CRD stuck `Terminating` | 8.4 |
| `Forbidden`, token and kubeconfig problems | 9.x |
| Helm failures | 10.1 |
| Upgrade breakage / deprecated APIs | 10.2 |
| Autoscaler won't add nodes | 10.3 |
| "I deleted the wrong thing" | 11 |

---

# Part 3. Pod lifecycle

## 3.1 `Pending` and `FailedScheduling`

**Symptom.** Pod stays `Pending`; `spec.nodeName` empty; event `0/N nodes are available: ...`.

**Why.** The scheduler runs filters per node and reports a **count per failed reason**. The event is the diagnosis; you just have to read it.

```
 0/12 nodes are available: 3 node(s) had untolerated taint {dedicated: gpu},
                           5 Insufficient cpu, 2 node(s) didn't match Pod's node affinity/selector,
                           2 node(s) had volume node affinity conflict.     (each node counted under ONE reason)
```

```bash
kubectl describe pod P | sed -n '/Events:/,$p'
kubectl get pod P -o jsonpath='{.spec.nodeSelector}{"\n"}{.spec.tolerations}{"\n"}{.spec.affinity}{"\n"}'
kubectl describe node N | sed -n '/Allocated resources:/,/Events:/p'      # requests vs allocatable (NOT live usage)
kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints,CPU:.status.allocatable.cpu,MEM:.status.allocatable.memory,PODS:.status.allocatable.pods
```

| Reason in the event | Cause | Fix |
|---|---|---|
| `Insufficient cpu` / `memory` | Sum of **requests** on every node leaves too little, even if real usage is low | Right-size requests (look at real p95 usage), add nodes, or let the autoscaler add (10.3) |
| `Too many pods` | Per-node pod cap (kubelet `maxPods`, default 110, or a CNI IP limit like ENI-based) | More nodes, raise limits where the CNI allows |
| `untolerated taint` | Node tainted (control-plane, GPU pool, `not-ready`, `unschedulable`) | Add toleration, or schedule elsewhere |
| `didn't match Pod's node affinity/selector` | Label typo, label missing on nodes | `kubectl get nodes --show-labels`; fix selector or label nodes |
| `didn't match pod anti-affinity rules` | Hard anti-affinity with more replicas than nodes/zones | Use `topologySpreadConstraints` with `whenUnsatisfiable: ScheduleAnyway`, or soft anti-affinity |
| `didn't satisfy existing pods anti-affinity` / `topology spread constraints` | `maxSkew` unsatisfiable | Loosen skew or add capacity in the lagging zone |
| `volume node affinity conflict` | The PV lives in a zone with no capacity for this pod | 6.1 |
| `unbound immediate PersistentVolumeClaims` | PVC itself is Pending | 6.1 |
| `node(s) were unschedulable` | Cordoned | `kubectl uncordon` after maintenance |
| `Preemption is not helpful` | Even evicting lower-priority pods wouldn't make room | Capacity or constraint problem |
| No event at all | Scheduler down/not leading, or a custom `schedulerName` that doesn't exist | `kubectl -n kube-system get lease kube-scheduler -o yaml`; check `spec.schedulerName` |

**Prevent.** Requests set from measurement; PriorityClasses for what may preempt what; capacity alerts on **requested/allocatable**, not only on usage.

## 3.2 `ImagePullBackOff` / `ErrImagePull`

**Why.** The kubelet asks the runtime to pull; on failure it retries with exponential back-off (`ErrImagePull` is the attempt, `ImagePullBackOff` the waiting).

```bash
kubectl describe pod P | grep -A8 -i 'failed to pull\|pull'
kubectl get pod P -o jsonpath='{.spec.containers[*].image}{"\n"}{.spec.imagePullSecrets}{"\n"}'
# Test the pull from the NODE with the runtime the kubelet uses
kubectl debug node/N -it --image=ubuntu    # chroot /host ; crictl pull <image>
```

| Message | Cause | Fix |
|---|---|---|
| `manifest unknown` / `not found` | Wrong tag or repo name | Fix reference; verify the tag exists |
| `no match for platform in manifest` / `exec format error` later | Image lacks this node's architecture (amd64 vs arm64) | Multi-arch build; `nodeSelector: kubernetes.io/arch` |
| `unauthorized` / `denied` / `pull access denied` | Private registry without credentials, or secret in the **wrong namespace** | `kubectl create secret docker-registry regcred ... -n NS` and reference in `imagePullSecrets` or the ServiceAccount; secrets are namespaced |
| `toomanyrequests` | Registry rate limit on shared node egress IPs | Authenticate, use a pull-through cache/mirror, copy base images to your own registry |
| `x509: certificate signed by unknown authority` | Registry CA not trusted by node runtime | Distribute the CA to nodes (containerd `certs.d` / host trust store) |
| `i/o timeout`, `dial tcp ... connection refused` | Node egress/DNS/proxy | Test from the node; NAT/firewall; proxy env for the runtime service |
| Works on some nodes only | Node-local credentials/cache differ, or one subnet lacks egress | Compare nodes; fix the odd one |

`imagePullPolicy: IfNotPresent` plus a **mutable tag** (`latest`, reused `v1`) means different nodes run different content. Use immutable tags or digests.

## 3.3 `CrashLoopBackOff`

**Symptom/Why.** The container starts and exits (or is killed); the kubelet restarts it with back-off that **doubles from about 10 s up to 5 minutes** and resets after the container has run cleanly for ~10 minutes. Newer releases make the back-off shorter/configurable behind feature gates **(verify)**. The status is a *symptom label*, never a cause.

```bash
kubectl get pod P -o jsonpath='{range .status.containerStatuses[*]}{.name}{" restarts="}{.restartCount}{" last="}{.lastState.terminated.reason}{" exit="}{.lastState.terminated.exitCode}{"\n"}{end}'
kubectl logs P -c C --previous --tail=200
kubectl describe pod P | sed -n '/Last State/,/Ready/p'
kubectl debug P -it --copy-to=P-debug --container=C -- sh          # same pod, shell instead of the crashing command
```

Decode by **exit code** and **reason**:

| Exit / reason | Meaning | Look at |
|---|---|---|
| 1, 2 | App error | `--previous` logs; missing env/config/secret, bad flags, DB unreachable |
| 0 | Exited successfully | Process is a one-shot run in a Deployment: use a Job, or fix the command (a shell script that ends) |
| 126 / 127 | Not executable / not found | Wrong `command`/entrypoint, missing binary, CRLF in script, glibc binary on Alpine |
| 137 + `OOMKilled` | Memory limit hit | 3.4 |
| 137 without OOM | Liveness probe kill or `SIGKILL` after grace period | Events show `Liveness probe failed ... Killing`; 3.10 |
| 139 | Segfault | Native lib/CPU feature mismatch; core dump |
| 143 | SIGTERM | Evicted/preempted/deleted, or the app crashed on SIGTERM in a rollout |
| `Error` with no logs | Died before logging | Run the same image with a shell via `kubectl debug --copy-to` |

Frequent root causes in practice: dependency not yet ready and the app does not retry (fix the app with backoff; use readiness, not sleep hacks); wrong **config key** mounted; secrets absent; **`readOnlyRootFilesystem: true`** with an app that writes `/tmp` (add an `emptyDir` at `/tmp`); wrong UID can't write the volume (6.3); liveness probe too aggressive for slow start (use `startupProbe`).

## 3.4 `OOMKilled` (exit 137)

**Why.** `resources.limits.memory` becomes the cgroup `memory.max`; exceeding it OOM-kills the container. It is **not** gradual: no signal for cleanup. Separately, a node-wide shortage causes the **kubelet to evict** pods (3.8) or the kernel to OOM-kill by `oom_score_adj` (BestEffort first, Guaranteed last).

```bash
kubectl get pod P -o jsonpath='{.status.containerStatuses[0].lastState.terminated}{"\n"}'     # reason: OOMKilled
kubectl top pod P --containers                                  # needs metrics-server; shows working set
# Prometheus: container_memory_working_set_bytes / kube_pod_container_resource_limits{resource="memory"}
# On the node: dmesg -T | grep -i 'killed process'   (shows the cgroup that was killed)
```

Fix: raise the limit to measured peak plus margin; or fix the leak (heap profile). Make runtimes limit-aware: Go `GOMEMLIMIT` ~90% of the limit; JVM `-XX:MaxRAMPercentage` (leave room for off-heap); Node `--max-old-space-size`. Set memory **request == limit** for critical pods (Guaranteed QoS, last to be killed under node pressure). Don't set limits far above requests everywhere: it overcommits the node and turns one noisy pod into several evictions.

## 3.5 `CreateContainerConfigError` and `CreateContainerError`

| Error text | Cause | Fix |
|---|---|---|
| `configmap "x" not found` / `secret "x" not found` | Referenced object missing, wrong name or namespace | Create it, or mark the reference `optional: true` if truly optional |
| `couldn't find key K in ConfigMap/Secret` | Key typo | Compare `kubectl get cm x -o yaml` keys with the reference |
| `container has runAsNonRoot and image will run as root` | `securityContext.runAsNonRoot: true` and image `USER` is root/unset | Set `runAsUser` to a numeric non-zero UID or build the image with a numeric `USER` |
| `failed to create containerd task ... executable file not found` | Bad `command`/`args` | Fix; remember `command` overrides ENTRYPOINT and `args` overrides CMD |
| `failed to reserve container name ... already in use` | Runtime state glitch after a kubelet/containerd crash | Delete the pod; if persistent, restart containerd on that node |
| `no command specified` | Image has no ENTRYPOINT/CMD and pod gives none | Provide `command` |

## 3.6 `ContainerCreating` stuck

The sandbox exists or is being built; something the kubelet needs before starting containers is not ready. The **events** name it:

```
 FailedMount            "MountVolume.SetUp failed ... configmap/secret/pvc not found / timed out waiting for the condition"   -> 6.x
 FailedCreatePodSandBox "network plugin ... failed to set up pod network" / "failed to allocate for range"                   -> CNI
 FailedAttachVolume     "Multi-Attach error" / cloud API error                                                                -> 6.2
 Pulling image          (slow, large image or throttled registry)                                                              -> 3.2
```

CNI failures: `kubectl -n kube-system get pods -o wide | grep -E 'calico|cilium|flannel|aws-node|kube-router'` (is the CNI DaemonSet pod on that node healthy?), its logs, and **IP exhaustion** (`failed to allocate for range 0: no IP addresses available in range set`): the node's pod CIDR or the VPC subnet ran out. Fix: bigger CIDR/prefix delegation, fewer pods per node, clean leaked allocations (restart the CNI agent), or more nodes.

## 3.7 Init containers

`Init:0/2` means the first of two is running/waiting; `Init:Error` / `Init:CrashLoopBackOff` means one failed.

```bash
kubectl logs P -c INIT_NAME [--previous]
kubectl get pod P -o jsonpath='{.status.initContainerStatuses[*].state}{"\n"}'
```

Init containers run **sequentially, each to completion**; any failure restarts the whole sequence (per `restartPolicy`). Typical: a `wait-for-db` loop that never succeeds because of DNS/NetworkPolicy (5.x), a migration that fails, an init waiting on a Service whose pods need this pod. Sidecar-style init containers (`restartPolicy: Always`, GA around 1.33 **(verify)**) are *not* required to exit; a stuck one blocks later init containers until its startup probe passes.

## 3.8 `Evicted` pods

**Why.** The kubelet evicts pods when a node crosses an eviction threshold. Defaults: `memory.available < 100Mi`, `nodefs.available < 10%`, `imagefs.available < 15%`, `nodefs.inodesFree < 5%`. Victims are chosen by QoS and by usage over requests (BestEffort and over-request Burstable first).

```bash
kubectl get pods -A --field-selector=status.phase=Failed | grep Evicted
kubectl get pod P -o jsonpath='{.status.reason}{" - "}{.status.message}{"\n"}'     # names the signal
kubectl describe node N | grep -A6 Conditions                                      # MemoryPressure / DiskPressure / PIDPressure
```

Evicted pods remain as `Failed` records until garbage-collected (`kubectl delete pods -A --field-selector=status.phase=Failed` is safe cleanup). The fix is on the node: 7.2. Prevent with accurate requests, `ephemeral-storage` requests/limits, and node `--kube-reserved/--system-reserved`.

## 3.9 `Terminating` forever

```
 DELETE pod -> deletionTimestamp set -> kubelet sends SIGTERM -> waits terminationGracePeriodSeconds -> SIGKILL
                -> volumes unmounted -> kubelet reports -> pod removed from API  (finalizers must also be empty)
```

Blockers, in order of likelihood:

1. **Node is `NotReady`/gone**: nobody can confirm the containers stopped. The pod waits (StatefulSets deliberately never auto-replace in this case).
2. **A finalizer** on the pod whose owner controller is broken: `kubectl get pod P -o jsonpath='{.metadata.finalizers}'`.
3. **Process won't die** (uninterruptible `D` state on a hung NFS/iSCSI volume) or the app ignores SIGTERM and the grace period is huge.
4. **Volume unmount stuck**: kubelet logs.

```bash
kubectl get pod P -o wide ; kubectl get node $(kubectl get pod P -o jsonpath='{.spec.nodeName}')
kubectl describe pod P | tail -20
```

**Force delete is a last resort and can cause split-brain for StatefulSets/RWO volumes**, because it removes the API object without proof the process is dead:

```bash
kubectl delete pod P --grace-period=0 --force          # DESTRUCTIVE: only after confirming the node/process is truly gone
kubectl patch pod P --type=merge -p '{"metadata":{"finalizers":null}}'   # DESTRUCTIVE: skips the finalizer owner's cleanup
```

Fix the cause first (bring the node back, repair the controller, reboot a node with hung mounts). Prevent with sane `terminationGracePeriodSeconds` and SIGTERM handling.

## 3.10 Running but not Ready; probe failures

```bash
kubectl describe pod P | grep -E 'Liveness|Readiness|Startup|Unhealthy|probe failed'
kubectl get pod P -o jsonpath='{.status.conditions}' | jq .
kubectl get endpointslices -l kubernetes.io/service-name=SVC -o yaml | grep -B2 -A6 notReady
```

| Probe | Failure effect | Common mistake | Fix |
|---|---|---|---|
| startup | Restart | Missing, so slow boots are killed by liveness | Add `startupProbe` with generous `failureThreshold x periodSeconds` |
| readiness | Removed from Service endpoints, **no restart** | Depends on downstream services: a DB blip makes *all* pods unready at once | Check only "can I serve now" locally |
| liveness | **Restart** | Checks dependencies, or too tight `timeoutSeconds`, so load spikes cause restart storms | Liveness = "process is wedged"; loose thresholds; never include external deps |

Probe hits the wrong port/path, uses `localhost` while the app binds a pod IP only, HTTPS vs HTTP mismatch, auth required on the health path (use an unauthenticated health endpoint), and CPU throttling making the handler time out (`container_cpu_cfs_throttled_periods_total`): all show as `Unhealthy` events with the probe's error text. Test from a debug container: `curl -v http://POD_IP:PORT/health`.

---

# Part 4. Workloads and policy

## 4.1 Deployment rollout stuck

```bash
kubectl rollout status deploy/D ; kubectl get rs -l app=D ; kubectl describe deploy D | sed -n '/Conditions/,$p'
kubectl get pods -l app=D -o wide
```

A rolling update moves pods between the old and new ReplicaSet within `maxSurge`/`maxUnavailable` (default 25%/25%). It **stalls when new pods never become Ready**: the old ones are kept (good), the new ones are the thing to debug (3.1-3.10). `progressDeadlineSeconds` (600 s) only flips the condition `Progressing=False reason=ProgressDeadlineExceeded`; it does **not** roll back.

```bash
kubectl rollout undo deploy/D                 # back to the previous ReplicaSet
kubectl rollout history deploy/D --revision=3 # inspect a revision (revisionHistoryLimit default 10)
```

Other causes: ResourceQuota blocks the surge pods (4.7), no capacity for the surge (3.1), PDB irrelevant to rollouts (it governs evictions), `maxUnavailable: 0` with `maxSurge: 0` (invalid), hash-collision rarities, `paused: true` left on (`kubectl rollout resume`). "Wrong replica count" after a manual `kubectl scale` while an HPA owns replicas: the HPA overrides you, so remove `replicas:` from the manifest when using HPA.

## 4.2 `field is immutable`

Examples: Deployment/StatefulSet `spec.selector`, Job `spec.template`, Service `clusterIP`, PVC `storageClassName`, many StatefulSet fields (except replicas, template, updateStrategy, minReadySeconds, persistentVolumeClaimRetentionPolicy...). Apply fails with `Invalid value ... field is immutable`.

Fix: delete and recreate the object. To keep Pods running while replacing a controller: `kubectl delete deploy D --cascade=orphan` then apply the new one (the new controller adopts pods only if the selector and labels match; otherwise they are orphaned strays). For a StatefulSet, `--cascade=orphan` keeps pods **and PVCs**. Prevent: treat selectors as permanent identity; keep labels stable.

## 4.3 HPA: `<unknown>` metrics or no scaling

```bash
kubectl get hpa ; kubectl describe hpa H | sed -n '/Conditions/,$p'
kubectl top pods ; kubectl get apiservice v1beta1.metrics.k8s.io
kubectl -n kube-system logs deploy/metrics-server --tail=50
```

| Condition / event | Cause | Fix |
|---|---|---|
| `unable to get metrics for resource cpu` / `FailedGetResourceMetric` | metrics-server missing/unhealthy, `APIService` unavailable, kubelet TLS (`--kubelet-insecure-tls` only for dev) | Fix metrics-server; check network from it to kubelets (port 10250) |
| `missing request for cpu` | HPA utilisation is **relative to requests**; the pod has none | Set requests |
| Never scales down | Stabilisation window (default 300 s) and tolerance (10%) | Expected; tune `behavior.scaleDown` |
| Scales up but pods Pending | No capacity | 3.1 / 10.3 |
| Flapping | Metric noisy or target too tight | Wider tolerance/`behavior` policies; use a smoother metric |

Utilisation math: `desired = ceil(current * currentMetric/target)`. CPU HPA plus a CPU **limit** that throttles can make utilisation look saturated while latency is bad; look at throttling.

## 4.4 Jobs and CronJobs

```bash
kubectl get cronjob C ; kubectl get jobs --sort-by=.metadata.creationTimestamp | tail
kubectl describe cronjob C | sed -n '/Events/,$p'
kubectl describe job J ; kubectl logs job/J
```

| Symptom | Cause | Fix |
|---|---|---|
| CronJob never fires | `suspend: true`; wrong schedule/timezone (controller uses the controller-manager's zone unless `spec.timeZone` is set, GA ~1.27); invalid cron | Fix spec |
| "missed start time" / skipped runs | Controller was down or the job could not start within `startingDeadlineSeconds` | Set a sensible deadline; ensure the controller-manager is healthy |
| Overlapping runs | `concurrencyPolicy: Allow` (default) and runs longer than the interval | `Forbid` or `Replace` |
| Job retries forever / "BackoffLimitExceeded" | Pod fails; `backoffLimit` (default 6) exhausted, delay doubles | Fix the failure; `restartPolicy: OnFailure|Never` is required (not Always) |
| Completed jobs pile up | Default retention keeps history | `ttlSecondsAfterFinished`, `successfulJobsHistoryLimit` |
| Job pod `Completed` but "Failed" overall | Sidecar (mesh proxy) never exits | Native sidecars (init container with `restartPolicy: Always`) or have the proxy shut down on completion |
| Job runs twice | At-least-once semantics (node loss, retries) | Make work idempotent |

## 4.5 StatefulSet stuck

- Pod `N` not Ready blocks `N+1` under the default `OrderedReady` policy: debug the lowest-ordinal unready pod. `podManagementPolicy: Parallel` removes the ordering when the app doesn't need it.
- Pod on a dead node stays `Terminating` and **is not replaced**, by design (at-most-one semantics). Fix the node or confirm it is gone before force-deleting (3.9).
- PVCs are **not** deleted with the StatefulSet by default (retention policy configurable). A re-created StatefulSet reattaches old PVCs by name.
- `updateStrategy.rollingUpdate.partition` left non-zero silently holds back updates.
- A bad revision stuck unready: the controller will not roll forward or back by itself; `kubectl rollout undo statefulset/S` or fix and re-apply, then delete the stuck pod so it picks up the new template.

## 4.6 DaemonSet pods missing on some nodes

DaemonSet pods are scheduled by the default scheduler with node affinity per node, so **taints, nodeSelector and resources all still apply**. Missing on control-plane/tainted nodes: add tolerations. Missing on a full node: DaemonSet pods are not exempt from capacity; give them a high `priorityClassName` (system-node-critical for infra agents) so they can preempt. `kubectl get ds D -o wide` shows desired/current/ready; `kubectl describe ds D` events say why.

## 4.7 Quota, LimitRange and Pod Security rejections

```
 Error creating: pods "x" is forbidden: exceeded quota: compute-quota, requested: requests.cpu=500m, used: 3.8, limited: 4
 Error creating: pods "x" is forbidden: failed quota: q: must specify limits.cpu,limits.memory
 pods "x" is forbidden: violates PodSecurity "restricted:latest": allowPrivilegeEscalation != false, runAsNonRoot != true, seccompProfile ...
```

```bash
kubectl describe resourcequota -n NS ; kubectl describe limitrange -n NS
kubectl get ns NS --show-labels | tr ',' '\n' | grep pod-security
kubectl get events -n NS --field-selector reason=FailedCreate     # the ReplicaSet/controller records the rejection, NOT the pod (no pod exists)
```

A rejected Deployment shows **0 pods and no pod events**: look at the **ReplicaSet** events (`kubectl describe rs`). Fix by raising quota, adding requests/limits (a compute quota *requires* them unless a LimitRange injects defaults), or by making the pod comply with the namespace's Pod Security level (`runAsNonRoot`, `allowPrivilegeEscalation: false`, `capabilities.drop: [ALL]`, `seccompProfile: RuntimeDefault`). Don't weaken the namespace label to "fix" a pod without understanding the finding (PSP was removed in 1.25; Pod Security Admission replaced it).

---

# Part 5. Networking

## 5.0 Mental model

```
 pod A --> Service ClusterIP (virtual) --> kube-proxy rules (iptables/nft/IPVS) on A's node --DNAT--> pod B IP (via CNI overlay/routed)
   |            ^
   | name -> CoreDNS (kube-dns Service) resolves  svc.ns.svc.cluster.local -> ClusterIP
   +--> NetworkPolicy (enforced by the CNI) may drop packets at pod ingress/egress
 Endpoints for a Service = pods that MATCH its selector AND are Ready  (published as EndpointSlices)
 External: Ingress/Gateway controller (a pod) -> Service -> pods ;  Service type=LoadBalancer -> cloud LB -> NodePort -> pods
```

Debug **hop by hop from the destination backwards**: is the app listening, are there endpoints, does the Service route, does DNS resolve, does a policy allow it, does the ingress point at the right place.

## 5.1 Service has no endpoints / connection refused

```bash
kubectl get svc S -o wide ; kubectl get endpointslices -l kubernetes.io/service-name=S
kubectl get pods -l "$(kubectl get svc S -o jsonpath='{.spec.selector}' | jq -r 'to_entries|map("\(.key)=\(.value)")|join(",")')" -o wide
kubectl describe svc S | grep -E 'Selector|Port|TargetPort|Endpoints'
# From a debug pod in the same namespace
kubectl run dbg --rm -it --image=nicolaka/netshoot --restart=Never -- bash
#   curl -v http://POD_IP:TARGETPORT/     (pod directly)   then   curl -v http://S.NS.svc:PORT/   (through the Service)
```

| Finding | Cause | Fix |
|---|---|---|
| Endpoints empty | Selector matches no pods (label typo, wrong namespace) | Align `spec.selector` with pod labels |
| Endpoints show pods under `notReadyAddresses` | Readiness failing | 3.10 |
| Endpoints exist, connection refused | `targetPort` wrong, or app listening on `127.0.0.1` inside the pod | Bind `0.0.0.0`; fix `targetPort` (can be a **named** port) |
| Works by pod IP, not by Service IP | kube-proxy not running/synced on the client's node; stale rules | `kubectl -n kube-system get pods -l k8s-app=kube-proxy -o wide`, its logs; restart kube-proxy |
| Works from some nodes only | CNI/overlay issue between those nodes; firewall on VXLAN/Geneve/BGP ports | Node-to-node connectivity on the CNI's ports |
| Headless Service returns pod IPs | `clusterIP: None` by design | Client-side balancing |
| Pod can't reach **its own** Service (hairpin) | CNI hairpin mode off | Enable hairpin (CNI setting), or call `localhost` |

## 5.2 DNS

```bash
kubectl run dnsutils --rm -it --image=registry.k8s.io/e2e-test-images/agnhost:2.39 --restart=Never -- nslookup kubernetes.default
kubectl exec POD -- cat /etc/resolv.conf                     # nameserver = kube-dns ClusterIP ; search domains ; ndots:5
kubectl -n kube-system get pods -l k8s-app=kube-dns -o wide ; kubectl -n kube-system logs -l k8s-app=kube-dns --tail=50
kubectl -n kube-system get cm coredns -o yaml
kubectl -n kube-system top pods -l k8s-app=kube-dns
```

| Symptom | Cause | Fix |
|---|---|---|
| `NXDOMAIN` for a Service | Wrong namespace in the name (`svc.other-ns`), or Service/Endpoints missing | Use `svc.ns` FQDN |
| `SERVFAIL`/timeouts for everything | CoreDNS pods down, or the node can't reach them (CNI/policy) | Restart/inspect CoreDNS; check kube-dns Service endpoints |
| CoreDNS crash-loops with `Loop ... detected` | Node's `resolv.conf` points at a loopback stub (`127.0.0.53`), CoreDNS forwards to itself | Point kubelet `--resolv-conf` at `/run/systemd/resolve/resolv.conf`, or set CoreDNS `forward` to real upstreams |
| Intermittent 5 s delays | conntrack race on UDP, or each name tried with 4+ search suffixes (`ndots:5`) | Use FQDNs with trailing dot, lower `ndots` via `dnsConfig`, NodeLocal DNSCache |
| External names fail, internal work | Upstream forwarder unreachable/NetworkPolicy blocks egress to DNS | Allow UDP/TCP 53 egress to kube-dns (and upstreams) |
| Slow under load | CoreDNS CPU-throttled, no autoscaling | Raise requests/limits, scale replicas (cluster-proportional-autoscaler), enable caching |

## 5.3 NetworkPolicy

Policies are **additive allow-lists**: a pod selected by *any* policy for a direction becomes deny-by-default for that direction, and only listed traffic is allowed. They are enforced by the CNI (plain flannel does not enforce them: creating a policy silently does nothing).

```bash
kubectl get netpol -A ; kubectl describe netpol -n NS
kubectl get pod P --show-labels                    # does the policy's podSelector actually select it?
# Cilium: cilium monitor --type drop ; hubble observe --verdict DROPPED ; Calico: calicoctl, flow logs
```

Classic mistakes: a default-deny **egress** policy that forgets DNS (`to: kube-system, port 53 UDP+TCP`); `namespaceSelector` without `podSelector` allowing a whole namespace (or two selectors in one `from` item = AND, in separate items = OR); forgetting the health-check/kubelet source and ingress-controller namespace; policies referencing labels pods don't have; CIDR rules that don't account for Service NAT (policies match **post-DNAT pod IPs** on most CNIs). Bisect by temporarily applying an allow-all policy in a test namespace, never by deleting the production policy.

## 5.4 Ingress / Gateway: 404, 502, 503, 504

```bash
kubectl get ingress -A ; kubectl describe ingress I -n NS | sed -n '/Rules/,$p'
kubectl get ingressclass ; kubectl -n ingress-ns logs deploy/CONTROLLER --tail=100
kubectl get endpointslices -l kubernetes.io/service-name=BACKEND -n NS
```

| Code | Typical cause | Fix |
|---|---|---|
| 404 (default backend) | Host/path doesn't match any rule; wrong `ingressClassName` so **no controller** owns it; path type | Check host header (`curl -H 'Host: x' ...`), IngressClass, `pathType` |
| 503 | Backend Service has no Ready endpoints | 5.1 |
| 502 | Backend reset/closed connection: app crashed, keep-alive timeout mismatch (app closes idle connections sooner than the proxy reuses them), wrong protocol (HTTP vs HTTPS vs gRPC annotation) | Align timeouts (app keep-alive > proxy upstream keep-alive), set backend protocol |
| 504 | Request slower than proxy timeout | Raise proxy read timeout for that route; fix the slow call |
| 413 | Body larger than proxy limit | Raise body-size setting for that route |
| TLS errors | Secret in wrong namespace, cert/key mismatch, expired (cert-manager `Certificate`/`Order`/`Challenge` status) | `kubectl describe certificate,order,challenge -n NS` |

Platform note: the community **ingress-nginx** controller reached end of upstream maintenance in 2026 **(verify the date and your distro's plan)**; the successor path is **Gateway API** (`Gateway`, `HTTPRoute`; v1 GA) with a controller of your choice. For Gateway API, status lives on the objects: `kubectl describe gateway,httproute` shows `Accepted`/`ResolvedRefs` conditions that pinpoint cross-namespace `ReferenceGrant` problems.

## 5.5 `LoadBalancer` stuck `<pending>`

The cloud controller (or MetalLB/kube-vip on bare metal) allocates it. On bare metal with no LB implementation it **stays pending forever**. `kubectl describe svc S` events show cloud errors (quota, subnet tags missing, wrong annotations, IAM). On clouds: check the controller's logs (`cloud-controller-manager` or AWS LB Controller), subnet role tags, security groups, and quota. Quick alternative while fixing: `NodePort` + external LB, or `kubectl port-forward`.

## 5.6 Connection resets during deploys and scale-down

**Why.** Pod deletion triggers two **parallel** paths: (a) endpoint removal propagating to kube-proxy/ingress (takes 100s of ms to seconds), (b) `preStop` + SIGTERM to the container. If the app stops accepting immediately on SIGTERM, requests still routed to it fail.

Fix: `lifecycle.preStop: sleep 5-10` (or a drain hook), app handles SIGTERM by finishing in-flight work, `terminationGracePeriodSeconds` > preStop + drain, readiness fails first, `maxUnavailable: 0` for strict rollouts, and for long-lived connections (gRPC/WebSocket) tell clients to reconnect (GOAWAY). Add a PDB so voluntary disruptions don't take out all replicas at once.

## 5.7 MTU, conntrack, kube-proxy

- **MTU**: overlay encapsulation (VXLAN adds ~50 bytes) or a VPN shrinks the usable MTU. Symptom: pings and small requests work, large responses/TLS handshakes hang between nodes. Test `ping -M do -s <size>` between pods on different nodes; set the CNI MTU to underlay minus overhead.
- **conntrack**: `nf_conntrack: table full, dropping packet` in node `dmesg`. Check `sysctl net.netfilter.nf_conntrack_count/max`, raise max (kube-proxy `--conntrack-max-per-core`), reduce UDP churn (DNS caching), or use eBPF dataplanes.
- **kube-proxy**: `kubectl -n kube-system logs ds/kube-proxy`; mode (`iptables`/`ipvs`/`nftables`; nftables went GA around 1.33 **(verify)**). Huge Service counts make iptables mode slow to sync (`kubeproxy_sync_proxy_rules_duration_seconds`): move to IPVS/nftables/eBPF. Stale rules after a crash: restart the pod.

---

# Part 6. Storage

## 6.1 PVC stuck `Pending`

```bash
kubectl describe pvc C -n NS | sed -n '/Events/,$p' ; kubectl get sc ; kubectl get pv
kubectl -n kube-system get pods | grep -Ei 'csi|provisioner'          # driver controller + node plugin healthy?
```

| Event | Cause | Fix |
|---|---|---|
| `waiting for first consumer to be created before binding` | `volumeBindingMode: WaitForFirstConsumer` (intended) | Normal until a pod uses it; if the pod is Pending, debug the pod |
| `storageclass "x" not found` / no default class | Typo, or no default StorageClass | Create it or set the `storageclass.kubernetes.io/is-default-class` annotation |
| `failed to provision volume ... quota/permission` | Cloud IAM/quota/zone capacity | Provisioner logs; fix IAM, quota |
| Pre-provisioned PV won't bind | Capacity, accessModes, storageClass, or `claimRef` mismatch | Align fields; PV must be `Available` |
| `volume node affinity conflict` (pod Pending) | Zonal disk in a zone where the pod can't run | Let the PVC bind with `WaitForFirstConsumer`, or schedule in that zone |

## 6.2 `Multi-Attach error` / `volume is still in use`

**Why.** A ReadWriteOnce block volume can attach to one node. When a pod moves (node failure, drain, rolling update with the new pod on another node) the old attachment must be released first. If the old node is dead, the attach-detach controller waits (on the order of **6 minutes** before force-detach) **(verify per version)**; for `Recreate`-less rolling updates of a single-replica RWO workload, the new pod can land on a different node and hit this transiently.

```bash
kubectl describe pod P | grep -A4 -i 'multi-attach\|attach'
kubectl get volumeattachment | grep PV_NAME
```

Fix: wait, or confirm the old node is truly dead and delete the stale `VolumeAttachment`/pod (3.9 cautions); use `strategy: Recreate` for single-writer volumes; use `ReadWriteOncePod` for strict single-pod semantics (GA ~1.29 **(verify)**); use RWX storage when pods genuinely share.

## 6.3 Mount, permission and subPath problems

| Symptom | Cause | Fix |
|---|---|---|
| `Permission denied` writing the volume | Container UID ≠ volume owner | `securityContext.fsGroup`, `runAsUser`; CSI drivers with `fsGroupPolicy`; init container `chown` as a last resort. Large volumes with `fsGroup` get slow startups (recursive chown): use `fsGroupChangePolicy: OnRootMismatch` |
| ConfigMap/Secret change not visible | Env vars never update; **subPath mounts never update**; volume mounts update after kubelet sync (~1 min) | Restart pods on config change (checksum annotation, Reloader), avoid `subPath` for live-updated config |
| Secret mount fails | Secret missing, wrong namespace, or key typo | `kubectl get secret -n NS` |
| Volume expands but filesystem doesn't | `allowVolumeExpansion` false, or needs a pod restart for online fs resize on older drivers | Patch PVC size (only grows); check `kubectl describe pvc` conditions `FileSystemResizePending` |
| `Stale file handle` / hangs on NFS | Server restart/export change, hard mount blocking | Fix server/mount options; keep databases off NFS |
| PVC stuck `Terminating` | `kubernetes.io/pvc-protection` finalizer while a pod still uses it | Delete/stop the pod using it (`kubectl describe pvc` lists "Used By"); don't strip the finalizer while in use |
| Data gone after StatefulSet delete | Reclaim policy `Delete` on the StorageClass | Set PV `persistentVolumeReclaimPolicy: Retain` for important data; take backups/snapshots |

---

# Part 7. Nodes

## 7.1 Node `NotReady`

```
 kubelet --heartbeat--> Lease (kube-node-lease) + NodeStatus every ~10s(lease)/5m(status)
 node-lifecycle-controller: no heartbeat for node-monitor-grace-period (~40s) -> Ready=Unknown
   -> taints node.kubernetes.io/unreachable|not-ready:NoExecute -> pods evicted after tolerationSeconds (default 300s)
```

```bash
kubectl describe node N | sed -n '/Conditions/,/Addresses/p;/Events/,$p'
kubectl get lease -n kube-node-lease N -o yaml | grep renewTime
# On the node (ssh or kubectl debug node/N):
systemctl status kubelet containerd ; journalctl -u kubelet --since "30 min ago" | tail -100
df -h ; df -i ; free -m ; dmesg -T | tail -50
```

| Cause | Evidence | Fix |
|---|---|---|
| kubelet stopped/crashing | `systemctl status kubelet` | Read the log; bad config after upgrade, expired kubelet cert (8.1), missing CNI config |
| Container runtime down/hung | `crictl info` fails; kubelet "container runtime is down" | Restart containerd; investigate cause (disk full, D-state I/O) |
| `PLEG is not healthy` | kubelet log; relist taking >3 min | Too many containers, slow runtime/disk; restart runtime; capacity |
| Network partition to API server | kubelet log `connection refused/timeout`; node lease stale | Routing/firewall/LB; control-plane endpoint |
| Node out of resources | `MemoryPressure`/`DiskPressure` true | 7.2 |
| Clock skew | TLS errors, `x509: certificate has expired or is not yet valid` | Fix NTP/chrony on the node |
| Cloud instance gone/unhealthy | Provider console; instance status checks | Replace the node; the machine controller/ASG should recycle it |

Don't reboot reflexively: capture `journalctl`, `dmesg`, and `crictl ps -a` first. Cordon (`kubectl cordon N`) to stop new placements while investigating.

## 7.2 Node pressure: disk, memory, PID

```bash
kubectl describe node N | grep -E 'MemoryPressure|DiskPressure|PIDPressure' ; kubectl top node N
# On the node
df -h /var/lib/kubelet /var/lib/containerd ; df -i /var/lib/containerd
du -xh --max-depth=2 /var/lib/containerd /var/log/pods 2>/dev/null | sort -h | tail
crictl images | sort -k4 -h | tail ; crictl ps -a | wc -l
```

- **Disk**: image layers, container writable layers, **container logs** (`/var/log/pods`, rotated by kubelet `containerLogMaxSize` 10Mi x `containerLogMaxFiles` 5 per container by default), `emptyDir` volumes, core dumps. Image GC starts at `imageGCHighThresholdPercent` (85%) down to 80%; if still full, eviction. Fix: prune unused images (`crictl rmi --prune`), fix pods writing large `emptyDir`/ephemeral data (set `ephemeral-storage` limits), larger/separate disks for `/var/lib/containerd`.
- **Memory**: pods without limits balloon; system daemons starve. Set `--system-reserved`/`--kube-reserved`, memory requests=limits for critical pods.
- **PID**: a fork leak; set `podPidsLimit` (kubelet) and per-pod limits.
- **Inodes**: `df -i`; many small files in layers/`emptyDir`.

## 7.3 `kubectl drain` stuck

```bash
kubectl drain N --ignore-daemonsets --delete-emptydir-data --timeout=300s
kubectl get pdb -A ; kubectl describe pdb P -n NS
```

| Message | Cause | Fix |
|---|---|---|
| `Cannot evict pod as it would violate the pod's disruption budget` (loops) | PDB `minAvailable`/`maxUnavailable: 0` or a single replica, or pods of the PDB not Ready so allowed disruptions = 0 | Scale up first so the budget allows one disruption; set `maxUnavailable: 1`; fix unready pods |
| `cannot delete Pods not managed by ReplicationController, ReplicaSet, Job, DaemonSet or StatefulSet` | Bare pod | `--force` accepts losing it; better, wrap in a controller |
| `cannot delete Pods with local storage` | `emptyDir` data | `--delete-emptydir-data` if loss is acceptable |
| Pod `Terminating` forever during drain | 3.9 | Fix the blocker |

A PDB with `minAvailable: 100%` or `maxUnavailable: 0` makes the node undrainable and **blocks cluster upgrades**: reserve those for the rare cases you truly mean it.

---

# Part 8. Control plane

## 8.1 Certificate expiry (kubeadm and others)

**Symptom.** `Unable to connect to the server: x509: certificate has expired or is not yet valid`, kubelets can't talk to the API, components crash-loop after about a year.

```bash
kubeadm certs check-expiration                          # control-plane host (kubeadm clusters)
openssl x509 -noout -dates -in /etc/kubernetes/pki/apiserver.crt
kubectl config view --raw -o jsonpath='{.users[0].user.client-certificate-data}' | base64 -d | openssl x509 -noout -enddate
date -u                                                  # clock skew can look like expiry
```

Fix (kubeadm): `kubeadm certs renew all`, then **restart the control-plane static pods** (move manifests out of `/etc/kubernetes/manifests` and back, or restart kubelet) and update admin kubeconfig. Kubelet client certs rotate automatically when `rotateCertificates` is enabled and CSRs are approved: check `kubectl get csr`. Kubeadm renews certs during `kubeadm upgrade`, so regular upgrades avoid the cliff. Add an alert on `apiserver_client_certificate_expiration_seconds` and for CA/serving certs.

## 8.2 API server slow, 429s, etcd errors

```bash
kubectl get --raw='/readyz?verbose' ; kubectl get --raw /metrics | grep -E 'apiserver_request_duration_seconds_bucket|apiserver_flowcontrol_rejected|etcd_request_duration'
kubectl get --raw /debug/api_priority_and_fairness/dump_priority_levels
etcdctl endpoint status -w table ; etcdctl alarm list              # on a control-plane host with certs
```

| Signal | Meaning | Action |
|---|---|---|
| `etcdserver: request timed out` / high `etcd_disk_wal_fsync_duration_seconds` | Slow etcd disk or CPU starvation | Dedicated fast SSD/NVMe, no noisy neighbours |
| `mvcc: database space exceeded` / alarm NOSPACE | etcd DB hit its quota (default 2 GiB; often raised) | Find the growth (Events, Jobs, CRs), compact + defrag one member at a time, `etcdctl alarm disarm` |
| `429 Too Many Requests`, `rejected requests` | API Priority and Fairness shedding load | Find the abusive client (dump requests); fix controllers listing without `resourceVersion=0`; give flows their own priority level |
| Large `LIST` latency | Unpaginated cluster-wide lists (`kubectl get pods -A` in loops, CI, dashboards) | Informers, pagination, label selectors |
| Leader churn in etcd | Network latency/partitions | Colocate members, check RTT |

On **managed** clusters you cannot see etcd: use the provider's control-plane metrics/logs, reduce request load, and open a support case with timestamps and request IDs.

## 8.3 An admission webhook is blocking everything

**Symptom.** Every create/update fails: `Internal error occurred: failed calling webhook "x": ... connection refused / context deadline exceeded`; or Pods can't be created cluster-wide after a webhook's own pods died (a deadlock: the webhook pods can't be recreated because the webhook blocks them).

```bash
kubectl get validatingwebhookconfigurations,mutatingwebhookconfigurations
kubectl get validatingwebhookconfiguration W -o yaml | grep -E 'failurePolicy|timeoutSeconds|namespaceSelector|objectSelector|service:' -A3
kubectl -n WEBHOOK_NS get pods,endpointslices
```

Break-glass: set `failurePolicy: Ignore` on the offending configuration (`kubectl edit`), or delete the configuration if the webhook is non-essential, restore the webhook workload, then re-enable. **Prevent**: exclude `kube-system` and the webhook's own namespace via `namespaceSelector`, use `failurePolicy: Fail` only for truly security-critical policies and then run multiple replicas with PDB and anti-affinity, keep `timeoutSeconds` low (default 10 s, max 30 s), scope rules narrowly, and prefer in-process CEL `ValidatingAdmissionPolicy` for simple checks (no network hop; GA around 1.30 **(verify)**).

## 8.4 Namespace or CRD stuck `Terminating`

```bash
kubectl get ns X -o json | jq '.status.conditions'              # names what is blocking: NamespaceContentRemaining, NamespaceFinalizersRemaining, DiscoveryFailed
kubectl api-resources --verbs=list --namespaced -o name | xargs -n1 -I{} sh -c 'kubectl get {} -n X --ignore-not-found -o name 2>/dev/null'
kubectl get apiservice | grep -v True                            # an UNAVAILABLE aggregated API (metrics-server) breaks namespace deletion discovery
kubectl get <crd-kind> -A ; kubectl get crd NAME -o jsonpath='{.metadata.finalizers}'
```

Causes: resources inside still have finalizers (their controller is gone: uninstall order matters, delete CRs **before** the operator and CRD); an `APIService` is unavailable so the namespace controller can't enumerate resource types (fix/delete the dead APIService); a CRD deleted before its custom resources, leaving CRs whose finalizers nobody removes. Fix by restoring the controller or removing the specific stuck object's finalizer (`kubectl patch <res> -n X --type=merge -p '{"metadata":{"finalizers":null}}'`: **destructive**, skips cleanup). Avoid the commonly pasted trick of PUT-ing `/finalize` on the namespace with an empty spec unless the cause is understood: it orphans cloud resources.

## 8.5 Controller-manager / scheduler flapping

```bash
kubectl -n kube-system get lease kube-controller-manager kube-scheduler -o custom-columns=NAME:.metadata.name,HOLDER:.spec.holderIdentity,TRANSITIONS:.spec.leaseTransitions
kubectl -n kube-system logs <pod> --previous | grep -i 'leaderelection\|lost lease'
```

`leaseTransitions` climbing means leadership is being lost: API/etcd latency beyond the renew deadline, CPU starvation of the control-plane node, clock jumps. Symptoms while leaderless: no new pods scheduled, replicas not reconciled, Jobs not created. Fix the underlying latency/CPU problem before touching lease durations (see `kubernetes-advance.md`, leader election).

---

# Part 9. Identity, RBAC and configuration

## 9.1 `Forbidden`

```
 Error from server (Forbidden): pods is forbidden: User "system:serviceaccount:ns:app" cannot list resource "pods" in API group "" in the namespace "x"
```

The message names **who, verb, resource, API group, namespace**: that is the exact Role rule you need.

```bash
kubectl auth can-i list pods -n x --as=system:serviceaccount:ns:app
kubectl get rolebinding,clusterrolebinding -A -o json | jq -r '.items[]|select(.subjects[]?|.name=="app")|.metadata.name'
kubectl auth reconcile -f rbac.yaml --dry-run=client          # review what would change
```

Common traps: RoleBinding in the **wrong namespace**; binding to `ServiceAccount` without `namespace:`; a ClusterRole bound by RoleBinding only grants within that namespace; missing `apiGroups` (`""` core vs `apps`); subresources need their own rule (`pods/log`, `pods/exec`, `deployments/scale`); aggregation labels for custom ClusterRoles. Grant the narrowest rule that the error names; avoid `cluster-admin` as the fix.

## 9.2 ServiceAccount tokens

Pods get **bound, projected, expiring tokens** (default 1 h, refreshed by the kubelet), not the legacy never-expiring secrets (not auto-created since 1.24). Clients must **re-read the token file** periodically; client-go does, but old libraries or apps that read it once at startup start getting `401 Unauthorized` after an hour. Fix by upgrading the client library or reloading the file. For long-lived external credentials use a purpose-made token (`kubectl create token SA --duration=...`) or workload identity (IRSA/GKE WI/AAD WI) rather than static secrets. Pods that don't need the API: `automountServiceAccountToken: false`.

## 9.3 kubeconfig and context errors

| Error | Cause | Fix |
|---|---|---|
| `The connection to the server localhost:8080 was refused` | No kubeconfig/context loaded | `export KUBECONFIG=...`; `kubectl config get-contexts` |
| `Unable to connect to the server: dial tcp ...: i/o timeout` | Network/VPN/API LB/firewall | Reach API endpoint (`curl -k https://API:6443/livez`) |
| `x509: certificate is valid for A, not B` | Connecting via an address not in the API server cert SANs | Use the right DNS name, or reissue the cert with that SAN |
| `You must be logged in to the server (Unauthorized)` | Expired exec/OIDC token, wrong cloud profile | Re-login (`aws eks update-kubeconfig`, `gcloud container clusters get-credentials`, `kubelogin`) |
| Wrong cluster, **right command** | Context confusion | Print the context in your prompt; use `kubectl --context`; guard prod with a separate kubeconfig |

## 9.4 Config and Secret mishaps

- Secrets are **base64, not encrypted**: `echo -n` (no newline!) when encoding by hand; a stray newline in a password is a classic auth failure. `kubectl create secret generic --from-file/--from-literal` avoids it. Verify: `kubectl get secret S -o jsonpath='{.data.K}' | base64 -d | od -c | tail -2`.
- Changing a ConfigMap/Secret does **not** restart pods (6.3). Annotate pod templates with a content hash, or use a reloader.
- Env var from a missing key: `CreateContainerConfigError` (3.5).
- Don't commit Secrets to Git; use sealed/external secrets (SOPS, External Secrets) and enable encryption at rest in etcd.
- Large objects (>1 MiB) are rejected; ConfigMaps hold small text, not binaries/datasets.

---

# Part 10. Tooling, upgrades, capacity

## 10.1 Helm failures

```bash
helm list -A -a                      # -a shows failed/pending releases
helm status R -n NS ; helm history R -n NS
helm get manifest R -n NS | kubectl diff -f -        # drift between release and cluster
helm template R ./chart -f values.yaml | kubectl apply --dry-run=server -f -
```

| Error | Cause | Fix |
|---|---|---|
| `another operation (install/upgrade/rollback) is in progress` | A previous run was interrupted; release stuck `pending-install/upgrade/rollback` | `helm rollback R N` to the last good revision; if there is none and the release is junk, `helm uninstall`; last resort remove the stuck release Secret (`sh.helm.release.v1.R.vN`) knowing what you delete |
| `cannot re-use a name that is still in use` | Failed first install left a release record | `helm uninstall R` then reinstall |
| `field is immutable` / `Invalid value` on upgrade | Chart changes an immutable field (4.2) | Recreate the object (delete with orphan cascade) or version the name |
| `rendered manifests contain a resource that already exists ... missing app.kubernetes.io/managed-by` | Object created outside Helm | Adopt it: add Helm ownership labels/annotations, or delete and let Helm create |
| `UPGRADE FAILED: timed out waiting for the condition` (`--wait`) | Pods never Ready | Debug pods (Part 3); `helm rollback`; `--atomic` rolls back automatically on failure |
| CRDs not updated by upgrade | Helm doesn't upgrade files in `crds/` | Apply CRDs separately or use a CRD chart |
| `Error: YAML parse error` / nil pointer | Template/values bug | `helm template --debug`, `helm lint` |

## 10.2 Upgrades and deprecated APIs

**Symptom.** After a control-plane upgrade, manifests fail with `no matches for kind "X" in version "v1beta1"`, or controllers/operators crash on removed APIs.

```bash
kubectl get --raw /metrics | grep apiserver_requested_deprecated_apis | grep -v '^#'     # which deprecated APIs clients still call
kubectl get --raw /metrics | grep -E 'apiserver_requested_deprecated_apis.*removed_release'
# Scan manifests/Helm releases BEFORE upgrading (external tools): pluto detect-files / pluto detect-helm ; kubent
kubectl api-versions | sort ; kubectl api-resources | grep -i <kind>
kubectl convert -f old.yaml --output-version apps/v1        # the kubectl-convert plugin
```

Version-skew rules: upgrade **one minor at a time**; control plane first, then nodes; kubelet may be older than the API server (within the supported skew, a few minors) but **never newer**; `kubectl` within one minor of the API server; keep add-ons (CNI, CSI, CoreDNS, metrics-server, ingress, cert-manager, operators) compatible with the **target** version before you start. Pre-flight checklist: read the release notes' "urgent upgrade notes"/removals, take an etcd snapshot, confirm PDBs permit drains (7.3), have nodes with spare capacity (surge), test in a staging cluster, and watch `apiserver_requested_deprecated_apis`.

## 10.3 Autoscaler won't add nodes (or won't remove them)

```bash
kubectl -n kube-system get cm cluster-autoscaler-status -o yaml          # Cluster Autoscaler's own view per node group
kubectl -n kube-system logs deploy/cluster-autoscaler | grep -Ei 'scale-up|no.*node group|unschedulable|failed'
kubectl describe pod P | grep -i 'triggered scale-up\|didn.t trigger'
kubectl get nodeclaims,nodepools 2>/dev/null                              # Karpenter
```

| Symptom | Cause | Fix |
|---|---|---|
| Pending pods but no scale-up | Pod can't fit **any** node group (nodeSelector/taints/zone/ GPU), the group is at max, or cloud quota/capacity | Align constraints; raise max; request quota; add node groups |
| Scale-up happened, pod still Pending | New node's labels/taints/zone don't match; volume zone mismatch | Compare new node to the event reasons |
| Never scales down | PDB blocks eviction; pods with local storage; `cluster-autoscaler.kubernetes.io/safe-to-evict: "false"`; non-controller pods; kube-system pods without PDBs; high utilisation threshold | Review annotations/PDBs; mark safe where true |
| Thrashing | Requests too small/large; bursty load | Over-provisioning pods (low-priority placeholders); stabilisation settings |

Autoscalers react to **Pending pods and requests**; if requests are fiction, autoscaling is fiction. Fix requests first.

---

# Part 11. "I deleted the wrong thing": recovery and guardrails

| Mishap | Immediate move | Recovery |
|---|---|---|
| `kubectl delete deploy X` in the wrong context/namespace | **Stop**, confirm scope (`kubectl config current-context`), `kubectl get all -n NS` | Re-apply from Git/Helm; pods return from the manifest. PVCs and Secrets are separate objects and survive unless also deleted |
| `kubectl delete ns X` | Quickly check `kubectl get ns X` (it is Terminating while contents delete) | You cannot cancel; restore from backup (Velero/etcd snapshot) or GitOps. PVs with `Retain` keep data; `Delete` reclaim policy drops disks |
| Bad `kubectl apply` rolled out | `kubectl rollout undo deploy/D`; `git revert` for GitOps | Check `kubectl rollout history` |
| Deleted a CRD | Its custom resources are **gone with it** | Restore CRD and CRs from backup/Git; operators recreate derived objects |
| `kubectl edit` collided (409 Conflict) | Re-read, re-apply: someone/something changed the object meanwhile | Use `kubectl apply`/patch from Git instead of live editing |
| Server-side-apply field conflicts (`Apply failed with 1 conflict ... managed by "kubectl-client-side-apply"`) | `kubectl apply --server-side --force-conflicts` only when you intend to take ownership | Inspect owners: `kubectl get X -o yaml --show-managed-fields` |
| Wrong secret/config pushed | Roll back the object, **rotate any leaked secret** (assume exposed) | Audit logs: who/when |
| Whole cluster state lost / etcd corrupted | Stop writers; do not experiment on the only copy | Restore an `etcdctl snapshot save` backup (`etcdutl snapshot restore`), following your distribution's procedure, then reconcile workloads |

**Guardrails worth having before the incident:** GitOps (Argo CD/Flux) as source of truth, separate kubeconfigs and prompts for prod, RBAC that doesn't give humans delete on prod namespaces by default, admission policies (block `latest`, require requests/limits, require labels), `kubectl diff` in CI, regular **etcd snapshots + Velero** with tested restores, audit logging on, `--dry-run=server` habit, `ResourceQuota` and `LimitRange` per namespace, PDBs, and `persistentVolumeReclaimPolicy: Retain` for irreplaceable data.

---

# Part 12. Worked incident: "pods Pending after a routine deploy, then the whole namespace stalls"

Illustrative walkthrough of the method, not a captured session.

```
 14:02  Deploy v2 of `checkout` (6 replicas). rollout status: "Waiting for 2 of 6 updated replicas".
 Band?  Pods: 4 old Running, 2 new Pending, no nodeName   -> control plane / scheduler band (3.1).
 Read   : kubectl describe pod new-xxx -> "0/9 nodes available: 9 Insufficient memory."
 Check  : describe node -> allocated memory requests ~96% on every node; kubectl top node -> real usage ~55%.
 Cause  : requests are inflated vs usage (set once, never tuned); the surge pods (maxSurge 25%) need headroom that doesn't exist.
 Triage : (reversible first)  a) kubectl rollout pause deploy/checkout   b) scale a low-priority batch deployment to 0 to free requests
          -> new pods schedule, rollout resumes.   NOT done: force-deleting nodes, editing quotas blindly.
 14:20  Second symptom: unrelated team can't deploy: "exceeded quota". Same namespace quota counted the surge pods too (4.7).
 Verify : kubectl describe resourcequota ; deployment Available == desired ; error rate normal for 15 min.
 Fix    : rightsize requests from p95 usage (VPA recommendations in "Off" mode); set maxSurge to 1 for this workload;
          alert on cluster requested/allocatable > 85%; add Cluster Autoscaler headroom.  Runbook entry written.
```

---

# Part 13. One-page cheat sheet

```
 Describe first : kubectl describe pod P | sed -n '/Events:/,$p'      (events name the cause)
 Died?          kubectl logs P --previous ; ... lastState.terminated.{reason,exitCode}   137=OOM/kill 143=TERM 126/127=exec 139=segv
 Pending?       "0/N nodes available: <counts>"  -> requests / taints / affinity / PVC / quota
 Not Ready?     probes (describe) ; endpointslices notReady ; app binding 127.0.0.1?
 Can't reach?   pod IP -> Service (endpoints!) -> DNS (nslookup) -> NetworkPolicy -> Ingress/Gateway class+host+backend
 Stuck delete?  finalizers + dead node + volume unmount;  force/finalizer-strip are LAST resorts
 Node bad?      describe node Conditions ; journalctl -u kubelet ; df -h/-i ; crictl ps ; PLEG ; certs ; clock
 API bad?       /readyz?verbose ; etcd fsync + DB size ; APF 429 ; webhooks (failurePolicy) ; leader leases
 Perms?         kubectl auth can-i --as=system:serviceaccount:NS:SA ; message names verb/resource/group/ns
 Before change  kubectl diff ; apply --dry-run=server ; rollout undo ready ; etcd snapshot before upgrades
 Never          strip finalizers/force-delete without proving the owner/node is gone ; prune volumes ; kubectl delete -n <typo>
```

---

## Version notes

| Topic | Note | Confidence |
|---|---|---|
| Ephemeral containers / `kubectl debug` | GA since 1.25 | high |
| Pod Security Admission | Replaced PodSecurityPolicy (removed 1.25) | high |
| Legacy ServiceAccount token Secrets | Not auto-created since 1.24; bound expiring tokens | high |
| Native sidecars | GA around 1.33 | medium **(verify)** |
| CrashLoopBackOff back-off tuning | Reduced/configurable back-off arriving behind feature gates | low **(verify)** |
| kube-proxy nftables mode | GA around 1.33 | medium **(verify)** |
| ValidatingAdmissionPolicy (CEL) | GA around 1.30 | medium **(verify)** |
| ingress-nginx | Upstream maintenance ended in 2026; migrate toward Gateway API (v1 GA) | medium **(verify)** |
| `ReadWriteOncePod` | GA around 1.29 | medium **(verify)** |
| `kubectl auth whoami` | Available in recent releases | medium **(verify)** |

## References

1. **Kubernetes documentation: "Troubleshooting Applications" and "Debug Running Pods"** (kubernetes.io/docs/tasks/debug/). The upstream task guides for pod, Service and `kubectl debug` workflows that this runbook extends.
2. **Kubernetes documentation: "Node-pressure Eviction"** (kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/). Authoritative eviction signals, default thresholds and the order pods are chosen.
3. **Kubernetes documentation: "Pod Lifecycle" and "Termination of Pods"** (kubernetes.io/docs/concepts/workloads/pods/). Container states, restart back-off, probe semantics and the termination sequence behind Parts 3 and 5.6.
4. **Kubernetes documentation: "Debugging DNS Resolution"** (kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/). Official CoreDNS checks, the `Loop` plugin and resolv.conf handling.
5. **etcd documentation: "Maintenance" (compaction, defragmentation, space quota)** (etcd.io/docs/). The reference for NOSPACE alarms and snapshot/restore used in 8.2 and Part 11.

The URLs were not fetched in the authoring environment; confirm they resolve for your release.
