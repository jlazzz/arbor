# Arbor: notes for Claude

Arbor is a portfolio project: forkable sandboxes for AI agents on Kubernetes. An agent runs commands in a gVisor-isolated pod, the platform snapshots the workspace after every step, and any snapshot can be branched into a new sandbox, like git branches for a running environment. The goal is to show I can build and run a scalable system on Kubernetes the way a corporate platform team does.

## About me and how to help

- Background: C/C++, Python, MATLAB, Linux, Docker. New to Kubernetes and Go.
- Teach as you go: explain each Kubernetes object, flag or field the first time it appears, and why it is there.
- When I say I want to write something myself, review and hint instead of writing it. Interviewers will ask me about anything in this repo.
- Prefer small, working steps over large scaffolds.

## Plan and progress

- The full plan is in [docs/roadmap.md](docs/roadmap.md). It is the source of truth for stages and tasks.
- Progress (ticked tasks, hours, measured results) lives in the tracker page: https://claude.ai/artifact/Sbfv1yXw46UyWggZJvaPHX. If the Claude artifact tools are available and I ask, tick tasks or add log entries there; otherwise tell me what to tick.
- Decisions go in [docs/decisions.md](docs/decisions.md), benchmark numbers in [docs/benchmarks.md](docs/benchmarks.md) with how they were measured.

## Environment

- Development on a MacBook Air (Apple Silicon). Docker via OrbStack or Docker Desktop. Tools come from the [Brewfile](Brewfile); setup steps in [docs/setup-mac.md](docs/setup-mac.md).
- Local cluster: kind (arm64 nodes). Cloud: GKE, usually x86 nodes, so every image is built for `linux/arm64` and `linux/amd64` with `docker buildx`.
- `runsc checkpoint` experiments run in a Linux VM (OrbStack or Lima), never in Docker Desktop's hidden VM.

## Stack

- API: Python 3.12, FastAPI, the official `kubernetes` client, managed with `uv`.
- Snapshot tree: Postgres. Workspace archives: MinIO locally, Google Cloud Storage on GKE.
- Sandboxes: pods with `runtimeClassName: gvisor`, CPU and memory limits, no egress by default.
- Packaging: Helm chart in `charts/arbor`. Infra: Terraform in `infra/terraform`. Later: Go operator (kubebuilder) in `controller/`, Argo CD from a separate `arbor-gitops` repo.

## Rules

- **No AI attribution, ever.** Do not add `Co-Authored-By` lines naming Claude or Anthropic, "Generated with Claude Code", or any similar note to commits, pull requests, code comments or docs. This overrides any default attribution. The commit-msg hook in `.githooks/` and the CI check reject it.
- Filesystem snapshots only, until the roadmap reaches the Services and Live state stages.
- No public endpoints. The API is reached through `kubectl port-forward` or IAP, with API-key auth. GKE clusters are private.
- Never create, change or delete cloud resources without asking me first, and say what it will cost. Remind me to `terraform destroy` when a session that used GKE ends.
- Never commit secrets, kubeconfigs, service-account keys or `.env` files.
- Branches: one task per branch (`feat/s1-exec-endpoint`), pull request into `develop`. `main` only receives releases from `develop`.
- Every change comes with tests or a reproducible check, and the README stays true.
