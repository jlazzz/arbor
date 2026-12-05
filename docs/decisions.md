# Decisions

Newest first. Each entry: date, decision, why, and what would make us revisit it.

## 2026-12-04: Filesystem snapshots only in version 1

- **Decision:** snapshot the workspace filesystem after each step; do not save process memory.
- **Why:** agent steps are separate commands, so saving the working directory and environment with each snapshot is enough to replay a path. Process checkpointing is hard, and on GKE it is only available through GKE Pod snapshots.
- **Revisit:** Stage 2 adds restarting background services; Stage 9 explores real checkpoints.

## 2026-12-04: One application repo, plus a GitOps repo later

- **Decision:** everything lives in `arbor` until Stage 3, when Argo CD gets its own `arbor-gitops` repo.
- **Why:** one repo is easiest to review; separating deployment config later mirrors how platform teams work.

## 2026-12-04: Private by default, short-lived cloud

- **Decision:** develop on kind; use GKE only for demos and measurements, deleted the same day. No public endpoints; API-key auth.
- **Why:** stay within the $300 free credit and avoid exposing a service that runs untrusted code.
