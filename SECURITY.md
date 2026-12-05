# Security policy

Arbor runs untrusted, agent-generated code inside sandboxes, so isolation bugs matter.

## Reporting a vulnerability

Please report it privately through GitHub: on this repository's **Security** tab, choose **Report a vulnerability**. Do not open a public issue.

Include what you found, how to reproduce it, and what an attacker could reach (other sandboxes, the node, the cluster API, cloud credentials). I aim to reply within a week.

## Scope

- In scope: sandbox escape, cross-sandbox or cross-tenant access, access to the Arbor API or snapshots without a valid API key, and secrets exposed by the code or Helm chart in this repository.
- Out of scope: vulnerabilities in gVisor, Kubernetes or GKE themselves; please report those to their projects.

## Status

This is a personal portfolio project under active development and has not had a security audit. Do not use it to run untrusted code in production.
