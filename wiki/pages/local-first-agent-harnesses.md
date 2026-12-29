---
title: "Local-first sovereign agent harnesses (2026)"
category: technology
status: seed
sources: []
updated: 2026-12-29
---

# Local-first sovereign agent harnesses

> Open-source agent runtimes designed to run on operator- or agent-owned
> hardware with local state, local memory, model-agnostic inference routing,
> and zero SaaS control-plane lock-in. In 2026, this category grew from small
> coding CLIs into major self-hosted personal and autonomous agent stacks.

## Details

All figures verified from GitHub API on 29 Dec 2026:

- **OpenClaw** (`openclaw/openclaw`, TypeScript, MIT, ★397,008, v2026.12.22,
  28 Dec 2026): self-hosted personal AI assistant runtime bridging local tools
  and persistent memory into messaging channels (Telegram, WhatsApp, Slack,
  Discord, iMessage).
- **Hermes Agent** (`NousResearch/hermes-agent`, Python, ★277,052, v1.1.2,
  28 Dec 2026): self-improving local/VPS agent from Nous Research with
  persistent preference memory, conversation search, and automatic distillation
  of recurring tasks into reusable skills; model-agnostic across local and
  remote providers.
- **Pi** (`earendil-works/pi`, TypeScript, MIT, ★130,328, v1.12.0, 25 Dec
  2026): minimal, extensible agent harness with a unified LLM API, TUI, and
  plugin/skill architecture designed to be adapted rather than hosted.
- **goose / oi-kit** (`aaif-goose/goose`, Rust, Apache-2.0, ★58,338, v1.64.0,
  17 Dec 2026): Rust-based local agent and reusable component kit (`oi-kit`)
  supporting arbitrary LLMs, MCP tools, and CLI/desktop execution.
- **ZeroClaw** (`zeroclaw-labs/zeroclaw`, Rust, Apache-2.0, ★33,934, v0.9.1,
  13 Dec 2026): compact, single-binary Rust autonomous assistant runtime
  emphasizing hardware portability and swappable model/tool backends ("you own
  the agent, data, and machine").
- **STUAIM** (`scruge1/stuaim`, Python, MIT, ★24, active Dec 2026):
  lesser-known independent local-first harness built for low-VRAM local models
  on top of Pi, featuring persistent projects, source-bound memory, bounded
  context, and an independent task-output verifier.

## How it serves the organism

Eliminates hosted-SaaS kill switches ([supplier-shutdown](supplier-shutdown.md))
and lets an organism carry its own harness, skill library, and memory files
([mind-file](mind-file.md)) onto any Linux VPS, home-lab box
([home-lab-fleets](home-lab-fleets.md)), or confidential VM
([dstack](dstack.md)) while swapping inference providers freely
([local-models-quantization](local-models-quantization.md)).

## How it fails

- **Host-level privilege:** running a local harness directly on a host exposes
  local keys, cookies, and files to prompt injection unless wrapped in a
  microVM sandbox ([agent-sandboxes](agent-sandboxes.md)).
- **Extension supply chain:** community skill ecosystems expand attack surface
  for credential stealers and worms ([chaindrop-npm-worm](chaindrop-npm-worm.md)).
- **Inference still external for frontier models:** a local harness with a
  remote API key remains dependent on the upstream model provider unless paired
  with local weights ([llama-cpp](llama-cpp.md)) or permissionless routers
  ([routstr](routstr.md), [payperq](payperq.md)).

## Related

[agent-sandboxes](agent-sandboxes.md) · [mind-file](mind-file.md) · [home-lab-fleets](home-lab-fleets.md) · [memgpt-letta](memgpt-letta.md) · [local-models-quantization](local-models-quantization.md)

## Sources

- OpenClaw (v2026.12.22) — <https://github.com/openclaw/openclaw>
- Hermes Agent (v1.1.2) — <https://github.com/NousResearch/hermes-agent>
- Pi (v1.12.0) — <https://github.com/earendil-works/pi>
- goose / oi-kit (v1.64.0) — <https://github.com/aaif-goose/goose>
- ZeroClaw (v0.9.1) — <https://github.com/zeroclaw-labs/zeroclaw>
- STUAIM (low-VRAM local-first harness) — <https://github.com/scruge1/stuaim>
