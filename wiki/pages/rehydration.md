---
title: "Rehydration (restoring the organism on a new body)"
category: concept
status: stable
sources: [docs/state-of-the-art.md]
updated: 2026-12-31
---

# Rehydration

> A host can resume a microVM from a snapshot it trusts, and a blob store can keep the bytes. Key release onto a new boot does not prove the disk is the latest one. No fetched system boots only the latest state on a host the seized machine cannot also start. Checked 31 Dec 2026.

## Details

The map cell carried one `prototype` label and a pointer at the drive page. That label fits a restore someone runs. It is early about a latest-state boot the old host cannot also start.

### The maturity split

**Firecracker snapshot — `production` as a host-trusted resume. Not an agent organ.** [snapshot-support.md](https://github.com/firecracker-microvm/firecracker/blob/e865bee5d6f4/docs/snapshotting/snapshot-support.md) at commit [e865bee5d6f4](https://github.com/firecracker-microvm/firecracker/commit/e865bee5d6f4) (23 Dec 2026). A snapshot saves guest memory and emulated hardware state. Disk files are managed by the user, not by Firecracker. Loading maps the memory file `MAP_PRIVATE` and faults pages on demand. The doc calls that very fast and prints no millisecond. The performance section says create and resume depend on memory size, vCPU count, and device count. It prints no byte example. A full snapshot writes the full guest memory. Diff snapshots are still in developer preview. cgroups v1 has high restore latency. No number is attached. Snapshotting is not available for Nitro Sandboxes, which have no paused state.

The threat model trusts the host, the host API, and the snapshot files. Integrity of the vm state file is a 64-bit CRC, called a partial check against accidental corruption. The memory file and the disk files are not covered. Users are told to encrypt snapshots when they cross a trust boundary. The design allows sharing memory pages and read-only disks between multiple microVMs. Network connectivity is not guaranteed after resume. A snapshot must resume on identical software and hardware. The only exception the doc prints, and does not recommend in production, is a `{m5n,m6i,m6a}.metal` snapshot taken on host kernel 5.10 and restored on 6.1, not the reverse, and not onto a different instance type. A snapshot taken on `m6i.metal` (Ice Lake) cannot be restored on `m5n.metal` (Cascade Lake).

**dstack disk plus KMS — `production` as key release onto a disk the operator still holds. `research` as a latest-state boot.** [security-model.md](https://github.com/Dstack-TEE/dstack/blob/dd4fc77d5577/docs/security/security-model.md) at commit [dd4fc77d5577](https://github.com/Dstack-TEE/dstack/commit/dd4fc77d5577) (28 Dec 2026). Disk encryption protects confidentiality at rest, not integrity: the LUKS2 volume has no authentication tag. Default ZFS checksums every block and fails the read. ext4 does not checksum file data. Neither filesystem proves the attached disk is the latest state. An infrastructure operator can withhold, delete, replace, or restore an earlier valid encrypted disk image. Rollback-resistant state has to be a monotonic version in an external service or a ledger.

[cvm-boundaries.md](https://github.com/Dstack-TEE/dstack/blob/dd4fc77d5577/docs/security/cvm-boundaries.md) at the same commit. `requirements.ephemeral_data_disk` (since 0.6.3, default false) formats an empty data disk before app code runs. After guest OS 0.6.8, that option also uses a random key that exists only in guest memory, so a rolled-back image from a boot with the option on cannot be decrypted. Releases 0.6.3 to 0.6.8 use the app disk key: whoever holds that key and an old image can decrypt it. `requirements.unsafe_allow_disk_migration` (since 0.6.7, default false, strongly discouraged) re-keys a disk left at an older KMS epoch and keeps the volume key. Any copy of the old LUKS header can still read and modify the disk after the migration. `sev-snp` and `tdx-seal` derive keys from the CPU hardware sealing key on the current host. Those keys do not travel. VMM-managed swtpm can persist a restart and offers no protection against the host.

**Walrus bytes — `production` as erasure-coded storage. Not a boot.** [Storage costs](https://docs.wal.app/docs/system-overview/storage-costs), page last-modified 21 Dec 2026. Storage is a fixed $0.023/GB/month, billed on encoded size: about 4.5 times the original, plus 64 MB of metadata per blob. A 1 GB blob pays for roughly 4.56 GB. A 1 MB blob pays for roughly 68 MB. The page's own 50 GB example is roughly $62 for one year. Mainnet epoch is 2 weeks. The longest purchase the page prints is about 2 years. You pay WAL for storage and SUI for gas. The page does not start a process. Seal's policy gate is a different page ([walrus-seal](walrus-seal.md)); this price is the bytes.

**Relay state event — `research` as a proposal.** [AI Agent Identity on Nostr](https://ungovernable.tech/kb/ai-agent-identity-nostr/), updated 2026-10-25. OpenAgents' NIP-SA, described there as a proposed protocol, lists a replaceable State event: encrypted state, agent memory, context, using NIP-44. The page prints no byte size and no restore time. It is not a canonical NIP. Kind 30085 on that page is a pull request, not a registered kind.

**AO recall — a claim of continuation, no clock.** [What is AO-Core?](https://hyperbeam.arweave.net/build/introduction/what-is-ao-core.html), dated 25 Nov 2025 on the page. Computations are permanent on Arweave and can be recalled or continued at any time. The page prints no restore time and no price. The process-device URL was a redirect to a name-system homepage and is not used.

**Agent-sole latest-state boot — `theory`.** No system fetched on 31 Dec 2026 opens only the latest state, releases a key that is not sealed to the dead host, and refuses a second copy of the same snapshot.

### What would have to be true

1. The new boot opens the latest state. dstack says the operator can restore an earlier valid disk. The freshness anchor has to live outside the disk.
2. The key is not sealed to the dead CPU. `sev-snp` and `tdx-seal` are. KMS release still leaves the disk image with the operator.
3. The snapshot is not trusted to the host that was seized. Firecracker trusts the host and the snapshot files. The CRC does not cover memory or disks.
4. A second load cannot boot a twin. Firecracker shares memory pages and read-only disks across microVMs.
5. The snapshot can leave the machine it was taken on. The doc requires identical software and hardware, with one newer-kernel exception it does not recommend in production.
6. Restore has a published time. The performance section prints none. "Very fast" is not a number.
7. The bytes are not the life. Walrus stores a blob. It does not boot one.

## How it serves the organism

A copied memory image is how a process outlives one host, if someone still holds the files and a compatible machine. A KMS that releases the disk key to a new attested boot is how the same app opens its disk after a restart. A priced blob store is how the ciphertext outlives the disk.

## How it fails

The host that can copy the snapshot can start it. Firecracker is built for that. dstack's operator can attach an earlier valid disk, and the guest will open it unless the app checks a counter the disk does not hold. A sealing key on the dead CPU does not rehydrate. An ephemeral data disk throws the state away on purpose. A Walrus blob and a proposed relay event are records, not a running process. Network connections are not part of the Firecracker resume.

## Related

[survive](survive.md) · [live-migration](live-migration.md) · [agent-snapshots](agent-snapshots.md) · [rollback-protection](rollback-protection.md) · [anti-twin-quorum](anti-twin-quorum.md) · [walrus-seal](walrus-seal.md) · [attestation-gated-key-release](attestation-gated-key-release.md) · [approaches](approaches.md)

## Sources

- Firecracker snapshot-support.md (commit e865bee5d6f4, 23 Dec 2026) — <https://github.com/firecracker-microvm/firecracker/blob/e865bee5d6f4/docs/snapshotting/snapshot-support.md>
- dstack security-model.md (commit dd4fc77d5577, 28 Dec 2026) — <https://github.com/Dstack-TEE/dstack/blob/dd4fc77d5577/docs/security/security-model.md>
- dstack cvm-boundaries.md (same commit) — <https://github.com/Dstack-TEE/dstack/blob/dd4fc77d5577/docs/security/cvm-boundaries.md>
- Walrus storage costs (page last-modified 21 Dec 2026) — <https://docs.wal.app/docs/system-overview/storage-costs>
- AI Agent Identity on Nostr (updated 2026-10-25) — <https://ungovernable.tech/kb/ai-agent-identity-nostr/>
- What is AO-Core? (25 Nov 2025) — <https://hyperbeam.arweave.net/build/introduction/what-is-ao-core.html>
