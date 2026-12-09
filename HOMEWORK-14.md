# Homework 14 (optional, extra credit): avatar-service — configuration, storage and health checks

**Student:** Mykhailo Naumenko · branch `homework-14`, continued from `homework-13`.

The only file changed is `k8s/05-avatar-service.yaml`. Every command output quoted below is in [`evidence/hw14/`](evidence/hw14/), captured on minikube with the whole stack started by `./k8s/up.sh`.

The `db-credentials` Secret was created with `kubectl create secret generic ... --from-literal`, with a random password, so no Secret manifest and no password is in the repository.

| File | What it shows |
|---|---|
| [`01-deployed.txt`](evidence/hw14/01-deployed.txt) | All pods `1/1`, both PVCs `Bound`, the ConfigMap, and the variables inside the container |
| [`02-persistence.txt`](evidence/hw14/02-persistence.txt) | Upload → delete the pod → new pod → same picture (same SHA-256) |
| [`03-probes-and-resources.txt`](evidence/hw14/03-probes-and-resources.txt) | Probes and resources as Kubernetes sees them, plus measured memory use |
| [`04-break-it.txt`](evidence/hw14/04-break-it.txt) | Wrong `UPLOAD_DIR`: `0/1`, Conditions, Events, `/health` |
| [`05-fixed.txt`](evidence/hw14/05-fixed.txt) | Value put back: `1/1`, `/health` 200, picture still there |

---

## Part 1 — Configuration and storage

### What was added, and its docker-compose.yml counterpart

| Added to `k8s/05-avatar-service.yaml` | What it does | Counterpart in `docker-compose.yml` |
|---|---|---|
| **ConfigMap `avatar-service-config`** with `PORT: "8090"`, `UPLOAD_DIR: /data/avatars`, `MAX_BYTES: "2097152"` | Holds the service's settings outside the image. The values are strings because a ConfigMap only stores strings. | The `environment:` block of the `avatar-service` service, with the same three variables and values |
| **`envFrom: - configMapRef: avatar-service-config`** in the container | Turns every key of the ConfigMap into an environment variable of the container. `01-deployed.txt` shows `MAX_BYTES=2097152`, `PORT=8090` and `UPLOAD_DIR=/data/avatars` inside the pod. | Compose injects `environment:` into the container the same way |
| **PersistentVolumeClaim `avatar-data`**, 1Gi, `ReadWriteOnce` | Asks the cluster for disk that outlives any pod. In minikube the default `standard` class creates it (`Bound`, see below). | The named volume `avatar_data` in the top-level `volumes:` |
| **`volumeMounts: /data/avatars`** plus **`volumes: persistentVolumeClaim: avatar-data`** | Mounts that disk exactly where `UPLOAD_DIR` points, so uploads land on it | `volumes: - avatar_data:/data/avatars` on the service |
| **`securityContext.fsGroup: 10001`** at pod level | Kubernetes makes the mounted volume group-owned by GID 10001, the app's group, and group-writable, and adds 10001 to the process's groups. The non-root process (`uid=10001`) can then write to a volume that the storage driver created as root. | No line of its own. In Compose, a new named volume copies the ownership of the image directory, and the Dockerfile `chown`s `/data` to `app`. A PVC is not seeded from the image, so Kubernetes needs `fsGroup` instead. |
| **`strategy: type: Recreate`** | On a rollout, the old pod is stopped before the new one is started | No counterpart. `docker compose up` always stops the old container before starting the new one: it never runs two of them. |

`kubectl get pvc -n student-news` ([`02-persistence.txt`](evidence/hw14/02-persistence.txt)):

```
NAME            STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
avatar-data     Bound    pvc-29bdfcbf-0f6b-4db4-9036-70ed5a472d53   1Gi        RWO            standard       <unset>                 2m18s
postgres-data   Bound    pvc-81374b07-4efd-442b-bb36-e2f1554f0c89   1Gi        RWO            standard       <unset>                 2m18s
```

On minikube the volume shows up as `drwxrwxrwx root root /data/avatars` (`01-deployed.txt`). minikube's hostPath provisioner creates world-writable directories, so uploads would work here even without `fsGroup`. On a real cluster (EBS, Ceph, GCE PD…) the new volume is root-owned `0755`. Without `fsGroup`, `/health` would then report "permission denied" and every upload would return `500`.

### Why `MAX_BYTES` belongs in a ConfigMap and not in a Secret

A Secret is for values whose *disclosure* is harmful: passwords, tokens, keys. For those, Kubernetes limits who can read them (separate RBAC), keeps them out of `kubectl describe`, and can encrypt them at rest. `MAX_BYTES` is an upload limit. Nothing bad happens if someone reads it, and anyone can learn it anyway by uploading a big file and getting `413`.

Putting it in a Secret would buy no security. It would make the value harder to read and review: it is base64 in `kubectl get -o yaml`, hidden in `describe`, and the manifest could not be committed and diffed like the rest of the configuration. That is why `UPLOAD_DIR` and `PORT` sit next to it in the ConfigMap, while `POSTGRES_PASSWORD` sits in `db-credentials`.

### Why a Deployment whose Pod mounts a ReadWriteOnce volume uses Recreate

`ReadWriteOnce` means the volume can be attached read-write to **one node at a time**. The default strategy, `RollingUpdate`, starts the new pod *first* and removes the old one only when the new one is Ready.

- If the new pod is scheduled on another node, it waits for an attachment the old pod still holds (`Multi-Attach error`). It never becomes Ready, so the old pod is never removed. The rollout hangs until it times out.
- If both pods land on the same node, RWO does not stop them both from mounting it. Then two processes write the same directory at once, which this service was never designed for.

`Recreate` stops the old pod first, so the volume is released, and only then starts the new one. The cost is a few seconds without the service during every rollout. With one replica and one disk, that gap is unavoidable: it is the trade-off for keeping the data. `k8s/02-postgres.yaml` uses `Recreate` for the database for the same reason.

### Proof: the picture survives the pod

[`02-persistence.txt`](evidence/hw14/02-persistence.txt), abridged:

```
$ curl -s -F "file=@hw14-test.png" http://localhost:8090/avatars/news-7
{"id":"news-7","url":"/avatars/news-7","size":1818,"content_type":"image/png"}
$ curl -s -o before.png -w "%{http_code} %{size_download} bytes\n" http://localhost:8090/avatars/news-7
200 1818 bytes

$ kubectl delete -n student-news pod/avatar-service-779d648d48-p4sb4
pod "avatar-service-779d648d48-p4sb4" deleted from student-news namespace
NAME                              READY   STATUS    RESTARTS   AGE
avatar-service-779d648d48-xj4xz   1/1     Running   0          16s

# old port-forward died with the old pod ("lost connection to pod"); start a new one
$ curl -s -o after.png -w "%{http_code} %{size_download} bytes\n" http://localhost:8090/avatars/news-7
200 1818 bytes
$ sha256sum hw14-test.png before.png after.png
0773185972c4d579f1901e590d643b7814a90c3f1925e65f99e57c7484067b95 *hw14-test.png
0773185972c4d579f1901e590d643b7814a90c3f1925e65f99e57c7484067b95 *before.png
0773185972c4d579f1901e590d643b7814a90c3f1925e65f99e57c7484067b95 *after.png

$ kubectl exec -n student-news deploy/avatar-service -- ls -l /data/avatars   # inside the NEW pod
-rw-r--r-- 1 app app 1818 Dec  9 22:26 news-7.png
```

The new pod (`…-xj4xz`) serves byte-for-byte the same picture that was uploaded to the deleted one (`…-p4sb4`). In Homework 13 there was no volume, so the picture was lost with the pod.

---

## Part 2 — Health checks and resources

As Kubernetes sees them ([`03-probes-and-resources.txt`](evidence/hw14/03-probes-and-resources.txt)):

```
    Limits:
      cpu:     500m
      memory:  384Mi
    Requests:
      cpu:      100m
      memory:   192Mi
    Liveness:   tcp-socket :8090 delay=0s timeout=3s period=10s #success=1 #failure=3
    Readiness:  http-get http://:8090/health delay=0s timeout=3s period=10s #success=1 #failure=3
    Startup:    tcp-socket :8090 delay=0s timeout=1s period=5s #success=1 #failure=24
```

| Probe | Check | Why this check |
|---|---|---|
| **startupProbe** | TCP connect to `8090`, every 5 s, up to 24 failures (**120 s**) | Spring Boot needs about 10 s to open the port here: `Starting AvatarServiceApplication` at 22:27:06, `storing avatars` at 22:27:15. The Events show it failing 2–3 times with `connection refused` during that window, which is expected. While it runs, the other two probes are paused, so a slow JVM start (cold node, CPU limit) is never mistaken for a hang. 120 s leaves a wide margin. |
| **readinessProbe** | `GET /health` on `8090`, every 10 s, 3 failures | `/health` is `200` only when `UPLOAD_DIR` exists and is writable, which is exactly "an upload sent to this pod would work". |
| **livenessProbe** | TCP connect to `8090`, every 10 s, 3 failures | See "Which check for liveness" below. |

### What Kubernetes does when each probe fails

- **startupProbe:** while it fails, nothing happens: liveness and readiness are held back and the pod is not Ready. Once it has failed `failureThreshold` times in a row (24 × 5 s), the kubelet **kills and restarts the container**, following the pod's restart policy. If that keeps happening, the pod ends up in `CrashLoopBackOff`.
- **readinessProbe:** the container is **not restarted**. The pod's `Ready` condition turns `False`, and its address is marked `ready=false` in the Service's EndpointSlice. The Service then **sends it no traffic** until the probe passes again. It keeps running for the pod's whole life, not just at start.
- **livenessProbe:** after 3 consecutive failures the kubelet **kills the container and starts it again** in the same pod. `RESTARTS` goes up, and repeated failures lead to `CrashLoopBackOff` with growing back-off.

### Which check I chose for liveness, and why

A **TCP check on the port**, deliberately *not* `/health`. Liveness should answer only one question: "is this process stuck, so that a restart would help?" If the JVM deadlocks or stops accepting connections, the port stops answering and a restart is the right fix.

`/health` fails for reasons a restart cannot fix: a wrong `UPLOAD_DIR`, a full disk, a volume that lost write permission. With `/health` as the liveness check, the break-it exercise below would not show a clear `0/1 Running` with `Readiness probe failed: 503`. It would show a container killed every 30 s, `CrashLoopBackOff`, and logs that disappear with every restart. The backend uses the same split in `03-backend.yaml`: a TCP liveness check, and a readiness check that does real work.

### Resources, and what happens over each limit

Measured in the running pod (cgroup counters, [`03-probes-and-resources.txt`](evidence/hw14/03-probes-and-resources.txt)):

```
memory usage  159248384 bytes = 151Mi
memory limit  402653184 bytes = 384Mi
cpu quota     50000us per 100000us = 0.5 CPU
RSS  COMMAND
170m java
```

- **Requests `100m` CPU / `192Mi`.** The scheduler reserves this much on the node. 192Mi is just above the ~150–170Mi the JVM uses at idle after start. 100m is enough for a service that idles between uploads.
- **Limits `500m` CPU / `384Mi`.** Room for the heap to grow while a 2 MiB multipart upload is buffered and checked, about 2× the measured footprint. Small enough that the whole stack still fits the 2-CPU / 2200 MB minikube from the README.

**Over the memory limit.** Memory cannot be taken back from a running process, so the kernel's OOM killer kills it as soon as the cgroup goes over 384Mi. Kubernetes reports `OOMKilled` (exit code 137) as the last state and restarts the container: `RESTARTS` +1, and `CrashLoopBackOff` if it keeps happening. An upload in progress at that moment fails.

**Over the CPU limit.** CPU time can be withheld, so nothing is killed. The container is **throttled**: once it has used its 50 ms of each 100 ms period, it is paused until the next period. The service gets slower and responses take longer. Startup would take longer too, which is one more reason for the generous startupProbe. A severely throttled container can still fail a probe on timeout, but the limit itself never kills it.

### Break it once: a wrong `UPLOAD_DIR`

[`04-break-it.txt`](evidence/hw14/04-break-it.txt). The ConfigMap was changed and applied, and the Deployment was restarted:

```
-  UPLOAD_DIR: /data/avatars
+  UPLOAD_DIR: /proc/avatars

$ kubectl apply -f k8s/05-avatar-service.yaml
configmap/avatar-service-config configured
$ kubectl rollout restart deployment/avatar-service -n student-news
```

`kubectl get pods`:

```
NAME                              READY   STATUS    RESTARTS        AGE
avatar-service-5c89fc976f-vtlph   0/1     Running   0               47s
```

`kubectl describe pod`, Conditions and Events:

```
Conditions:
  Type                        Status
  PodReadyToStartContainers   True
  Initialized                 True
  Ready                       False
  ContainersReady             False
  PodScheduled                True
Events:
  Type     Reason     Age                From               Message
  Normal   Scheduled  47s                default-scheduler  Successfully assigned student-news/avatar-service-5c89fc976f-vtlph to minikube
  Normal   Pulled     47s                kubelet            ... Container image "avatar-service:1.0" already present on machine ...
  Normal   Created    47s                kubelet            ... Container created
  Normal   Started    47s                kubelet            ... Container started
  Warning  Unhealthy  32s (x3 over 42s)  kubelet            ... Startup probe failed: dial tcp 10.244.0.11:8090: connect: connection refused
  Warning  Unhealthy  7s (x3 over 26s)   kubelet            ... Readiness probe failed: HTTP probe failed with statuscode: 503
```

The Service has no ready endpoint, and the pod log gives the reason:

```
10.244.0.11  ready=false

WARN ... AvatarStorage : could not create upload directory /proc/avatars: no such file or directory
WARN ... AvatarStorage : upload directory /proc/avatars is missing. /health will return 503 and uploads will fail until this is fixed.
```

What `/health` returns, through a port-forward straight to the pod, because the Service has no ready pod to forward to:

```
$ curl -s -w "\nHTTP %{http_code}\n" http://localhost:8091/health
{"status":"error","detail":"upload directory /proc/avatars is missing"}
HTTP 503
```

**The chain from the wrong value to "no traffic":**

1. `kubectl apply` changes the ConfigMap. The running pod is unaffected: `envFrom` is read only when a container starts.
2. `rollout restart` creates a new pod (`Recreate`: the old one is stopped first). The kubelet builds its environment from the ConfigMap, so the container starts with `UPLOAD_DIR=/proc/avatars`.
3. At startup `AvatarStorage` tries to create `/proc/avatars`. `/proc` is the kernel's virtual procfs, where no one, not even root, can create a directory. The app logs two warnings and keeps running.
4. The port opens, so the **startupProbe** (TCP) passes, and so does the **livenessProbe**. The container is alive and is never restarted: `RESTARTS 0`.
5. The **readinessProbe** calls `GET /health`, which checks the directory and returns **`503`** `upload directory /proc/avatars is missing`. After 3 failures (~30 s) the kubelet sets `ContainersReady` and `Ready` to `False`, so `kubectl get pods` shows `0/1`.
6. The EndpointSlice marks the pod `ready=false`, so the `avatar-service` Service **routes no traffic to it**. Uploads are never sent to a pod that would answer `500`. The news UI sees the service as unavailable and disables the picture field instead of failing on save.

**Value put back** ([`05-fixed.txt`](evidence/hw14/05-fixed.txt)): `UPLOAD_DIR: /data/avatars`, then `kubectl apply` and `rollout restart`:

```
deployment "avatar-service" successfully rolled out
avatar-service-75f4dc48c8-wx44h   1/1     Running   0               16s
10.244.0.12  ready=true
$ curl -s -w "\nHTTP %{http_code}\n" http://localhost:8090/health
{"status":"ok"}
HTTP 200
$ curl -s -o /dev/null -w "%{http_code} %{size_download} bytes\n" http://localhost:8090/avatars/news-7   # picture from Part 1 is still there
200 1818 bytes
```

The picture uploaded in Part 1 is still served after two more pod replacements, because it lives on the PVC.
