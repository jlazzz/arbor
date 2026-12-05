# Arbor

Forkable sandboxes for AI agents on Kubernetes.

An agent runs commands in a gVisor-isolated pod. After every step Arbor snapshots the workspace, and any snapshot can be branched into a new sandbox, so an agent (or a person) can go back to any point and try a different path, like git branches for a running environment.

> Status: stage 0, learning the ground. Nothing runs yet. Progress is tracked in the [roadmap](docs/roadmap.md).

## How it works

```
Agent ──► Arbor API ──► Controller ──► Sandbox pods (gVisor)
                │                              │
                └──── Postgres (snapshot tree) └──► Object storage (workspace archives)
```

1. **Run**: the API executes a command in the sandbox pod and streams the output back.
2. **Snapshot**: the workspace is archived to object storage, and a tree node records parent, command, working directory and environment.
3. **Branch**: a new pod starts and its init container restores the chosen snapshot.
4. **Diverge**: the agent continues from that point; both branches stay browsable.

Version 1 saves the filesystem only. A later stage restarts background services by replaying their start commands, and a stretch stage explores live process checkpoints.

## Repository layout

| Path | Contents | Stage |
|---|---|---|
| `api/` | Python control-plane API | MVP |
| `charts/arbor/` | Helm chart | MVP |
| `deploy/kind/` | kind cluster config and gVisor setup | Ground |
| `infra/terraform/` | GKE, buckets, IAM | Platform |
| `controller/` | Go operator with Sandbox, Snapshot and Branch CRDs | Operator |
| `loadtest/` | k6 load tests | Scale |
| `docs/` | Roadmap, decisions, benchmarks, setup | All |

## Getting started

See [docs/setup-mac.md](docs/setup-mac.md). How work is done in this repo: [CONTRIBUTING.md](CONTRIBUTING.md).

## Results

Measured numbers will be published in [docs/benchmarks.md](docs/benchmarks.md) as each stage lands.

## License and security

Licensed under the [Apache License 2.0](LICENSE). To report a vulnerability, see [SECURITY.md](SECURITY.md).
