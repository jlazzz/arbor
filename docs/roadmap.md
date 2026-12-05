# Roadmap

About 275 hours in total, roughly 28 weeks at 10 hours a week. Progress is tracked in the [tracker page](https://claude.ai/artifact/Sbfv1yXw46UyWggZJvaPHX); this file is the plan.

Stages run in order. Fast snapshots and Live state are side branches at the end; Live state is optional.

## Stage 0: Ground (weeks 0–2, about 20 h)

Removes the biggest unknown, gVisor, before building on it.

- Do the Kubernetes Basics tutorial on kind: deploy, expose and scale a Deployment.
- Write YAML by hand for Pod, Deployment, Service, ConfigMap, Secret, PVC and Job.
- Give a pod a ServiceAccount and Role that let it create pods through the API.
- Exec into a pod from Python with the Kubernetes client and stream the output.
- Run a pod with `runtimeClassName: gvisor` on kind (arm64 nodes on the Mac). Decide go or no-go by the end of week 1. If no-go, use runc locally and gVisor only on GKE.
- Create a GKE cluster with a GKE Sandbox node pool, run one gVisor pod, delete it, note the cost.

## Stage 1: MVP, branchable sandbox (weeks 1–6, about 60 h)

A working demo you can show in an interview in two minutes.

- API endpoint to create and delete a sandbox: a gVisor pod with CPU and memory limits.
- Exec endpoint: run a command, stream stdout and stderr, record exit code, working directory and environment.
- Snapshot after each step: archive the workspace to MinIO, write a tree row to Postgres (parent, command, cwd, env, storage key, size, duration).
- Branch endpoint: a new pod restores any snapshot through an init container.
- Tree view (CLI or small web page) that lets you branch from any node.
- Helm chart for API, Postgres and MinIO; one-command install on kind.
- Deploy to a private GKE cluster using Cloud Storage and Workload Identity; delete it the same day.
- Demo: an LLM agent tries two approaches from one snapshot; record a short video.
- README with architecture diagram, how to run, measured times and known limits.
- Build images for arm64 and amd64 with `docker buildx`: the Mac builds arm64, GKE nodes are usually x86.

## Stage 2: Services, restart them after a fork (about 2 weeks, 15 h)

Makes forks feel live without process checkpointing.

- Let the agent register background services (start command, port, health check) with the API.
- Store the service list with each snapshot.
- An in-pod supervisor restarts the services after restore; a branch is ready only when health checks pass.
- Demo: fork a sandbox with a dev server running and call it from both branches.

## Stage 3: Platform, ship it like a platform team (about 3 weeks, 30 h)

- Terraform for the GKE cluster, node pools, bucket and IAM.
- GitHub Actions: lint, test, build multi-arch images, push to Artifact Registry.
- Argo CD syncs the Helm chart from the `arbor-gitops` repo; dev and prod values files.
- No public endpoint: reach the API through `kubectl port-forward` or IAP, with API-key auth.
- Readiness and liveness probes, requests and limits on every component.
- Scan images with Trivy and sign them with cosign in CI.
- Budget alert in Cloud Billing and `terraform destroy` when idle, to stay inside the $300 free credit.

## Stage 4: Operator, sandbox as a Kubernetes API (about 4 weeks, 40 h)

- Learn enough Go: the Tour of Go plus one small CLI.
- kubebuilder project with Sandbox, Snapshot and Branch CRDs.
- Reconcile loop creates pods and sets status conditions; the API only writes custom resources.
- Finalizers remove stored data when a Snapshot is deleted; TTL garbage collection.
- Controller tests with envtest, run in CI.
- Compare with kubernetes-sigs/agent-sandbox: reuse its Sandbox CRD or write up why not.
- Leader election with two controller replicas.

## Stage 5: Scale, hundreds of sandboxes at once (about 3 weeks, 30 h)

- Warm pool of pre-started sandboxes; measure claim time against cold start.
- Cluster autoscaler with a spot node pool for sandboxes; scale to zero overnight.
- HPA or KEDA on the API; queue requests when capacity runs out.
- k6 load test ramping to N concurrent sandboxes; find the first bottleneck and fix it.
- PodDisruptionBudgets and graceful drain so a node upgrade does not lose work.
- Capacity model: sandboxes per node and cost per sandbox-hour.

## Stage 6: Observe, observability and SLOs (about 2 weeks, 20 h)

- kube-prometheus-stack; latency histograms from the API and controller.
- Grafana dashboard: active sandboxes, snapshot and restore p50 and p99, errors.
- OpenTelemetry traces from API call through controller to pod ready.
- Two SLOs, for example branch ready within a target 99% of the time, with burn-rate alerts.
- Structured logs to Cloud Logging or Loki.

## Stage 7: Secure, multi-tenancy and security (about 2 weeks, 20 h)

- Namespace per tenant with ResourceQuota and LimitRange.
- Default-deny NetworkPolicy and an egress allowlist for sandboxes.
- Pod Security Admission set to restricted on platform namespaces.
- Kyverno or Gatekeeper policy: sandboxes must use gVisor and set limits.
- Threat model: what a hostile agent might try and which layer stops it.

## Stage 8: Fast snapshots (side branch, about 3 weeks, 25 h)

- Save only changed files: content-addressed chunks, deduplicated across branches.
- Benchmark full archive, incremental and CSI VolumeSnapshot clone on a 1 GB workspace.
- Lazy restore: start the pod before every file has arrived.

## Stage 9: Live state, process checkpoints (optional stretch, 15 h)

- In-cluster route: GKE Pod snapshots with agent-sandbox suspend and resume. Raw `runsc` commands are not available on GKE Sandbox nodes.
- Try `runsc checkpoint` and `runsc restore` on a Linux VM (OrbStack or Lima). A checkpoint restores only on the same CPU type.
- Write-up: filesystem against process snapshots, with your measurements.

## Optional alongside

The CNCF certifications CKAD, then CKA, cover the same core objects as stages 0 to 3.
