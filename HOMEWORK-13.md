# Homework 13 — avatar-service on Kubernetes (minikube)

Files: `k8s/05-avatar-service.yaml` (new), `k8s/up.sh` (builds, loads and waits for avatar-service too).
`avatar-service/Dockerfile` and `.dockerignore` come from Homework 12 (branch `hw-12` merged in).

## Part 1 — Get the image into the cluster

```
$ docker build -t avatar-service:1.0 ./avatar-service
$ docker image ls avatar-service
IMAGE                ID             DISK USAGE   CONTENT SIZE
avatar-service:1.0   a0a140d22096        352MB         96.8MB

$ minikube image ls | grep avatar-service        # before load: nothing
$ minikube image load avatar-service:1.0
$ minikube image ls | grep avatar-service
docker.io/library/avatar-service:1.0
```

**Why minikube cannot use the image from Docker Desktop directly:** minikube is a separate machine
(a node running in its own container/VM) with its own container runtime and its own image store.
`docker build` puts the image only into Docker Desktop's store. The kubelet on the minikube node
looks only in the node's store, or pulls from a registry, and `avatar-service` is in no registry.
`minikube image load` copies the image into the node's store.

**If the tag were `:latest`:** for `:latest` Kubernetes defaults `imagePullPolicy` to `Always`, so the
kubelet would try to pull `docker.io/library/avatar-service:latest` from Docker Hub on every pod start,
fail (it does not exist there) and the pod would hang in `ErrImagePull`/`ImagePullBackOff`. `:latest`
also says nothing about which version runs. An explicit tag (`1.0`) + `IfNotPresent` uses the loaded image.

## Part 2 — The manifest

**Deployment**

| Field | Meaning |
|-------|---------|
| `apiVersion: apps/v1`, `kind: Deployment` | Object type: a controller that keeps N identical pods running and rolls out changes. |
| `metadata.name: avatar-service` | Name of the Deployment. |
| `metadata.namespace: student-news` | Lives next to db, backend and frontend in the app's namespace. |
| `metadata.labels.app: avatar-service` | Label on the Deployment itself, for filtering (`-l app=avatar-service`). |
| `spec.replicas: 1` | Exactly one pod (why: see below). |
| `spec.selector.matchLabels.app` | Which pods this Deployment owns: all with `app=avatar-service`. Must match the template labels. |
| `spec.template.metadata.labels` | Label put on every created pod; the selector and the Service find pods by it. |
| `containers[].name` | Container name inside the pod (shown in events, used by `kubectl logs -c`). |
| `image: avatar-service:1.0` | The image loaded in Part 1, with an explicit version. |
| `imagePullPolicy: IfNotPresent` | Use the image already on the node; pull only if it is missing. |
| `ports[].containerPort: 8090` | The port the app listens on (`PORT` default). |
| `securityContext.runAsNonRoot: true` | Kubernetes refuses to start the container if it would run as root. |
| `runAsUser: 10001`, `runAsGroup: 10001` | Run as the `app` user/group created in the Dockerfile (`USER 10001:10001`). |
| `allowPrivilegeEscalation: false` | The process cannot gain more privileges than it started with (e.g. via setuid). |

**Service**

| Field | Meaning |
|-------|---------|
| `apiVersion: v1`, `kind: Service`, `name`, `namespace` | A stable name `avatar-service` in `student-news`, resolvable by cluster DNS. |
| `type: ClusterIP` | A virtual IP reachable only inside the cluster. |
| `selector.app: avatar-service` | Traffic goes to the pods with this label. |
| `ports: port 8090 → targetPort 8090` | Service port 8090 is forwarded to container port 8090. |

**Deployment → ReplicaSet → Pods:** labels and owner references. The Deployment creates a
ReplicaSet for each version of its pod template (name = deployment + template hash, e.g.
`avatar-service-5bcd894688`). The ReplicaSet keeps `replicas` pods matching the selector
`app=avatar-service` (+ `pod-template-hash`) and creates them from the template
(`avatar-service-5bcd894688-55lkl`). Each object has `ownerReferences` to its parent, so deleting
the Deployment deletes everything below it.

**From `kubectl apply` to a running container:**
1. **kubectl** sends the manifest to the **kube-apiserver**, which validates it and stores it in **etcd**.
2. **kube-controller-manager**: the Deployment controller creates a ReplicaSet, the ReplicaSet controller creates the Pod (no node yet).
3. **kube-scheduler** picks a node with enough free resources and writes it into the pod (`Scheduled` event).
4. **kubelet** on that node sees the pod, asks the **container runtime** to get the image and start the container, and reports the status back to the API server.
5. **kube-proxy** routes the Service's IP to the pod, so `avatar-service:8090` reaches it.

**Why 1 replica:** there is no volume, each pod stores pictures in its own `/data/avatars`.
With 2 replicas an upload would land on one pod and the Service could send the next GET to the
other pod → 404.

## Part 3 — Proof

**1. `kubectl get deployment,pods,svc -n student-news`**
```
NAME                             READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/avatar-service   1/1     1            1           20m
deployment.apps/backend          2/2     2            2           6d14h
deployment.apps/db               1/1     1            1           6d14h
deployment.apps/frontend         2/2     2            2           6d14h

NAME                                  READY   STATUS    RESTARTS      AGE
pod/avatar-service-5bcd894688-z4ngf   1/1     Running   0             35s
pod/backend-7566898784-g4nln          1/1     Running   3 (22m ago)   6d14h
pod/backend-7566898784-h56rk          1/1     Running   3 (22m ago)   6d14h
pod/db-6b55b998cb-h8qvd               1/1     Running   1 (23m ago)   6d14h
pod/frontend-5fc4d95589-58pwj         1/1     Running   0             35s
pod/frontend-5fc4d95589-5tp22         1/1     Running   0             32s

NAME                     TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)    AGE
service/avatar-service   ClusterIP   10.108.42.187    <none>        8090/TCP   20m
service/backend          ClusterIP   10.111.95.16     <none>        8080/TCP   6d14h
service/db               ClusterIP   10.101.92.11     <none>        5432/TCP   6d14h
service/frontend         ClusterIP   10.110.123.244   <none>        8080/TCP   6d14h
```

**2. Smoke test** (port-forwards 8080, 5173, 8090 running)
```
ok    GET /health -> 200
ok    POST /avatars/smoke-test-595 -> 201
ok    GET /avatars/smoke-test-595 -> 200
ok    downloaded image matches the upload byte for byte
ok    DELETE /avatars/smoke-test-595 -> 204
ok    GET /avatars/smoke-test-595 after delete -> 404
PASS: avatar-service at http://localhost:8090 works
```

**3. UI** — screenshot `hw13-ui.png`.

**4. `kubectl get pods -A`**
```
NAMESPACE      NAME                               READY   STATUS    RESTARTS
kube-system    coredns-559f6c778d-789x8           1/1     Running   1
kube-system    etcd-minikube                      1/1     Running   1
kube-system    kindnet-vlrz8                      1/1     Running   1
kube-system    kube-apiserver-minikube            1/1     Running   1
kube-system    kube-controller-manager-minikube   1/1     Running   1
kube-system    kube-proxy-g8hq2                   1/1     Running   1
kube-system    kube-scheduler-minikube            1/1     Running   1
kube-system    storage-provisioner                1/1     Running   2
student-news   avatar-service-5bcd894688-z4ngf    1/1     Running   0
student-news   backend-7566898784-g4nln           1/1     Running   3
student-news   backend-7566898784-h56rk           1/1     Running   3
student-news   db-6b55b998cb-h8qvd                1/1     Running   1
student-news   frontend-5fc4d95589-58pwj          1/1     Running   0
student-news   frontend-5fc4d95589-5tp22          1/1     Running   0
```
`kubectl get pods` → `No resources found in default namespace.` Without `-n`, kubectl uses the
context's current namespace, `default`. Our pods are in `student-news`; `-A` shows all namespaces
(including the control-plane pods in `kube-system`).

**5. Delete the pod** — `kubectl delete pod -n student-news -l app=avatar-service`, watched with `-w`:
```
avatar-service-5bcd894688-55lkl   0/1     ContainerCreating   0   0s
avatar-service-5bcd894688-z4ngf   1/1     Terminating         0   45s
avatar-service-5bcd894688-z4ngf   0/1     Error               0   45s
avatar-service-5bcd894688-55lkl   1/1     Running             0   0s
```
The ReplicaSet saw 0 of 1 pods and immediately created a new one. (`Error` on the old pod: the JVM
exits with code 143 on SIGTERM.) The port-forward printed `lost connection to pod` and had to be
started again.

- **Picture after reload:** gone (`GET /avatars/news-1` → 404; the post itself is still there). The
  picture was written into the old container's filesystem; the new pod starts from the clean image.
  The post survives because Postgres stores it on a PersistentVolumeClaim.
- **Why two replicas are worse:** each pod has its own disk, so pictures would be spread over pods.
  The Service load-balances requests, so a picture uploaded to pod A returns 404 whenever the GET
  goes to pod B, even without any pod being deleted.

**6. A bad tag** (`image: avatar-service:9.9`, `kubectl apply`)
```
NAME                              READY   STATUS             RESTARTS   AGE
avatar-service-5bcd894688-55lkl   1/1     Running            0          108s
avatar-service-6df7b75857-9fhwr   0/1     ImagePullBackOff   0          15s

Events:
  Normal   Scheduled  15s               default-scheduler  Successfully assigned student-news/avatar-service-6df7b75857-9fhwr to minikube
  Warning  Failed     14s               kubelet            Failed to pull image "avatar-service:9.9": ... pull access denied, repository does not exist or may require authorization
  Warning  Failed     14s               kubelet            Error: ErrImagePull
  Normal   BackOff    13s               kubelet            Back-off pulling image "avatar-service:9.9"
  Warning  Failed     13s               kubelet            Error: ImagePullBackOff
  Normal   Pulling    0s (x2 over 15s)  kubelet            Pulling image "avatar-service:9.9"
```
- **Why `kubectl logs` does not help:** logs are the output of a running container, but this
  container never started because the image could not be obtained. `kubectl logs` answers
  `container "avatar-service" ... is waiting to start: trying and failing to pull image`. The reason
  is in the pod's events (`kubectl describe pod`), written by the kubelet.
- The old pod kept running: the rolling update only removes old pods once new ones are available.
- **Fix:** tag back to `1.0`, `kubectl apply` → `deployment "avatar-service" successfully rolled out`;
  the broken pod is terminated, `avatar-service-5bcd894688-55lkl` is `1/1 Running`,
  `/health` → `{"status":"ok"}`.
