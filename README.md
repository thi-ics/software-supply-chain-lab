# Software Supply Chain Lab — Compatibility Probe

This repository is the disposable GitHub integration probe for the THI Inter-Cloud Security software-supply-chain laboratory. It is not the student guide yet.

The app is deliberately dependency-free. Its `/healthz` endpoint checks that the container starts; no model provider or API key is needed.

The workflow currently tests GHCR publication, Cosign keyless signing and attestations, GitHub Artifact Attestation provenance/SBOM, and Trivy scans. Workflow and policy details remain subject to the compatibility test and instructor review.
