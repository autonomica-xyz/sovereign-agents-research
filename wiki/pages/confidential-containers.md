---
title: "Confidential Containers (CoCo)"
category: compute
status: seed
sources: []
updated: 2026-12-29
---

# Confidential Containers (CoCo)

> A CNCF sandbox project (`confidential-containers/confidential-containers`,
> v0.24.0 released 25 Nov 2026) that runs standard OCI containers inside
> hardware-enforced Trusted Execution Environments (Intel TDX, AMD SEV-SNP,
> Intel SGX) on Kubernetes via [Kata Containers](agent-sandboxes.md). Active
> 6-week release cadence in late 2026, with cloud deployments including Azure
> AKS Kata CoCo confidential agent sandboxes.

## Details

- **Architecture:** wraps each Kubernetes pod inside a hardware-encrypted VM
  managed by Kata Containers (`kata-containers/kata-containers`, v4.5.0,
  18 Dec 2026). The container image, environment variables, and memory remain
  encrypted from the host OS and cluster control plane; attestation and key
  release are handled by the CoCo Trustee / Key Broker Service (KBS).
- **Release cadence:** v0.24.0 shipped 25 Nov 2026 (Apache-2.0, ★429 on the
  community umbrella repo), shipping every 6 weeks across Intel TDX, AMD
  SEV-SNP, IBM SE, and NVIDIA Confidential Computing GPUs.
- **Agent workload adoption (late 2026):** Red Hat (16 Dec 2026) and Azure
  AKS documented Kata CoCo as a confidential sandbox layer for running
  untrusted AI agent workloads and private models on shared Kubernetes nodes.

## How it serves the organism

Provides a vendor-neutral, Kubernetes-native alternative to single-vendor
enclave platforms ([dstack](dstack.md), [oasis-rofl](oasis-rofl.md),
[google-confidential-space](google-confidential-space.md)). Because CoCo runs
standard OCI images, an organism packaged as a container can migrate across
any bare-metal or cloud cluster supporting TDX or SEV-SNP without rewriting
for a proprietary enclave SDK.

## How it fails

- **Hardware TEE limits apply:** inherits every microarchitectural, firmware,
  and physical-interposer weakness of [intel-tdx](intel-tdx.md) and
  [amd-sev-snp](amd-sev-snp.md) ([tee-landscape](tee-landscape.md)).
- **KBS trust anchor:** if the Key Broker Service is run by the cloud operator,
  that operator still controls key release ([attestation-gated-key-release](attestation-gated-key-release.md)).
- **Operational complexity:** running a full Kubernetes + Kata + CoCo + Trustee
  stack is heavier than single-VM runners like [dstack](dstack.md).

## Related

[tee-landscape](tee-landscape.md) · [intel-tdx](intel-tdx.md) · [amd-sev-snp](amd-sev-snp.md) · [dstack](dstack.md) · [agent-sandboxes](agent-sandboxes.md)

## Sources

- Confidential Containers (v0.24.0, Nov 2026) — <https://github.com/confidential-containers/confidential-containers>
- Kata Containers (v4.5.0, Dec 2026) — <https://github.com/kata-containers/kata-containers>
- Red Hat Developer, "Sandboxing and confidential computing for agents and models" (16 Dec 2026) — <https://developers.redhat.com/articles/2026/12/16/sandboxing-and-confidential-computing-for-agents-and-models>
