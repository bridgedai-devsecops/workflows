# BridgedAI Reusable Workflows

This repository provides **reusable GitHub Actions workflows** (`workflow_call`) that compose the BridgedAI public actions.

## Design principles

- Explicit `permissions` on every workflow.
- Third-party actions are pinned to full commit SHAs.
- Optional StepSecurity hardening via `enable-harden-runner` (never required for BridgedAI correctness).
- Reusable workflows use `actions/checkout` with `persist-credentials: false` when no git push is performed.
- **`reusable-release-gate.yml`** chains OIDC auth → context collection → policy evaluation → gate enforcement. Evidence ingestion belongs in a **separate** caller workflow using **`upload-evidence-action`** with API-key secrets (see `docs/github-actions-marketplace-and-customers.md`, Part 3).

## Workflows

- `reusable-release-gate.yml`
- `reusable-pr-trust-preview.yml`
- `reusable-deployment-guard.yml`
- `reusable-slsa-attestation.yml`
- `reusable-container-release.yml`

## StepSecurity + BridgedAI

- **StepSecurity `harden-runner`** focuses on runner egress controls and runtime integrity monitoring.
- **BridgedAI** focuses on artifact identity, evidence, policy decisions, and release safety.

Enable hardening when your security program requires it; BridgedAI remains fully usable without it.

## Versioning

Pin to a semver tag of this repository (for example `v1.0.0`) or a commit SHA.
