---
title: "dstack"
category: technology
status: stable
sources: [docs/state-of-the-art.md, docs/research-notes.md]
updated: 2026-12-28
---

# dstack

> Open-source framework (github.com/Dstack-TEE) that runs Docker apps in
> confidential VMs with a key management service that releases keys only to
> attested code. It is the most widely used TEE layer for agents in 2026:
> Phala Cloud, NEAR AI Cloud (and through it Brave Leo) and many agent
> projects run on it.

## Details

- **Apps, not machines:** an `app_id` owns keys derived by the KMS; any CVM
  that attests as that app gets them, so bodies are swappable
  ([attestation-gated-key-release](attestation-gated-key-release.md)).
- **On-chain governance:** KMS and upgrade policy can live on Base/Ethereum;
  AppAuth supports a timelock (about 48 h) on upgrades; the DevProof / ERC-733
  draft formalises stages 0–3.
- **Releases:** v0.6.1 (Oct 2026) fixed the guest-agent `/logs` bug;
  v0.6.6 (20 Nov 2026) anchored SEV-SNP TCB policy to AMD bulletins, added
  key-epoch crossing and `dstack-key-recovery`; v0.6.7 (1 Dec 2026) measures
  the app key epoch in RTMR3, MrConfigV3 and KMS certificates, adds a TDX
  hardware key provider (`tdx-seal`, no KMS or SGX), and with `secure_time`
  on refuses a host-controlled clock. Data disks are not migrated
  across key epochs by default. v0.6.8 (11 Dec 2026, published
  06:46 UTC) adds post-quantum TLS (`X25519MLKEM768`) on the KMS and
  gateway, TLS 1.3 on the gateway proxy, and a per-app OS image list
  that applies once the owner calls `setAllowAnyOsImage(false)` (the
  flag stays on after the upgrade). SEV-SNP firmware 1.58+ version-5
  reports are accepted. Guest OS tags are `os-v0.6.8`. SDKs unchanged
  (Rust, Python, and JS 0.6.0; Go v0.6.1). Gateway kTLS offloads TLS
  1.3 only on Linux 6.14+. v0.6.9 (27 Dec 2026, published 10:42 UTC)
  boots HGX H200 in Protected PCIe mode under the default GPU policy,
  and makes `sev-snp` and `tdx-seal` always seal to the current TCB.
  Existing CVMs on those providers must be migrated before the VMM is
  upgraded; rolling the VMM back does not restore the old sealing
  parameters. Guest OS tag `os-v0.6.9`. No SDK is published with this
  release (Rust, Python, and JS stay at 0.6.0; Go at v0.6.1).
- **Watch 28 Dec:** v0.6.9. `next` tip `4d2b062faa45` is the H200
  PPCIe merge (#1643).
- **Watch 12 Dec:** v0.6.8. `next` also merged a formal-verification
  overview (#1754, 11 Dec 23:27 UTC). The map cell for formal
  verification of critical paths is still TODO.
- **Watch 11 Dec:** release still v0.6.7. `next` merged three pulls on
  10 Dec after 02:00 UTC: guest-OS release tags (#1748), JS SDK TypeScript 5
  (#1733), safe syscall wrappers (#1747). Not a release.
- **Watch 9 Dec:** release still v0.6.7. `next` merged #1709 at 01:10 UTC:
  `dstackup` requires KMS 0.6.6+, renders the 0.6 listener layout, and
  registers attested root epoch 0. Not a release.
- **Watch 5 Dec:** release still v0.6.7. Main merged three pulls on 4 Dec
  after 02:00 UTC: GPU host slot (#1710), volume reflink pack (#1706),
  SEV-SNP v5 reports (#1704). Not a release. near/mpc 3.20.0 targets
  dstack 0.6.5, not 0.6.7.
- **Zero-downtime upgrade:** two CVMs with the same `app_id`, GetKey-sealed
  state handover; 0 of 503 requests failed vs a 65 s outage in place
  (Andrew Miller, 15 Nov 2026).
- Brave Leo's private chats pin dstack OS measurements in their verifier
  (Oct 2026).

## How it serves the organism

The default way to give an agent a body whose host cannot read its keys, and
to move between bodies without losing them.

## How it fails

- Platform wrapper bugs, not silicon, have been the real breaches:
  [phala-dstack-incident-2026-10](phala-dstack-incident-2026-10.md) (env vars
  read via `/logs`), [phala-inference-breach-2026-11](phala-inference-breach-2026-11.md).
- Mostly TDX; cross-vendor is new.
- Whoever controls the upgrade policy steers the app
  ([op-self-authorized-succession](op-self-authorized-succession.md)).
- **Survival rule:** never keep secrets in container environment variables.
- v0.6.7: an app with `secure_time` on no longer boots on AWS, and a disk left
  at an older key epoch stops the boot. SEV-SNP secure time needs QEMU >=
  11.2, which the release notes say is not released yet.

## Related

[phala-cloud](phala-cloud.md) · [near-ai-cloud](near-ai-cloud.md) · [andrew-miller](andrew-miller.md) · [flashbots](flashbots.md)

## Sources

- dstack repository — <https://github.com/Dstack-TEE/dstack>
- dstack paper, arXiv 2509.11555 — <https://arxiv.org/abs/2509.11555>
- dstack v0.6.1 security release — <https://github.com/Dstack-TEE/dstack/releases/tag/v0.6.1>
- dstack v0.6.9 (27 Dec 2026) — <https://github.com/Dstack-TEE/dstack/releases/tag/v0.6.9>
- dstack v0.6.8 (11 Dec 2026) — <https://github.com/Dstack-TEE/dstack/releases/tag/v0.6.8>
- dstack #1709 (merged 9 Dec 2026, not a release) — <https://github.com/Dstack-TEE/dstack/pull/1709>
- dstack-tutorial (DevProof, timelocks) — <https://github.com/amiller/dstack-tutorial>
- ERC-733 — <https://www.erc733.org/>
- Brave Leo verifier — <https://github.com/brave/near-verifier>
