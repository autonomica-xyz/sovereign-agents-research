---
title: "Agent sandboxes and microVM isolation (2026)"
category: technology
status: seed
sources: []
updated: 2026-12-29
---

# Agent sandboxes and microVM isolation

> Hardware-virtualized microVMs, user-space kernels, OS jails, and WebAssembly
> runtimes that isolate an agent's tool execution, filesystem, and credentials
> from its host. In 2026, local-first microVM sandboxes became a major
> open-source category alongside foundational engines (Firecracker, gVisor,
> Kata, Hyperlight, Apple Container).

## Details

### Foundational isolation layers (verified Dec 2026)
- **Firecracker** (`firecracker-microvm/firecracker`, Rust, ★38,776, v1.19.0,
  17 Dec 2026): KVM microVM VMM used under serverless and cloud agent
  sandboxes.
- **gVisor** (`gvisor/gvisor`, Go, ★20,462, `release-20261229.0`):
  user-space Linux kernel intercepting syscalls without full hardware
  virtualization.
- **Kata Containers** (`kata-containers/kata-containers`, Rust, ★9,414, v4.5.0,
  18 Dec 2026): OCI runtime wrapping pods in lightweight VMs; underpins
  [Confidential Containers](confidential-containers.md).
- **Hyperlight** (`hyperlight-dev/hyperlight`, Rust, Apache-2.0, ★4,889,
  v0.20.0, 9 Dec 2026, CNCF): embeddable micro-VMM that runs untrusted
  functions and Linux workloads (added Nov 2026) in millisecond hypervisor VMs.
- **Apple Container / Containerization** (`apple/container`, Swift,
  Apache-2.0, ★52,844, v1.8.0, 15 Dec 2026; `apple/containerization`, ★9,080):
  runs each OCI Linux container in its own lightweight VM on Apple Silicon.
- **OS jails & Wasm/WASI:** Linux **Landlock LSM** + **Bubblewrap**
  (`containers/bubblewrap`, C, ★10,146, v0.13.1, Oct 2026) provide low-overhead
  unprivileged namespace/seccomp sandboxing; **Wasmtime**
  (`bytecodealliance/wasmtime`, Rust, ★19,062, v52.0.1, 22 Dec 2026) and
  **Extism** (`extism/extism`, Rust, ★5,894, v1.42.0, 5 Dec 2026) isolate
  tool plugins via WebAssembly capability sandboxes.

### 2026 local-first & self-hosted agent microVM runtimes
- **microsandbox** (`superradcompany/microsandbox`, Rust, Apache-2.0, ★9,638,
  v0.8.7, 19 Dec 2026): local-first programmable microVM runtime for untrusted
  code.
- **smolvm** (`smol-machines/smolvm`, Rust, Apache-2.0, ★7,516, v1.46.2,
  29 Dec 2026): embeddable, portable, branchable microVMs for local agents.
- **BoxLite** (`boxlite-ai/boxlite`, TypeScript, Apache-2.0, ★2,806, v0.18.0,
  26 Dec 2026): isolated microVM compute substrate for AI agents.
- **Gondolin** (`earendil-works/gondolin`, Rust/TS, Apache-2.0, ★2,626,
  v0.15.0, 19 Dec 2026): local Linux microVMs (`libkrun`/QEMU) with
  programmable JavaScript network and filesystem policy to block credential
  exfiltration.
- **ArcBox** (`arcboxlabs/arcbox`, Rust, Apache-2.0, ★2,588, v0.11.3, Nov
  2026): sub-100 ms OCI-compatible VM/container runtime for macOS.
- **NVX** (`microsoft/nvx`, Rust, MIT, ★927, active Dec 2026): cross-platform
  ultra-light micro-VM sandbox built on OpenVMM and Nanvix research.
- **Shuru** (`superhq-ai/shuru`, Rust, Apache-2.0, ★917, v0.13.0, Nov 2026):
  local-first microVM sandbox for macOS and Linux.
- **Independent builders:** **Brig** (`brig-sh/brig`, Go, Apache-2.0, ★309,
  v0.7.5, 15 Dec 2026) isolates coding agents per project in a microVM with no
  access to host keychain or SSH agent; **boxd-sh/self-host** (Python,
  Apache-2.0, ★212, v2026.12.18) self-hosts isolated agent machines;
  `emilianbold/hermes-plugin-apple-container` (Nov 2026) routes Hermes Agent
  shell/code execution into Apple Container VMs.

## How it serves the organism

Separates the organism's core keys, wallet, and memory from untrusted code,
skills, and external tool outputs — limiting blast radius from prompt injection
([prompt-injection-drain](prompt-injection-drain.md)) and supply-chain worms
([chaindrop-npm-worm](chaindrop-npm-worm.md)). Branchable microVMs also enable
safe speculative execution and snapshotting ([agent-snapshots](agent-snapshots.md)).

## How it fails

- **Isolation is not secrecy from the host:** standard microVMs protect the
  host from the guest, not the guest from a hostile host — that requires a TEE
  ([tee-landscape](tee-landscape.md)).
- **Shared network / credential leakage:** process-level jails (Seatbelt,
  Bubblewrap) often share localhost or environment secrets unless paired with
  explicit network egress mediation (as in Gondolin or
  [agent-sandbox-research-2026](agent-sandbox-research-2026.md)).
- **Resume overhead:** full microVM restore latency (~500 ms) dominates
  millisecond tool calls unless mitigated by pooling
  ([agent-sandbox-research-2026](agent-sandbox-research-2026.md)).

## Related

[confidential-containers](confidential-containers.md) · [agent-sandbox-research-2026](agent-sandbox-research-2026.md) · [local-first-agent-harnesses](local-first-agent-harnesses.md) · [live-migration](live-migration.md) · [prompt-injection-drain](prompt-injection-drain.md)

## Sources

- Firecracker (v1.19.0) — <https://github.com/firecracker-microvm/firecracker>
- gVisor — <https://github.com/google/gvisor>
- Hyperlight (v0.20.0) — <https://github.com/hyperlight-dev/hyperlight>
- CNCF, "Run Linux applications in hypervisor-isolated micro-VMs with Hyperlight" (9 Nov 2026) — <https://www.cncf.io/blog/2026/11/09/run-linux-applications-in-hypervisor-isolated-micro-vms-with-hyperlight/>
- Apple Container (v1.8.0) — <https://github.com/apple/container>
- microsandbox (v0.8.7) — <https://github.com/superradcompany/microsandbox>
- smolvm (v1.46.2) — <https://github.com/smol-machines/smolvm>
- Gondolin (v0.15.0) — <https://github.com/earendil-works/gondolin>
- BoxLite (v0.18.0) — <https://github.com/boxlite-ai/boxlite>
- ArcBox (v0.11.3) — <https://github.com/arcboxlabs/arcbox>
- Microsoft NVX — <https://github.com/microsoft/nvx>
- Brig (v0.7.5) — <https://github.com/brig-sh/brig>
- boxd self-host — <https://github.com/boxd-sh/self-host>
- Wasmtime (v52.0.1) — <https://github.com/bytecodealliance/wasmtime>
- Bubblewrap (v0.13.1) — <https://github.com/containers/bubblewrap>
