# AWS, Docker and Kubernetes Interview Q&A: Practical and Scenario Based

Level: mid to senior. For full stack and backend engineers.
Style: short, simple sentences. Technical points and code are kept.
Examples use a Go service with Postgres and RabbitMQ (like this repo). The ideas work for Node.js, Java or any language.

## Contents

- Part 1: Docker
- Part 2: Kubernetes
- Part 3: AWS
- Part 4: CI/CD and DevOps habits
- Part 5: Quick-fire round
- Interview tips

---

# Part 1: Docker

## D1. What is the difference between an image and a container?

**Answer:**
- An **image** is a read-only package. It has the app, libraries and files.
- A **container** is a running copy of an image. It has a thin writable layer on top.

You can start many containers from one image. When a container is deleted, its writable layer is lost. So never keep important data inside a container.

---

## D2. Scenario: Your Go image is 1.2 GB. Make it small and safe.

**Answer:**
Use a **multi-stage build**. Build in one stage. Copy only the binary to a tiny final stage.

```dockerfile
# ---- build stage ----
FROM golang:1.25 AS build
WORKDIR /src

# copy go.mod first: Docker caches this layer
COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" \
    -o /out/controlplane ./cmd/controlplane

# ---- final stage ----
FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/controlplane /controlplane
EXPOSE 8080
USER nonroot:nonroot
ENTRYPOINT ["/controlplane"]
```

Why this is good:
- Final image is about 15 to 25 MB.
- No shell and no compiler. Attackers have fewer tools.
- Runs as a non-root user.
- Copying `go.mod` first makes builds fast. Dependencies are cached until `go.mod` changes.

Also add a `.dockerignore` file (`.git`, `node_modules`, `*.md`, `.env`).

---

## D3. Scenario: A Node.js image rebuilds all dependencies on every small code change. Why?

**Answer:**
Docker caches layers in order. If one layer changes, all layers after it are rebuilt.

Bad: copy all code first, then install.

```dockerfile
COPY . .
RUN npm ci
```

Good: copy only the package files first.

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:22-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=build /app/dist ./dist
USER node
CMD ["node", "dist/server.js"]
```

---

## D4. What is the difference between `CMD` and `ENTRYPOINT`? And `COPY` and `ADD`?

**Answer:**
- `ENTRYPOINT`: the main program. Hard to override.
- `CMD`: default arguments. Easy to override at `docker run`.
- Use together: `ENTRYPOINT ["app"]` and `CMD ["--port=8080"]`.
- Use the **exec form** (`["app"]`), not the shell form (`app`). With exec form the app is PID 1 and receives SIGTERM. This allows graceful shutdown.
- `COPY` copies files. `ADD` also unpacks tar files and fetches URLs. Prefer `COPY`. It is more predictable.

---

## D5. Scenario: `docker stop` takes 10 seconds, then kills the app. Why?

**Answer:**
Docker sends SIGTERM. If the app does not handle it, Docker waits 10 seconds and sends SIGKILL.

Common causes:
1. Shell form `CMD npm start`. The shell is PID 1. It does not pass the signal to the app.
2. The app does not listen for SIGTERM.

Fixes:
- Use exec form: `CMD ["node", "server.js"]`.
- Handle the signal in code (see graceful shutdown in the Go Q&A).
- If you need an init process, use `docker run --init` or `tini`.

---

## D6. Scenario: How do you run app, Postgres and RabbitMQ locally? The app must wait for the DB.

**Answer:**
Use Docker Compose with health checks.

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: example
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 3s
      retries: 10

  mq:
    image: rabbitmq:3-management
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "-q", "ping"]
      interval: 10s
      retries: 10

  api:
    build: .
    ports: ["8080:8080"]
    environment:
      DATABASE_URL: postgres://postgres:example@db:5432/postgres?sslmode=disable
      AMQP_URL: amqp://guest:guest@mq:5672/
    depends_on:
      db:
        condition: service_healthy
      mq:
        condition: service_healthy

volumes:
  pgdata:
```

Notes:
- Containers talk by **service name** (`db`, `mq`), not `localhost`.
- `depends_on` alone only waits for start, not for ready. Use `condition: service_healthy`.
- Use a **volume** for DB data. Without it, data is lost when the container is removed.
- Also make the app retry the DB connection at startup. This is safer in production.

---

## D7. Scenario: Container exits right after start. How do you debug?

**Answer:**
Steps:

```bash
docker ps -a                       # see exit code
docker logs <container>            # read the error
docker inspect <container> --format '{{.State.ExitCode}} {{.State.OOMKilled}}'
docker run -it --entrypoint sh <image>   # open a shell inside the image
docker exec -it <container> sh     # shell in a running container
```

Common exit codes:
- `0`: finished normally (the main process ended).
- `1`: app error.
- `137`: killed (SIGKILL). Often out of memory (OOM).
- `139`: segmentation fault.
- `143`: stopped by SIGTERM.

---

## D8. Docker security: what are the basic rules?

**Answer:**
- Run as non-root (`USER`).
- Use small, trusted base images (distroless, alpine). Pin versions. Do not use `latest`.
- Do not put secrets in the image or in `ENV` in the Dockerfile. They stay in image layers.
- Scan images (Trivy, ECR scanning) in CI.
- Use a read-only filesystem when possible: `docker run --read-only`.
- Drop capabilities: `--cap-drop=ALL`.
- Do not run `--privileged` or mount `docker.sock` into containers.

BuildKit secret mount (secret is not saved in the image):

```dockerfile
# syntax=docker/dockerfile:1
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
```

```bash
docker build --secret id=npmrc,src=$HOME/.npmrc .
```

---

## D9. What are Docker networks and volumes? When do you use each type?

**Answer:**
Networks:
- `bridge` (default): containers on one host. Use a user-defined bridge so names resolve.
- `host`: shares the host network. Fast, but no isolation.
- `none`: no network.

Storage:
- **Volume**: managed by Docker. Best for databases.
- **Bind mount**: a host folder. Good for local development (live reload).
- **tmpfs**: memory only. Good for temporary secrets.

---

# Part 2: Kubernetes

## K1. Explain the main objects in simple words.

**Answer:**

| Object | What it does |
|---|---|
| Pod | One or more containers that run together. The smallest unit. |
| Deployment | Keeps N pods running. Handles rolling updates and rollback. |
| ReplicaSet | Created by a Deployment. Keeps the pod count. |
| Service | Stable name and IP for a group of pods. Does load balancing. |
| Ingress | HTTP routing from outside to Services (host and path rules). |
| ConfigMap | Non-secret settings. |
| Secret | Sensitive settings (base64, not encrypted by default). |
| StatefulSet | For apps that need stable identity and storage (databases). |
| DaemonSet | One pod on every node (log agents). |
| Job / CronJob | Run once / run on a schedule. |
| HPA | Scales pod count by CPU, memory or custom metrics. |
| PVC / PV | Request for storage / the storage itself. |

---

## K2. Scenario: Write a production-ready Deployment for the API.

**Answer:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: controlplane
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0   # never go below 3 ready pods
      maxSurge: 1
  selector:
    matchLabels:
      app: controlplane
  template:
    metadata:
      labels:
        app: controlplane
    spec:
      terminationGracePeriodSeconds: 30
      securityContext:
        runAsNonRoot: true
        runAsUser: 65532
      containers:
        - name: api
          image: myrepo/controlplane:1.4.2    # fixed tag, not latest
          ports:
            - containerPort: 8080
          envFrom:
            - configMapRef:
                name: controlplane-config
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: controlplane-secret
                  key: database-url
          resources:
            requests:            # used for scheduling
              cpu: "200m"
              memory: "128Mi"
            limits:              # hard cap
              memory: "256Mi"
          readinessProbe:
            httpGet: { path: /readyz, port: 8080 }
            periodSeconds: 5
            failureThreshold: 3
          livenessProbe:
            httpGet: { path: /healthz, port: 8080 }
            initialDelaySeconds: 10
            periodSeconds: 10
          startupProbe:
            httpGet: { path: /healthz, port: 8080 }
            failureThreshold: 30
            periodSeconds: 2
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: ["ALL"] }
---
apiVersion: v1
kind: Service
metadata:
  name: controlplane
spec:
  selector:
    app: controlplane
  ports:
    - port: 80
      targetPort: 8080
```

---

## K3. What is the difference between liveness, readiness and startup probes?

**Answer:**
- **Readiness:** "Can this pod get traffic now?" If it fails, the pod is removed from the Service. It is not restarted.
- **Liveness:** "Is this pod stuck?" If it fails, Kubernetes restarts the container.
- **Startup:** "Has the app finished starting?" Liveness and readiness wait until it passes. Good for slow starters.

Common mistake: checking the database in the **liveness** probe. If the DB is down, all pods restart again and again. This makes the outage worse. Check dependencies in **readiness** only. Keep liveness simple.

---

## K4. Scenario: A pod is in `CrashLoopBackOff`. What do you do?

**Answer:**
It means the container starts, crashes, and Kubernetes waits longer each time before retry.

```bash
kubectl get pods
kubectl describe pod <pod>            # events, exit code, reason (OOMKilled?)
kubectl logs <pod>                    # current logs
kubectl logs <pod> --previous         # logs of the crashed run
kubectl get events --sort-by=.lastTimestamp
```

Common causes:
1. App error at start (bad config, cannot reach DB).
2. Missing Secret or ConfigMap.
3. `OOMKilled`: memory limit too low (exit code 137).
4. Liveness probe too strict. It kills a slow-starting app.
5. Wrong command or entrypoint.

---

## K5. Scenario: A pod is stuck in `Pending`.

**Answer:**
The scheduler cannot place it. Run `kubectl describe pod <pod>` and read the Events.

Common causes:
- Not enough CPU or memory on nodes (requests too high).
- Node selector, taint or affinity does not match.
- PVC cannot bind (no storage available or wrong zone).
- Node group is at max size (cluster autoscaler cannot add nodes).

---

## K6. Scenario: `ImagePullBackOff`. What are the causes?

**Answer:**
- Wrong image name or tag.
- Private registry and no `imagePullSecrets`. On EKS, the node role needs ECR read permission.
- Registry rate limit (Docker Hub). Use ECR or a pull-through cache.
- Network cannot reach the registry (private subnet without NAT or VPC endpoint).

---

## K7. Scenario: Pod is `Running` but the Service gives no response. How do you debug?

**Answer:**
Check step by step.

```bash
kubectl get endpoints controlplane          # empty = no pods selected or none ready
kubectl get pods --show-labels              # do labels match Service selector?
kubectl describe svc controlplane           # port and targetPort correct?
kubectl port-forward pod/<pod> 8080:8080    # does the app work directly?
kubectl run tmp --rm -it --image=busybox -- wget -qO- http://controlplane
```

Usual causes:
1. Label and selector do not match.
2. `targetPort` is wrong.
3. Readiness probe fails, so the pod has no endpoint.
4. App listens on `127.0.0.1` instead of `0.0.0.0`.
5. A NetworkPolicy blocks the traffic.

---

## K8. Scenario: Deploy a new version with no downtime, and roll back if it is bad.

**Answer:**
Use a RollingUpdate (see K2). Make sure of these:
- Readiness probe is correct. New pods get traffic only when ready.
- `maxUnavailable: 0` keeps full capacity.
- Graceful shutdown in the app. Add a short `preStop` sleep so the load balancer removes the pod first.

```yaml
lifecycle:
  preStop:
    exec:
      command: ["sleep", "5"]
```

Commands:

```bash
kubectl set image deploy/controlplane api=myrepo/controlplane:1.4.3
kubectl rollout status deploy/controlplane
kubectl rollout undo deploy/controlplane          # rollback
kubectl rollout history deploy/controlplane
```

For higher safety use **canary** or **blue/green** (Argo Rollouts, or weighted routing in ALB).

---

## K9. Scenario: Traffic spikes at noon. Scale the app automatically.

**Answer:**
Use HPA. Pods must have CPU **requests**. HPA uses them to calculate percent.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: controlplane
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: controlplane
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 65
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300   # avoid flapping
```

Notes:
- HPA adds pods. **Cluster Autoscaler** or **Karpenter** adds nodes.
- For queue workers, scale by queue length with **KEDA**.
- HPA does not help if the DB is the bottleneck. More pods means more DB connections.

---

## K10. Scenario: How do you manage configuration and secrets safely?

**Answer:**
- **ConfigMap** for normal settings. **Secret** for sensitive values.
- A Kubernetes Secret is only base64. Anyone with read access can decode it. Enable encryption at rest and strict RBAC.
- Better: keep secrets in AWS Secrets Manager. Sync with **External Secrets Operator** or the **Secrets Store CSI driver**.
- Never commit secrets to Git. Use Sealed Secrets or SOPS if you must keep them in Git.
- Env vars do not update on a running pod. A mounted volume does update, but the app must re-read it.
- To roll pods after a config change, add a hash annotation (Helm) or use a tool like Reloader.

---

## K11. What is the difference between resource `requests` and `limits`?

**Answer:**
- **Request:** the amount the scheduler reserves. Used to place the pod.
- **Limit:** the maximum allowed.

What happens when the limit is crossed:
- **CPU:** the container is **throttled** (slowed). It is not killed.
- **Memory:** the container is **OOMKilled**.

QoS classes:
- `Guaranteed`: requests = limits for all containers. Evicted last.
- `Burstable`: requests lower than limits.
- `BestEffort`: no requests or limits. Evicted first.

Advice: set memory request = memory limit. Be careful with CPU limits. They can cause throttling and high latency. Many teams set CPU requests only.

For Go, set `GOMEMLIMIT` to about 80% of the memory limit. For Node.js, set `--max-old-space-size`.

---

## K12. Scenario: Database migrations. How do you run them in Kubernetes?

**Answer:**
Options:
1. **Job** (or Helm pre-upgrade hook) that runs before the new Deployment. Simple and common.
2. **Init container**. Runs on every pod start. Many pods may race. Use a DB advisory lock.
3. Run from CI/CD.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: migrate-1-4-3
spec:
  backoffLimit: 2
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: myrepo/controlplane:1.4.3
          command: ["/controlplane", "migrate"]
```

Always make migrations **backward compatible** (expand and contract). The old pods are still running during a rolling update.

---

## K13. What is the difference between Deployment and StatefulSet? Should you run Postgres in Kubernetes?

**Answer:**
- Deployment: pods are the same and replaceable. Random names.
- StatefulSet: stable names (`db-0`, `db-1`), stable storage per pod, ordered start.

Running a production database in Kubernetes is possible with an operator, but it is hard (backups, failover, upgrades). Many teams use a managed service like **RDS or Aurora** instead. Keep Kubernetes for stateless apps.

---

## K14. How do Services and Ingress work? What are the Service types?

**Answer:**
- `ClusterIP` (default): internal only.
- `NodePort`: opens a port on every node. Rarely used in production.
- `LoadBalancer`: creates a cloud load balancer (NLB on AWS).
- `ExternalName`: DNS alias to an outside name.
- **Ingress**: one entry point with host and path rules. On EKS use the AWS Load Balancer Controller. It creates an ALB.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
spec:
  ingressClassName: alb
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: controlplane
                port:
                  number: 80
```

Inside the cluster, pods call each other by DNS: `controlplane.default.svc.cluster.local`.

---

## K15. How do you control who can do what? (RBAC, NetworkPolicy)

**Answer:**
- **RBAC:** Role (permissions) and RoleBinding (who gets them). Use the least privilege. Give each app its own ServiceAccount.
- **NetworkPolicy:** by default all pods can talk to all pods. Add a policy to restrict it.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-allow-api-only
spec:
  podSelector:
    matchLabels: { app: db }
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels: { app: controlplane }
      ports:
        - port: 5432
```

NetworkPolicy needs a CNI that supports it (Calico, Cilium, VPC CNI with the policy feature enabled).

---

## K16. Scenario: A node is being drained for upgrade. How do you keep the app available?

**Answer:**
Use a **PodDisruptionBudget** and spread pods across nodes and zones.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: controlplane
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: controlplane
```

```yaml
# in the pod spec
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: ScheduleAnyway
    labelSelector:
      matchLabels: { app: controlplane }
```

---

## K17. Helm vs Kustomize? What is GitOps?

**Answer:**
- **Helm:** templates with values and releases. Good for packaging and third-party charts.
- **Kustomize:** patches plain YAML per environment. No templates. Built into `kubectl`.
- **GitOps (Argo CD, Flux):** Git is the source of truth. A controller in the cluster syncs Git to the cluster. Benefits: audit trail, easy rollback (`git revert`), no manual `kubectl apply`.

---

## K18. Useful kubectl commands for daily work

```bash
kubectl get pods -A -o wide
kubectl top pods                               # needs metrics-server
kubectl logs -f deploy/controlplane --tail=100
kubectl exec -it <pod> -- sh
kubectl debug -it <pod> --image=busybox --target=api   # debug distroless pod
kubectl describe node <node>
kubectl get events -A --sort-by=.lastTimestamp
kubectl rollout restart deploy/controlplane
kubectl auth can-i create pods --as system:serviceaccount:default:app
kubectl diff -f manifest.yaml                  # preview changes
```

---

# Part 3: AWS

## A1. Scenario: Design a simple, highly available 3-tier web app on AWS.

**Answer:**

```text
Route 53 (DNS)
   |
CloudFront (CDN) + WAF  ---> S3 (static React files)
   |
ALB (public subnets, 2-3 AZs)
   |
ECS Fargate / EKS pods (private subnets, 2-3 AZs)
   |
RDS or Aurora Multi-AZ (private DB subnets)
   +-- ElastiCache Redis (private)
   +-- SQS / SNS for async work
```

Key points:
- Use at least 2 Availability Zones.
- Only the load balancer is public. App and DB are in private subnets.
- Security groups: ALB -> app on port 8080 -> DB on 5432. Nothing else.
- Use NAT Gateway or VPC endpoints so private apps can reach AWS services.
- Secrets in Secrets Manager. Logs and metrics in CloudWatch.
- Infrastructure as Code (Terraform or CDK).

---

## A2. Scenario: Explain VPC, subnets, route tables, security groups and NACLs.

**Answer:**
- **VPC:** your private network in AWS.
- **Public subnet:** route table has a route to an **Internet Gateway**.
- **Private subnet:** no direct internet route. Outbound goes through a **NAT Gateway**.
- **Security Group:** firewall at the instance or ENI level. **Stateful** (return traffic is allowed). Allow rules only.
- **NACL:** firewall at the subnet level. **Stateless** (you must allow return traffic). Allow and deny rules.
- **VPC Endpoint:** private access to AWS services (S3, DynamoDB, ECR, SQS) without NAT. It saves cost and is safer.

Tip: allow a security group as the source, not an IP.
Example: "DB allows 5432 from the app security group."

---

## A3. Scenario: An app in a private subnet cannot reach the internet or S3. What do you check?

**Answer:**
1. Route table of that subnet: is there `0.0.0.0/0` -> NAT Gateway?
2. NAT Gateway is in a **public** subnet and has an Elastic IP.
3. Security group outbound rules.
4. NACL rules (both directions, and ephemeral ports 1024-65535).
5. For S3 use a **Gateway VPC Endpoint**. Check its route and policy.
6. DNS: `enableDnsSupport` and `enableDnsHostnames` on the VPC.

Cost tip: NAT Gateway charges per GB. Large S3 or ECR traffic through NAT is expensive. Use VPC endpoints.

---

## A4. Scenario: How do you give your app access to S3 without storing keys?

**Answer:**
Use **IAM roles**. Never put access keys in code, images or env files.

- EC2: instance profile.
- ECS: task role.
- EKS: **IRSA** (IAM Roles for Service Accounts) or EKS Pod Identity.
- Lambda: execution role.

Least-privilege policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::my-app-uploads/tenant-data/*"
    }
  ]
}
```

Go code. The SDK finds role credentials automatically:

```go
cfg, err := config.LoadDefaultConfig(ctx)
if err != nil {
    return err
}
s3c := s3.NewFromConfig(cfg)
```

---

## A5. Scenario: How do IAM policies work? What is the evaluation order?

**Answer:**
1. By default everything is **denied**.
2. An explicit **Allow** gives access.
3. An explicit **Deny** always wins.
4. **SCPs** (Organizations) and **permission boundaries** only set the maximum. They do not grant access.
5. For cross-account access, both sides must allow it.

Debug tools: IAM Policy Simulator, CloudTrail (find the denied call), IAM Access Analyzer.

---

## A6. Scenario: Users upload 2 GB videos. Do not send the files through your API. How?

**Answer:**
Use **S3 pre-signed URLs**. The API creates a short-lived URL. The client uploads straight to S3.

```go
func (s *Service) UploadURL(ctx context.Context, key string) (string, error) {
    ps := s3.NewPresignClient(s.s3)
    req, err := ps.PresignPutObject(ctx, &s3.PutObjectInput{
        Bucket:      aws.String("my-app-uploads"),
        Key:         aws.String(key),
        ContentType: aws.String("video/mp4"),
    }, s3.WithPresignExpires(10*time.Minute))
    if err != nil {
        return "", err
    }
    return req.URL, nil
}
```

For large files use **multipart upload**. S3 then triggers an event (to SQS or Lambda) for processing.

Security: private bucket, Block Public Access ON, encryption (SSE-S3 or SSE-KMS), validate size and type, short expiry, CORS only for your domain.

---

## A7. Scenario: Choose between EC2, ECS, EKS, Fargate and Lambda.

**Answer:**

| Option | Best for | Trade-off |
|---|---|---|
| EC2 | Full control, special hardware | You patch and scale it |
| ECS on Fargate | Simple containers, small team | Less flexible, no node access |
| ECS on EC2 | Containers with cost control | You manage nodes |
| EKS | Many services, Kubernetes skills, portability | Higher complexity and cost |
| Lambda | Event-driven, spiky traffic, short tasks (max 15 min) | Cold starts, limits, hard local test |
| App Runner / Beanstalk | Very quick web app hosting | Less control |

A good senior answer: "I start simple. Fargate or Lambda. I move to EKS only when I need Kubernetes features or have many teams."

---

## A8. Scenario: Pick the right database on AWS.

**Answer:**
- **RDS / Aurora (PostgreSQL, MySQL):** relational data, transactions, joins. Default choice.
- **DynamoDB:** key-value at huge scale, predictable low latency. You must design by access pattern.
- **ElastiCache (Redis):** cache, sessions, rate limits, leaderboards.
- **DocumentDB / MongoDB Atlas:** document model.
- **OpenSearch:** full-text search and log analytics.
- **S3 + Athena:** cheap analytics on files.

High availability for RDS:
- **Multi-AZ:** automatic failover (HA). Not for read scaling.
- **Read replicas:** scale reads. Replica lag exists (eventual consistency).
- Turn on automated backups and point-in-time recovery. Test your restore.
- Use **RDS Proxy** with Lambda or many pods to control connection counts.

---

## A9. Scenario: How do you design DynamoDB for "get orders by customer, newest first"?

**Answer:**
Design from the access pattern.

- Partition key: `customer_id`.
- Sort key: `created_at#order_id`.

```go
out, err := ddb.Query(ctx, &dynamodb.QueryInput{
    TableName:              aws.String("orders"),
    KeyConditionExpression: aws.String("customer_id = :c"),
    ExpressionAttributeValues: map[string]types.AttributeValue{
        ":c": &types.AttributeValueMemberS{Value: customerID},
    },
    ScanIndexForward: aws.Bool(false), // newest first
    Limit:            aws.Int32(20),
})
```

Rules:
- Avoid `Scan` on big tables.
- Avoid hot partitions. Choose a key with many different values.
- Use a GSI for other query patterns.
- Use conditional writes for uniqueness and optimistic locking (`attribute_not_exists(pk)`).

---

## A10. Scenario: Process background jobs reliably. SQS or SNS or EventBridge or Kinesis?

**Answer:**
- **SQS:** a queue. One consumer group takes each message. Use for jobs and decoupling.
- **SNS:** pub/sub fan-out. One message goes to many subscribers (many SQS queues).
- **EventBridge:** event bus with rules, schedules and SaaS or AWS events.
- **Kinesis / MSK (Kafka):** ordered streams, replay, high throughput.
- **Step Functions:** workflows with steps, retries and waits.

Common pattern: SNS topic -> several SQS queues -> workers.

**SQS must-knows:**
- Standard queue: at-least-once, order not guaranteed. **Handle duplicates.**
- FIFO queue: order per message group and deduplication. Lower throughput.
- **Visibility timeout:** set it longer than your max processing time. If not, the message appears again while still processing.
- **DLQ** with `maxReceiveCount` for poison messages.
- Use long polling (`WaitTimeSeconds=20`).
- Delete the message only after success.

```go
for {
    out, err := sqsc.ReceiveMessage(ctx, &sqs.ReceiveMessageInput{
        QueueUrl:            aws.String(queueURL),
        MaxNumberOfMessages: 10,
        WaitTimeSeconds:     20,
    })
    if err != nil {
        slog.Error("receive", "err", err)
        continue
    }
    for _, m := range out.Messages {
        if err := handle(ctx, m); err != nil {
            continue // not deleted: it will return after the visibility timeout
        }
        sqsc.DeleteMessage(ctx, &sqs.DeleteMessageInput{
            QueueUrl:      aws.String(queueURL),
            ReceiptHandle: m.ReceiptHandle,
        })
    }
}
```

---

## A11. Scenario: Lambda is slow on the first request, and it overloads the database. What do you do?

**Answer:**
**Cold start** reduce:
- Smaller package. Fewer dependencies.
- Compiled languages (Go, Rust) start fast. For Java use SnapStart.
- Provisioned Concurrency for latency-critical paths.
- Avoid VPC-heavy setup when not needed (it is much better now, but check).
- Init clients outside the handler. They are reused on warm calls.

```go
var ddb *dynamodb.Client // created once per container

func init() {
    cfg, _ := config.LoadDefaultConfig(context.Background())
    ddb = dynamodb.NewFromConfig(cfg)
}

func handler(ctx context.Context, ev events.SQSEvent) error { /* ... */ return nil }
```

**DB overload:** each Lambda has its own connection. 1000 concurrent Lambdas means 1000 connections. Use **RDS Proxy**, set **reserved concurrency**, or use DynamoDB.

Remember: Lambda with SQS is at-least-once. Make handlers idempotent. Use partial batch response (`ReportBatchItemFailures`).

---

## A12. Scenario: Your AWS bill doubled this month. How do you investigate?

**Answer:**
1. **Cost Explorer:** group by service, then by account, tag and usage type.
2. Common causes:
   - NAT Gateway data processing.
   - Cross-AZ and internet data transfer.
   - Forgotten resources (unattached EBS, old snapshots, idle load balancers).
   - CloudWatch Logs ingestion (debug logs left on).
   - Over-sized instances, or no autoscale-down.
   - Large S3 request or storage costs.
3. Fix:
   - **Tag** everything. Use cost allocation tags.
   - **Budgets** and anomaly detection alerts.
   - Savings Plans or Reserved Instances for steady load. Spot for fault-tolerant jobs.
   - S3 lifecycle rules (move to IA or Glacier, expire old data).
   - Log retention period. Sample debug logs.
   - Right-size using Compute Optimizer.

---

## A13. Scenario: How do you make the system survive an AZ failure? A region failure?

**Answer:**
**AZ failure:**
- Run app in at least 2 or 3 AZs behind an ALB.
- RDS Multi-AZ. ElastiCache with replicas.
- Do not depend on a single NAT Gateway if cost allows (one per AZ).

**Region failure (disaster recovery):** choose by RTO (time to recover) and RPO (data you can lose).

| Strategy | RTO / RPO | Cost |
|---|---|---|
| Backup and restore | Hours | Lowest |
| Pilot light | Tens of minutes | Low |
| Warm standby | Minutes | Medium |
| Active-active | Near zero | Highest |

Tools: Route 53 failover, S3 cross-region replication, Aurora Global Database, DynamoDB Global Tables. **Test the failover.** Untested DR does not work.

---

## A14. Scenario: How do you secure an AWS workload?

**Answer:**
- Least-privilege IAM. Roles, not users and keys. MFA on root and admins.
- Private subnets for apps and DBs. Tight security groups.
- Encrypt at rest (KMS) and in transit (TLS, ACM certificates).
- Secrets Manager or SSM Parameter Store. Rotate secrets.
- WAF and Shield on public endpoints.
- CloudTrail, GuardDuty, Security Hub, AWS Config.
- S3 Block Public Access.
- Multi-account setup with AWS Organizations and SCPs.
- Patch and scan images (ECR scanning, Inspector).

Read a secret in Go:

```go
sm := secretsmanager.NewFromConfig(cfg)
out, err := sm.GetSecretValue(ctx, &secretsmanager.GetSecretValueInput{
    SecretId: aws.String("prod/controlplane/db"),
})
if err != nil {
    return err
}
dsn := aws.ToString(out.SecretString)
```

Cache the secret. Do not call it on every request.

---

## A15. Scenario: Build a CloudWatch alarm strategy. What do you monitor?

**Answer:**
Use the four golden signals: latency, traffic, errors, saturation.

- ALB: `HTTPCode_Target_5XX_Count`, `TargetResponseTime`, `UnHealthyHostCount`.
- ECS or EKS: CPU, memory, restarts.
- RDS: CPU, `FreeableMemory`, `DatabaseConnections`, replica lag, free storage.
- SQS: `ApproximateAgeOfOldestMessage`, DLQ message count. A DLQ greater than 0 should alert.
- Lambda: errors, throttles, duration.
- Use **structured JSON logs** and **CloudWatch Logs Insights**.
- Use X-Ray or OpenTelemetry for traces.
- Alert on user pain (error rate, latency), not only on CPU.

---

## A16. Scenario: Serve a React app globally and fast.

**Answer:**
- Build static files. Put them in a private S3 bucket.
- **CloudFront** in front, with Origin Access Control (OAC). The bucket is not public.
- Cache: long TTL for hashed files (`app.3f2a.js`). Short TTL or no-cache for `index.html`.
- SPA routing: return `index.html` for 403 or 404 errors.
- Invalidate `/index.html` after deploy.
- HTTPS with an ACM certificate (in `us-east-1` for CloudFront).
- API behind the same CloudFront domain (path `/api/*` -> ALB). This avoids CORS issues.

---

## A17. Infrastructure as Code: show a small Terraform example.

**Answer:**
Why IaC: repeatable, reviewed in pull requests, versioned, easy to recreate.

```hcl
terraform {
  backend "s3" {
    bucket         = "my-tf-state"
    key            = "prod/app.tfstate"
    region         = "eu-west-1"
    dynamodb_table = "tf-locks"   # state locking
    encrypt        = true
  }
}

resource "aws_sqs_queue" "dlq" {
  name                      = "tasks-dlq"
  message_retention_seconds = 1209600
}

resource "aws_sqs_queue" "tasks" {
  name                       = "tasks"
  visibility_timeout_seconds = 120
  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.dlq.arn
    maxReceiveCount     = 5
  })
}
```

Good habits:
- Remote state with locking.
- Run `terraform plan` in the pull request. Apply from CI only.
- Small modules. Separate state per environment.
- Never put secrets in state or in code. State can contain secrets, so encrypt it and restrict access.

---

## A18. Scenario: EKS basics. What do you need to know?

**Answer:**
- AWS runs the control plane. You run worker nodes (managed node groups, Karpenter, or Fargate).
- **VPC CNI:** pods get real VPC IPs. Plan the subnet sizes. You can run out of IPs.
- **AWS Load Balancer Controller:** creates ALB and NLB from Ingress and Service.
- **IRSA / Pod Identity:** IAM roles per ServiceAccount.
- **Karpenter or Cluster Autoscaler:** adds nodes.
- **EBS CSI driver** for volumes. EBS is tied to one AZ. **EFS** works across AZs.
- Upgrade the cluster version regularly (a new minor version about every 4 months). Upgrade control plane first, then nodes.
- Logs and metrics: CloudWatch Container Insights, or Prometheus and Grafana.

---

# Part 4: CI/CD and DevOps habits

## C1. Scenario: Design a CI/CD pipeline for a containerized service.

**Answer:**

```text
Pull request:   lint -> unit tests (-race) -> build image -> scan -> integration tests
Merge to main:  build image -> push to ECR (tag = git SHA) -> deploy to staging
                -> smoke tests -> manual approval -> deploy to production
                -> watch metrics -> auto rollback on high errors
```

Example GitHub Actions job:

```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]

permissions:
  id-token: write      # for OIDC to AWS: no long-lived keys
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with: { go-version-file: go.mod }
      - run: go vet ./...
      - run: go test -race ./...

  build:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/gha-deploy
          aws-region: eu-west-1
      - uses: aws-actions/amazon-ecr-login@v2
        id: ecr
      - run: |
          IMAGE=${{ steps.ecr.outputs.registry }}/controlplane:${{ github.sha }}
          docker build -t $IMAGE .
          docker push $IMAGE
```

Good points: OIDC instead of stored AWS keys, image tag = git SHA (traceable and immutable), same image goes from staging to production.

---

## C2. Scenario: A release causes errors in production. What do you do first?

**Answer:**
1. **Stop the pain first.** Roll back (`kubectl rollout undo`, or redeploy the last good SHA). Debug after.
2. Check dashboards: error rate, latency, recent deploys.
3. Check logs and traces for the new version.
4. Communicate: status page, incident channel.
5. After recovery: write a blameless post-mortem with root cause, timeline, and action items.

Prevention: canary releases, feature flags, automated rollback on alarms, backward-compatible DB changes.

---

## C3. Twelve-factor habits that matter for containers

**Answer:**
- Config from environment, not from files in the image.
- One image for all environments.
- Logs go to stdout and stderr. The platform collects them.
- Stateless processes. State goes to DB, Redis or S3.
- Fast start and graceful stop.
- Dev and production should be similar (same Compose services as production).
- Admin tasks (migrations) run as one-off jobs.

---

# Part 5: Quick-fire round

| Question | Short answer |
|---|---|
| `docker stop` vs `docker kill`? | `stop` sends SIGTERM then SIGKILL. `kill` sends SIGKILL (or a chosen signal) now. |
| `docker exec` vs `docker run`? | `exec` runs in an existing container. `run` creates a new one. |
| What is a Docker layer? | One step of the build. Layers are cached and shared. |
| Alpine vs distroless? | Alpine has a shell and musl libc. Distroless has no shell and is smaller in attack surface. |
| Pod vs container? | A pod holds one or more containers. They share network and storage. |
| What is a sidecar? | A helper container in the same pod (proxy, log shipper). |
| Init container? | Runs to completion before the app containers start. |
| ClusterIP vs headless Service? | Headless (`clusterIP: None`) returns the pod IPs directly. Used with StatefulSets. |
| What does `kubectl apply` do? | Declarative create or update from a file. |
| Taint and toleration? | Taint repels pods from a node. Toleration lets a pod ignore it. |
| Node affinity vs nodeSelector? | Affinity is more flexible (soft and hard rules). |
| What is etcd? | The key-value store with all cluster state. Back it up (EKS manages it). |
| S3 consistency? | Strong read-after-write consistency now. |
| S3 storage classes? | Standard, Intelligent-Tiering, Standard-IA, Glacier tiers. Use lifecycle rules. |
| EBS vs EFS vs S3? | EBS: block disk for one instance and one AZ. EFS: shared file system. S3: object storage. |
| ALB vs NLB? | ALB: layer 7 (HTTP, path routing). NLB: layer 4 (TCP, very fast, static IP). |
| Security group vs NACL? | SG is stateful at instance level. NACL is stateless at subnet level. |
| IAM user vs role? | User has long-term keys. Role gives temporary credentials. Prefer roles. |
| What is KMS? | Managed encryption keys. Used for envelope encryption of data. |
| Route 53 routing types? | Simple, weighted, latency, failover, geolocation. |
| Auto Scaling policy types? | Target tracking (simple, best), step, scheduled. |
| SQS vs SNS? | SQS is a queue (pull). SNS is pub/sub (push). |
| What is a Lambda layer? | Shared code or libraries attached to functions. |
| What is the shared responsibility model? | AWS secures the cloud. You secure what you put in the cloud. |
| What is a Savings Plan? | A 1 or 3 year spend commitment for a discount. |

---

# Interview tips

1. **Start with the goal.** Say what you protect: availability, cost, security or speed.
2. **Name a trade-off.** Example: "Fargate is simple. EKS is more flexible but more work."
3. **Think about failure.** "What if a pod, node or AZ dies?"
4. **Debug in order.** Symptom, then logs, then events, then metrics, then change history.
5. **Say "least privilege", "immutable images", "idempotent", "backward compatible".** These show a senior mindset.
6. **Be honest.** If you have not used a service, say what you know and how you would learn it.
7. **Tell a short real story.** One outage you fixed is worth more than ten definitions.
