# Learn Kubernetes by Typing Commands

**No docs. No YAML files. Type each command, watch what happens, read the one-line lesson.** By the end you will have used every core idea: Pods, Deployments, Services, config, scheduling, probes, autoscaling, RBAC, storage, Ingress, network policy, and the control plane itself.

**How to use it.** Do the labs in order, in a terminal, with the cluster from Lab 0. Each lab has three parts: **Do** (commands), **Watch** (what to look for), **Learn** (the idea). Before running a command marked 🔮, *predict* the result, then run it. Prediction is where learning happens.

**Honest notes.**
- Written for `kubectl` 1.30+ and minikube. The commands were **not run while writing** (no cluster was available), so if one differs on your version, `kubectl <cmd> --help` is the fix.
- "Commands only" is followed everywhere except where Kubernetes itself has **no create command** (PersistentVolumeClaim, NetworkPolicy, StatefulSet, DaemonSet). For those four, a single-line JSON is passed inline (`kubectl create -f - <<< '{...}'`). No files, no YAML.

---

## Lab 0. Set up a cluster and meet kubectl (10 min)

```bash
# Needs Docker (or another minikube driver). 3 nodes + a CNI that supports network policy.
minikube start -p lab --nodes 3 --cni=calico
minikube addons enable metrics-server -p lab
alias k=kubectl
k get nodes -o wide                  # 3 machines: lab (control plane), lab-m02, lab-m03
k cluster-info
k api-resources | head -30           # every kind of object this cluster understands
k explain pod.spec.containers        # built-in docs for any field, from the live API
k get pods -A                        # -A = all namespaces: these are Kubernetes' own components
k get pods -n kube-system -o wide
```

**Learn.** A cluster is machines (nodes) running a *control plane* (API server, etcd, scheduler, controllers) and workers. You only ever talk to the **API server**; `kubectl` is just an HTTP client.

🔮 See the HTTP for yourself:

```bash
k get pods -n kube-system -v=6       # prints "GET https://.../api/v1/namespaces/kube-system/pods 200 OK"
```

---

## Lab 1. Pods: the smallest unit (15 min)

**Do**
```bash
k run web --image=nginx:1.25 --port=80 --labels=app=web
k get pods -w                        # Ctrl-C when Running
k get pod web -o wide                # which node? which IP?
k describe pod web                   # read the Events at the bottom: Scheduled -> Pulling -> Pulled -> Created -> Started
k logs web
k exec -it web -- sh                 # you are inside the container; try: hostname; ls /; exit
k port-forward pod/web 8080:80 &     # now: curl localhost:8080   (then: kill %1)
k get pod web -o yaml | head -40     # the full object. spec = what you asked, status = what is real
```

**Run something that ends, and something that fails**
```bash
k run once --image=busybox:1.36 --restart=Never -- sh -c 'echo hi; sleep 5; echo bye'
k logs once ; k get pod once         # Completed
k run bad --image=nginx:doesnotexist
k get pod bad                        # ErrImagePull -> ImagePullBackOff
k describe pod bad | tail -8         # the Events tell you why
k delete pod bad once
```

**Learn.** A Pod = one or more containers sharing a network and storage, scheduled onto **one node**. Pods are *disposable*: nothing restarts a deleted pod (yet). `describe` events are your first debugging tool.

🔮 What happens now?
```bash
k delete pod web                     # gone for good. Hold that thought: Lab 2 fixes it.
```

---

## Lab 2. Deployments and self-healing (15 min)

**Do**
```bash
k create deployment web --image=nginx:1.25 --replicas=3 --port=80
k get deploy,rs,pods -o wide          # three layers: Deployment -> ReplicaSet -> Pods
k get pods -l app=web                 # labels link them
```

🔮 Kill a pod. What happens?
```bash
k get pods -l app=web -w &            # watch in the background
k delete pod $(k get pod -l app=web -o name | head -1)
# a replacement appears within seconds
kill %1
```

**Who owns whom?**
```bash
k get pod -l app=web -o jsonpath='{.items[0].metadata.ownerReferences[0].kind}{"\n"}'     # ReplicaSet
k get rs -l app=web -o jsonpath='{.items[0].metadata.ownerReferences[0].kind}{"\n"}'      # Deployment
```

**Scale**
```bash
k scale deploy web --replicas=6 ; k get pods -l app=web
k scale deploy web --replicas=2 ; k get pods -l app=web
```

**Take a pod out of the set by relabeling it (the controller only counts matching labels)**
```bash
P=$(k get pod -l app=web -o name | head -1)
k label $P app=quarantine --overwrite
k get pods --show-labels             # 3 pods now: the ReplicaSet made a new one; yours is orphaned for debugging
k delete $P
```

**Learn.** Controllers run a loop: *desired state (replicas=2) vs actual state → fix the difference*. That is "self-healing", and it's the core pattern of all Kubernetes. Labels and selectors are the glue, not names.

---

## Lab 3. Rolling updates and rollbacks (15 min)

**Do**
```bash
k set image deploy/web nginx=nginx:1.26
k rollout status deploy/web
k get rs                              # old RS scaled to 0, new RS has the pods
k rollout history deploy/web
```

**A bad release, and the escape hatch**
```bash
k set image deploy/web nginx=nginx:9.9.9-nope
k rollout status deploy/web --timeout=30s      # stuck
k get pods                                     # old pods still serving; new ones ImagePullBackOff
k rollout undo deploy/web
k rollout status deploy/web
k annotate deploy/web kubernetes.io/change-cause="back to 1.26"
k rollout history deploy/web
```

**Control the pace, pause mid-rollout, force a restart**
```bash
k patch deploy web -p '{"spec":{"strategy":{"rollingUpdate":{"maxSurge":1,"maxUnavailable":0}}}}'
k set image deploy/web nginx=nginx:1.25 && k rollout pause deploy/web
k get rs ; k rollout resume deploy/web
k rollout restart deploy/web                   # same image, fresh pods
```

**Learn.** A Deployment manages ReplicaSets, one per pod template. An update creates a new RS and shifts pods gradually (`maxSurge` extra pods, `maxUnavailable` missing pods). A failed rollout **stalls but keeps the old pods running**; it does not roll back by itself.

---

## Lab 4. Services, DNS and load balancing (20 min)

**Do**
```bash
k expose deploy web --port=80 --target-port=80          # ClusterIP Service named "web"
k get svc web
k get endpointslices -l kubernetes.io/service-name=web  # the pod IPs behind it (only READY pods)
k get pods -l app=web -o wide                           # same IPs
```

**Call it from inside the cluster**
```bash
k run tmp --rm -it --image=busybox:1.36 --restart=Never -- sh
#   wget -qO- http://web           (short name works: DNS)
#   nslookup web                   (-> Service ClusterIP)
#   cat /etc/resolv.conf           (search domains; ndots)
#   exit
```

**Prove it load-balances**
```bash
k logs -l app=web --prefix --tail=1 -f &          # follow all web pods at once
for i in 1 2 3 4 5 6; do k run c$i --rm -i --image=busybox:1.36 --restart=Never -- wget -qO- http://web >/dev/null; done
kill %1                                                  # hits show up in different pods' logs
```

**The selector is everything**
```bash
k get endpointslices -l kubernetes.io/service-name=web
P=$(k get pod -l app=web -o name | head -1)
k label $P app- ; k get endpointslices -l kubernetes.io/service-name=web   # one IP disappeared (and the RS made a replacement)
```

**Reach it from outside**
```bash
k expose deploy web --name=web-np --type=NodePort --port=80
k get svc web-np                                         # note the 3xxxx port
minikube service web-np -p lab --url                     # prints a URL you can curl
k expose deploy web --name=web-headless --cluster-ip=None --port=80
k run tmp --rm -it --image=busybox:1.36 --restart=Never -- nslookup web-headless   # returns every pod IP, no virtual IP
```

**Learn.** Pods die and change IPs; a **Service** is a stable name + virtual IP that load-balances over *ready* pods matching a selector. DNS (CoreDNS) turns `web` into that IP. Types: ClusterIP (inside), NodePort (a port on every node), LoadBalancer (cloud/`minikube tunnel`), headless (DNS returns pod IPs).

---

## Lab 5. Configuration: ConfigMaps and Secrets (15 min)

**Do**
```bash
k create configmap app-cfg --from-literal=COLOR=blue --from-literal=MODE=dev
k create secret generic app-sec --from-literal=DB_PASSWORD=s3cret
k get cm app-cfg -o yaml | head -12
k get secret app-sec -o jsonpath='{.data.DB_PASSWORD}' | base64 -d ; echo     # base64 is encoding, NOT encryption

# As environment variables
k set env deploy/web --from=configmap/app-cfg
k patch deploy web -p '{"spec":{"template":{"spec":{"containers":[{"name":"nginx","env":[{"name":"DB_PASSWORD","valueFrom":{"secretKeyRef":{"name":"app-sec","key":"DB_PASSWORD"}}}]}]}}}}'
k rollout status deploy/web
k exec deploy/web -- env | grep -E 'COLOR|MODE|DB_PASSWORD'
```

**As files, and what happens when config changes**
```bash
k patch deploy web -p '{"spec":{"template":{"spec":{"volumes":[{"name":"cfg","configMap":{"name":"app-cfg"}}],"containers":[{"name":"nginx","volumeMounts":[{"name":"cfg","mountPath":"/etc/app"}]}]}}}}'
k rollout status deploy/web
k exec deploy/web -- cat /etc/app/COLOR ; echo
k patch cm app-cfg -p '{"data":{"COLOR":"red"}}'
sleep 70 ; k exec deploy/web -- cat /etc/app/COLOR ; echo         # files update eventually (~1 min)...
k exec deploy/web -- env | grep COLOR                              # ...env vars do NOT
k rollout restart deploy/web                                       # restart to pick up env changes
```

**Learn.** Separate config from images. ConfigMap = plain settings, Secret = sensitive (base64, not encrypted unless etcd encryption is on; protect with RBAC). **Env vars are fixed at container start; mounted files refresh; nothing restarts pods automatically.**

---

## Lab 6. Resources, QoS and OOM (15 min)

**Do**
```bash
k set resources deploy web --requests=cpu=100m,memory=64Mi --limits=cpu=200m,memory=128Mi
k rollout status deploy/web
k get pod -l app=web -o jsonpath='{.items[0].status.qosClass}{"\n"}'      # Burstable
k top pods ; k top nodes                                                   # needs metrics-server (~1 min after enable)
k describe node lab-m02 | sed -n '/Allocated resources/,/Events/p'        # REQUESTS are what the scheduler counts
```

🔮 **A pod that asks for too much stays Pending**
```bash
k run big --image=nginx --overrides='{"spec":{"containers":[{"name":"big","image":"nginx","resources":{"requests":{"cpu":"100"}}}]}}'
k describe pod big | tail -5          # "0/3 nodes are available: 3 Insufficient cpu"
k delete pod big
```

**A pod that uses more memory than its limit gets killed**
```bash
k run oom --image=polinux/stress --restart=Never --overrides='{"spec":{"containers":[{"name":"oom","image":"polinux/stress","command":["stress","--vm","1","--vm-bytes","200M","--vm-hang","1"],"resources":{"limits":{"memory":"50Mi"}}}]}}'
sleep 15 ; k get pod oom ; k describe pod oom | grep -A3 'Last State\|State:'    # OOMKilled, exit code 137
k delete pod oom
```

**Learn.** **Requests** = what the scheduler reserves (placement). **Limits** = the hard cap enforced on the node: CPU over limit is *throttled*, memory over limit is *killed* (137). QoS classes: Guaranteed (requests = limits), Burstable, BestEffort. Under node pressure BestEffort dies first.

---

## Lab 7. Scheduling: where do pods go? (20 min)

**Do**
```bash
k get pods -l app=web -o wide                                  # spread over nodes
k label node lab-m02 disk=ssd
k patch deploy web -p '{"spec":{"template":{"spec":{"nodeSelector":{"disk":"ssd"}}}}}'
k rollout status deploy/web ; k get pods -l app=web -o wide    # all on lab-m02
k patch deploy web --type=json -p '[{"op":"remove","path":"/spec/template/spec/nodeSelector"}]'
```

**Taints keep pods away; tolerations let them in**
```bash
k taint node lab-m03 team=data:NoSchedule
k scale deploy web --replicas=8 ; k get pods -l app=web -o wide          # none on lab-m03
k patch deploy web -p '{"spec":{"template":{"spec":{"tolerations":[{"key":"team","operator":"Equal","value":"data","effect":"NoSchedule"}]}}}}'
k rollout status deploy/web ; k get pods -l app=web -o wide              # lab-m03 allowed again
k taint node lab-m03 team=data:NoSchedule-                               # trailing "-" removes
```

**Maintenance: cordon and drain**
```bash
k cordon lab-m02                                    # no NEW pods
k drain lab-m02 --ignore-daemonsets --delete-emptydir-data
k get pods -l app=web -o wide                       # rescheduled elsewhere
k uncordon lab-m02
```

**Spread replicas for availability**
```bash
k patch deploy web -p '{"spec":{"template":{"spec":{"topologySpreadConstraints":[{"maxSkew":1,"topologyKey":"kubernetes.io/hostname","whenUnsatisfiable":"ScheduleAnyway","labelSelector":{"matchLabels":{"app":"web"}}}]}}}}'
k rollout status deploy/web ; k get pods -l app=web -o wide
```

**Learn.** The scheduler **filters** nodes (resources, selectors, taints) then **scores** the rest and writes `nodeName` on the pod. You steer it with labels+nodeSelector (attract), taints+tolerations (repel), cordon/drain (maintenance), topology spread (distribute).

---

## Lab 8. Health probes and graceful shutdown (15 min)

**Do**
```bash
k scale deploy web --replicas=3
# Readiness: "should I get traffic?"  Liveness: "should I be restarted?"
k patch deploy web -p '{"spec":{"template":{"spec":{"containers":[{"name":"nginx","readinessProbe":{"httpGet":{"path":"/","port":80},"periodSeconds":3},"livenessProbe":{"httpGet":{"path":"/","port":80},"periodSeconds":5}}]}}}}'
k rollout status deploy/web
```

🔮 **Break readiness and see traffic protection**
```bash
k patch deploy web -p '{"spec":{"template":{"spec":{"containers":[{"name":"nginx","readinessProbe":{"httpGet":{"path":"/nope","port":80}}}]}}}}'
k get pods -l app=web                                   # new pods 0/1 Running; rollout stalls, OLD pods keep serving
k get endpointslices -l kubernetes.io/service-name=web  # only ready old pods listed
k describe pod -l app=web | grep -i 'readiness probe failed' | head -2
k rollout undo deploy/web
```

**Break liveness and see restarts**
```bash
k patch deploy web -p '{"spec":{"template":{"spec":{"containers":[{"name":"nginx","livenessProbe":{"httpGet":{"path":"/nope","port":80},"periodSeconds":3,"failureThreshold":2}}]}}}}'
sleep 30 ; k get pods -l app=web                        # RESTARTS climbing
k rollout undo deploy/web
```

**Graceful termination (the 30-second wait)**
```bash
k run slow --image=busybox:1.36 -- sleep 3600
k wait --for=condition=Ready pod/slow
time k delete pod slow                 # ~30s: SIGTERM is ignored by sleep as PID 1, so SIGKILL comes after the grace period
k run slow --image=busybox:1.36 -- sleep 3600 ; k wait --for=condition=Ready pod/slow
time k delete pod slow --grace-period=1
```

**Learn.** Readiness failing = removed from Services (no restart). Liveness failing = container restarted. Deleting a pod sends SIGTERM, waits `terminationGracePeriodSeconds` (30 s), then SIGKILL; apps must handle SIGTERM.

---

## Lab 9. Jobs and CronJobs (10 min)

**Do**
```bash
k create job pi --image=perl:5.34 -- perl -Mbignum=bpi -wle 'print bpi(30)'
k wait --for=condition=complete job/pi --timeout=90s ; k logs job/pi
k create job batch --image=busybox:1.36 -- sh -c 'echo work; sleep 2'
k delete job batch
k create cronjob tick --image=busybox:1.36 --schedule="*/1 * * * *" -- date
sleep 70 ; k get cronjob,jobs,pods
k create job tick-now --from=cronjob/tick                                           # run it on demand
k patch cronjob tick -p '{"spec":{"suspend":true}}'
```

**Learn.** Deployments run forever; **Jobs run to completion** (with retries: `backoffLimit`), CronJobs create Jobs on a schedule. Pods of Jobs end in `Completed`, not `Running`.

---

## Lab 10. Autoscaling and disruption budgets (20 min)

**Do**
```bash
k create deployment php --image=registry.k8s.io/hpa-example --port=80
k set resources deploy php --requests=cpu=200m --limits=cpu=500m
k expose deploy php --port=80
k autoscale deploy php --cpu-percent=50 --min=1 --max=5       # newer kubectl also accepts --cpu=50%
k get hpa -w &                                                 # TARGETS shows <unknown> until metrics arrive
k run load --image=busybox:1.36 --restart=Never -- sh -c 'while true; do wget -q -O- http://php >/dev/null; done'
# wait 1-3 min: replicas climb toward 5
k delete pod load ; sleep 300 ; kill %1 ; k get hpa     # scales back down slowly (5-minute stabilisation)
```

**Protect availability during voluntary disruption**
```bash
k create pdb web-pdb --selector=app=web --min-available=2
k get pdb
k drain lab-m02 --ignore-daemonsets --delete-emptydir-data     # evictions respect the budget (may wait/refuse)
k uncordon lab-m02
```

**Learn.** HPA: `desired = ceil(current × metric / target)`, measured against **requests**, so requests must be set. PodDisruptionBudgets limit how many pods drains/upgrades can take down at once.

---

## Lab 11. Namespaces, quotas, RBAC (20 min)

**Do**
```bash
k create namespace dev
k create deployment api --image=nginx:1.25 -n dev
k get pods -n dev ; k config set-context --current --namespace=dev ; k get pods     # default namespace switched
k config set-context --current --namespace=default
```

**Quotas**
```bash
k create quota dev-quota -n dev --hard=pods=2,requests.cpu=500m,requests.memory=512Mi
k scale deploy api -n dev --replicas=5
k get pods -n dev                                  # only some pods; why?
k describe rs -n dev | grep -i -A2 'quota\|forbidden'
k describe quota dev-quota -n dev
```

**Who can do what**
```bash
k create serviceaccount bob -n dev
k auth can-i get pods -n dev --as=system:serviceaccount:dev:bob              # no
k create role pod-reader -n dev --verb=get,list,watch --resource=pods
k create rolebinding bob-reads -n dev --role=pod-reader --serviceaccount=dev:bob
k auth can-i list pods -n dev --as=system:serviceaccount:dev:bob              # yes
k auth can-i delete pods -n dev --as=system:serviceaccount:dev:bob            # no
k get pods -n dev --as=system:serviceaccount:dev:bob                          # works
k get pods -n default --as=system:serviceaccount:dev:bob                      # Forbidden: a Role is namespaced
k create clusterrole node-reader --verb=get,list --resource=nodes
k create clusterrolebinding bob-nodes --clusterrole=node-reader --serviceaccount=dev:bob
k get nodes --as=system:serviceaccount:dev:bob
```

**Learn.** Namespaces partition names and policy. **ResourceQuota** caps a namespace's totals (a rejected pod shows up in *ReplicaSet* events, not pod events). **RBAC** = Role (verbs on resources) + Binding (to who). The `Forbidden` message names exactly the missing permission.

---

## Lab 12. Storage: volumes, PVCs, StatefulSets (25 min)

Multi-node minikube's default provisioner is node-local, so use a fresh single-node cluster for storage:

```bash
minikube start -p solo
k config use-context solo
k get storageclass                          # a default class exists: "standard"
```

**emptyDir: shared scratch space, dies with the pod**
```bash
k run scratch --image=busybox:1.36 --restart=Never --overrides='{"spec":{"containers":[{"name":"scratch","image":"busybox:1.36","command":["sh","-c","echo hi > /s/f; sleep 3600"],"volumeMounts":[{"name":"s","mountPath":"/s"}]}],"volumes":[{"name":"s","emptyDir":{}}]}}'
k exec scratch -- cat /s/f ; k delete pod scratch
```

**PersistentVolumeClaim: data that outlives pods** *(no imperative command exists; one-line JSON)*
```bash
k create -f - <<< '{"apiVersion":"v1","kind":"PersistentVolumeClaim","metadata":{"name":"data"},"spec":{"accessModes":["ReadWriteOnce"],"resources":{"requests":{"storage":"100Mi"}}}}'
k get pvc,pv
k run writer --image=busybox:1.36 --restart=Never --overrides='{"spec":{"containers":[{"name":"writer","image":"busybox:1.36","command":["sh","-c","echo persisted > /d/f; sleep 3600"],"volumeMounts":[{"name":"d","mountPath":"/d"}]}],"volumes":[{"name":"d","persistentVolumeClaim":{"claimName":"data"}}]}}'
k wait --for=condition=Ready pod/writer ; k delete pod writer
k run reader --image=busybox:1.36 --restart=Never --overrides='{"spec":{"containers":[{"name":"reader","image":"busybox:1.36","command":["cat","/d/f"],"volumeMounts":[{"name":"d","mountPath":"/d"}]}],"volumes":[{"name":"d","persistentVolumeClaim":{"claimName":"data"}}]}}'
sleep 5 ; k logs reader                     # "persisted": a NEW pod saw the OLD pod's data
k delete pod reader ; k delete pvc data
```

**StatefulSet: stable names, one disk per pod** *(also no imperative command)*
```bash
k create -f - <<< '{"apiVersion":"apps/v1","kind":"StatefulSet","metadata":{"name":"db"},"spec":{"serviceName":"db","replicas":3,"selector":{"matchLabels":{"app":"db"}},"template":{"metadata":{"labels":{"app":"db"}},"spec":{"containers":[{"name":"c","image":"busybox:1.36","command":["sh","-c","hostname > /d/id; sleep 36000"],"volumeMounts":[{"name":"d","mountPath":"/d"}]}]}},"volumeClaimTemplates":[{"metadata":{"name":"d"},"spec":{"accessModes":["ReadWriteOnce"],"resources":{"requests":{"storage":"50Mi"}}}}]}}'
k get pods -w                                # db-0, db-1, db-2 start IN ORDER
k get pvc                                    # d-db-0, d-db-1, d-db-2: one claim each
k delete pod db-1 ; k get pods               # comes back as db-1 (same name), same PVC
k exec db-1 -- cat /d/id                     # data survived
k delete statefulset db ; k get pvc          # PVCs remain on purpose
k delete pvc -l app=db
```

**DaemonSet: one pod per node** *(also JSON)*
```bash
k create -f - <<< '{"apiVersion":"apps/v1","kind":"DaemonSet","metadata":{"name":"agent"},"spec":{"selector":{"matchLabels":{"app":"agent"}},"template":{"metadata":{"labels":{"app":"agent"}},"spec":{"containers":[{"name":"c","image":"busybox:1.36","command":["sleep","36000"]}]}}}}'
k get ds,pods -l app=agent -o wide           # one per node (1 here; 3 on the lab cluster: try it there)
k delete ds agent
k config use-context lab ; minikube delete -p solo
```

**Learn.** emptyDir = pod-lifetime scratch. **PVC** = a request for storage that survives pods; a StorageClass provisions the disk. **StatefulSet** gives pods stable identity (`db-0`), ordered start, and a PVC each. **DaemonSet** runs one pod per node (log shippers, CNI, agents).

---

## Lab 13. Ingress: HTTP routing into the cluster (15 min)

```bash
k config use-context lab
minikube addons enable ingress -p lab
k -n ingress-nginx wait --for=condition=ready pod -l app.kubernetes.io/component=controller --timeout=180s
k create deployment api --image=nginx:1.25 --port=80 ; k expose deploy api --port=80
k create ingress site --class=nginx --rule="shop.local/=web:80" --rule="shop.local/api=api:80"
k get ingress ; k describe ingress site | sed -n '/Rules/,$p'
k -n ingress-nginx port-forward svc/ingress-nginx-controller 8080:80 &
curl -s -H 'Host: shop.local' localhost:8080/ | head -3            # served by "web"
curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: other.local' localhost:8080/    # 404: no rule for that host
kill %1
```

**Learn.** A Service is L4 inside the cluster; **Ingress** is L7 routing by host/path, implemented by a *controller pod* (here ingress-nginx). No controller = the Ingress object does nothing. Newer clusters are moving to **Gateway API** for the same job (the community ingress-nginx project has reached end of maintenance: check your distro's plan).

---

## Lab 14. NetworkPolicy: firewalling pods (15 min)

By default every pod can talk to every pod. Policies make it deny-by-default for selected pods. *(No imperative command; inline JSON.)* The Calico CNI from Lab 0 enforces them.

```bash
k create namespace shop
k create deployment db --image=nginx:1.25 -n shop ; k expose deploy db --port=80 -n shop
k run tester --rm -it --image=busybox:1.36 --restart=Never -n shop -- wget -qO- -T 3 http://db      # works

k create -f - <<< '{"apiVersion":"networking.k8s.io/v1","kind":"NetworkPolicy","metadata":{"name":"deny-all","namespace":"shop"},"spec":{"podSelector":{},"policyTypes":["Ingress"]}}'
k run tester --rm -it --image=busybox:1.36 --restart=Never -n shop -- wget -qO- -T 3 http://db      # times out

k create -f - <<< '{"apiVersion":"networking.k8s.io/v1","kind":"NetworkPolicy","metadata":{"name":"allow-front","namespace":"shop"},"spec":{"podSelector":{"matchLabels":{"app":"db"}},"ingress":[{"from":[{"podSelector":{"matchLabels":{"role":"frontend"}}}]}]}}'
k run tester --rm -it --image=busybox:1.36 --restart=Never -n shop -- wget -qO- -T 3 http://db                       # still blocked
k run front  --rm -it --image=busybox:1.36 --restart=Never -n shop --labels=role=frontend -- wget -qO- -T 3 http://db   # allowed
k delete namespace shop
```

**Learn.** Policies only *allow*; selecting a pod flips it to deny-by-default for that direction. Policies are enforced by the CNI plugin, so without one that supports them, they silently do nothing.

---

## Lab 15. Under the hood: watch the control plane work (25 min)

**The API server is the only door**
```bash
k get pods -n kube-system -o wide                       # etcd, kube-apiserver, kube-scheduler, kube-controller-manager, kube-proxy, coredns, CNI
k get --raw /readyz?verbose | tail -5
k proxy --port=8001 &
curl -s localhost:8001/api/v1/namespaces/default/pods | head -20          # kubectl is just this
curl -s localhost:8001/apis/apps/v1/namespaces/default/deployments | head -10
kill %1
```

**Everything is a watch: see the story of one Deployment**
```bash
k get events -w &                                        # in the background
k create deployment story --image=nginx:1.25 --replicas=2
sleep 15 ; kill %1
# read the events in order: who did what -> "deployment-controller: Scaled up replica set",
#   "replicaset-controller: Created pod", "default-scheduler: Successfully assigned", "kubelet: Pulling/Created/Started"
k get events --sort-by=.lastTimestamp -o custom-columns=TIME:.lastTimestamp,FROM:.source.component,REASON:.reason,MSG:.message | tail -12
```

**Optimistic concurrency: two writers, one wins**
```bash
k label deploy story --resource-version=1 owner=me      # stale resourceVersion -> "the object has been modified" (409 Conflict)
k get deploy story -o jsonpath='{.metadata.resourceVersion}{"\n"}'
```

**Look inside etcd (the database behind everything)**
```bash
k -n kube-system exec etcd-lab -- etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/var/lib/minikube/certs/etcd/ca.crt --cert=/var/lib/minikube/certs/etcd/server.crt --key=/var/lib/minikube/certs/etcd/server.key \
  get /registry/deployments/default --prefix --keys-only            # object = key under /registry/<kind>/<ns>/<name>
```

**Who is the leader? Who runs on the node?**
```bash
k -n kube-system get lease                                           # kube-scheduler / kube-controller-manager leader leases
k -n kube-node-lease get lease                                       # node heartbeats
minikube ssh -p lab -- ls /etc/kubernetes/manifests                  # control-plane components are "static pods" run by the kubelet
minikube ssh -p lab -n lab-m02 -- sudo crictl ps                     # the actual containers on a worker (containerd)
k get pod -l app=story -o wide
```

**Prove the controller loop: break reality, watch it get fixed in seconds**
```bash
k delete pods -l app=story ; k get pods -l app=story -w
```

**Learn.** `kubectl → API server → etcd`. Controllers, the scheduler and kubelets never call each other: each **watches** the API server and reacts to changes. Writes use `resourceVersion` for optimistic locking. The kubelet turns "pod assigned to me" into containers through containerd. That's the whole system.

---

## Lab 16. Break-it drills (20 min)

Break each on purpose, diagnose with only `get / describe / logs / events`, then fix. Hints are in comments; try before reading them.

```bash
# 1. Pending forever
k run d1 --image=nginx --overrides='{"spec":{"nodeSelector":{"disk":"nvme"}}}'
k describe pod d1 | tail -4              # no node has label disk=nvme -> label a node or fix selector

# 2. CrashLoopBackOff
k run d2 --image=busybox:1.36 -- sh -c 'echo failing; exit 1'
k logs d2 ; k get pod d2 -w              # restarts with growing back-off; the cause is in the logs

# 3. Service with no endpoints (wrong selector)
k create deployment d3 --image=nginx:1.25
k expose deploy d3 --port=80 --selector=app=wrong
k get endpointslices -l kubernetes.io/service-name=d3     # empty -> fix: k delete svc d3; k expose deploy d3 --port=80

# 4. Missing config
k run d4 --image=nginx --overrides='{"spec":{"containers":[{"name":"d4","image":"nginx","envFrom":[{"configMapRef":{"name":"nope"}}]}]}}'
k describe pod d4 | tail -4              # CreateContainerConfigError: configmap "nope" not found

# 5. Readiness never passes
k create deployment d5 --image=nginx:1.25
k patch deploy d5 -p '{"spec":{"template":{"spec":{"containers":[{"name":"nginx","readinessProbe":{"httpGet":{"path":"/nope","port":80}}}]}}}}'
k get pods -l app=d5 ; k describe pod -l app=d5 | grep -i unhealthy | head -2

# 6. Forbidden
k get pods -n kube-system --as=system:serviceaccount:default:default      # read the error: it names verb, resource, namespace

# 7. OOM (Lab 6) and a bad image tag (Lab 1) are drills you've already done

k delete pod d1 d2 d4 ; k delete deploy d3 d5 ; k delete svc d3
```

---

## Lab 17. Clean up

```bash
k delete deploy,svc,hpa,pdb,cronjob,job,ingress --all
k delete namespace dev
minikube delete -p lab
```

---

## Cheat sheet

```
 SEE       get [-o wide|yaml|json|jsonpath|name] [-w] [-A] [-l label] | describe | logs [-f --previous] | events | top
 CREATE    run | create deployment/job/cronjob/cm/secret/sa/role/rolebinding/quota/pdb/ingress/namespace | expose
 CHANGE    scale | set image/env/resources | patch -p '{json}' | label | annotate | taint | edit | rollout undo/restart/pause
 DEBUG     describe (Events!) | logs --previous | exec -it | port-forward | run --rm -it busybox | debug -it POD --image=...
 NODES     cordon | uncordon | drain --ignore-daemonsets | taint
 ACCESS    auth can-i --as=... | create role/rolebinding
 DELETE    delete <kind> <name> | --all | -l label | --grace-period=1 (careful) | --cascade=orphan
 LEARN     explain <kind>.<field> | api-resources | -v=6 (shows the HTTP calls)
```

**Concept map (what each lab taught)**

```
 Pod ─owned by→ ReplicaSet ─owned by→ Deployment      (Labs 1-3: desired state, self-healing, rollouts)
 Service(selector) → ready Pods                        (Lab 4: stable name/IP, DNS, load balancing)
 ConfigMap/Secret → env/files                          (Lab 5)
 requests/limits → scheduling + QoS + OOM              (Lab 6)    nodeSelector/taints/drain → placement (Lab 7)
 probes → traffic + restarts                           (Lab 8)    Job/CronJob → run-to-completion (Lab 9)
 HPA/PDB → scale + disruption control                  (Lab 10)   Namespace/Quota/RBAC → multi-tenancy (Lab 11)
 PVC/StatefulSet/DaemonSet → state + per-node          (Lab 12)   Ingress/NetworkPolicy → edge + firewall (Labs 13-14)
 API server + etcd + watches + kubelet                 (Lab 15)   break-it drills                         (Lab 16)
```

**What this guide deliberately leaves for later:** Helm, CRDs/operators, service meshes, multi-cluster, cloud load balancers/identity, Gateway API, admission webhooks. They all build on the loop you just practised: *declare desired state in the API, controllers make it true.* For internals see `kubernetes-advance.md`; for failures see `kubernetes-debug.md`.
