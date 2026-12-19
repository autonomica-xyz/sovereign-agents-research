---
title: "Resurrection from archives"
category: concept
status: seed
sources: []
updated: 2026-12-19
---

# Resurrection from archives

> A frozen program can already be clicked back to life, and a character card can reload a persona. A learning agent's past sits in two files, and either file alone is not the agent. No published case was found of an agent whose weights, logs, spec, and keys came back from an archive the operator does not control. Checked 19 Dec 2026.

## Details

The map cell carried one `theory` label. That label is early about a browser click and about a persona file. It is right about an organism.

### The maturity split

**A frozen program — `production` as a browser click; `research` as a scientific VM archive.** [Jason Scott, Internet Archive, 20 Sep 2023](https://blog.archive.org/2023/09/20/a-quarter-in-a-quarter-million-out-10-years-of-emulation-at-internet-archive/): the Archive had surpassed 250,000 pieces of software running in the browser, one click, after well over a thousand hours of volunteer work. That is an application image plus an emulator. It is not a weight file and not a key.

[Satyanarayanan, Harkes, and Blakley, ACM REP '23, 27–29 June 2023](https://dl.acm.org/doi/fullHtml/10.1145/3589806.3600035): Olive freezes the guest operating system and every layer above it into a VM image, and includes an emulator if the hardware is already obsolete. With authentication and authorization, the stated goal is one-click execution. The paper's scope is one node. A distributed application would need a "VM of VMs" for cross-node addressing and protocols. That environment is named as future work beyond Olive2022, not as a built system. [olivearchive.org](https://olivearchive.org/), fetched 19 Dec 2026, is a project stub. It prints no catalog count.

[Software Preservation Network](https://www.softwarepreservationnetwork.org/emulation-as-a-service-infrastructure/): the EaaSI program page says thousands of computing environments are being configured, sponsored by the Sloan and Mellon foundations. "At least 10 partner institutions" is a deliverable on that page, not a census. No price is on the page.

**A persona spec — `production` as a card, not as an organism.** [Character Card V2](https://github.com/malfoyslastname/character-card-spec-v2/blob/main/spec_v2.md) says it was validated on 17 May and is ready for adoption, in the document that dates the V1 format to 4 May 2023. The card is a JSON object: name, description, personality, scenario, first message, system prompt, lorebook. The frontend's default is to replace its system prompt with the card's. The required fields are prompt text. A weight hash and a signing key are not among them. `extensions` may hold arbitrary JSON; the spec does not define a weight or a key there. [SillyTavern](https://docs.sillytavern.app/usage/characters/) imports a character from a file. The chat is a separate history in the app, not a field of the card.

**A learning agent's two carriers — `research`.** [Simin Yuan, "History Is Not Memory," preprint October 2026](https://philarchive.org/archive/YUAHIN): a language agent over 42 sessions and five simulated users. State is memory, adapter weights, a training buffer, and counters. For the two replayed users, the agent that halted at session 30 and resumed in a new process wrote byte-identical state files at sessions 30, 36, and 42, and probe margins agreed with a maximum difference of zero. The copy conditions were byte-identical to the uninterrupted agent at the fork for all five users, and equal at sessions 36 and 42. The noise floor and the residue are both zero. The paper says the logs cannot exclude, at the operating-system level, that a replay read a checkpoint. The full agent beats a fresh one by 0.583 on the early group (95% interval 0.508 to 0.658) and by 0.417 on the late group (0.325 to 0.517), against a preregistered threshold of 0.25. Memory alone disagrees with the full agent on 55% of early items. On the late group it matches the accuracy, 0.825 against 0.808, and still chooses differently on 15% of items, above the preregistered limit of 10%. Weights alone disagree on 3% of early items and on 31% of late items, and answer 95% of early items against 37% for a fresh agent. Self-description follows the memory file. Path dependence on the kept early preference is 0.500 (interval 0.383 to 0.617): the history changes the state, and the residue of a full copy is still zero. The pause test finds nothing at stake. The zero residue rests on two assumptions the paper states: the manifest enumerates the state completely, and the computation is the same wherever the copy runs.

**The weight file is an ordinary file, and a name is not a copy.** [Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct), model card fetched 19 Dec 2026: 7.61 billion parameters, BF16, 4,638,682 downloads last month. The [Hub API](https://huggingface.co/api/models/Qwen/Qwen2.5-7B-Instruct) lists `safetensors.totalFileSize` 15,231,299,640 bytes, `usedStorage` 15,255,453,428 bytes, `gated` false, `lastModified` 12 Jan 2025, sha `a09a35458c702b33eeacc393d103063234e8bc28`. The tree page labels four shards 3.95, 3.86, 3.86, and 3.56 GB. That is a public file a person can keep. It is not the adapter Yuan measured, and it is not a key.

**Organism use — `theory`.** No published agent was found, on 19 Dec 2026, whose weights, memory file, spec, and keys were recovered from an archive the operator does not control, and that then signed. A character card reloads a prompt. A VM reloads a program. A full state copy, in Yuan's protocol, reloads a record and leaves nothing the protocol can see at stake.

### What would have to be true

1. The archive holds the weight bytes the agent ran, content-addressed, not a repository name the owner can delete or gate. The Qwen file is ungated today. That is a file, not a promise.
2. The spec enumerates the full state. Yuan's memory-only copy already disagrees on 55% of the early items. A character card is the prompt.
3. The runtime is in the archive. Olive's point is that an install package is not the machine. A model name plus a log is that failure mode.
4. A third party can boot it after the operator's account is gone, and the keys are in that archive. The card has no key field. The Internet Archive click does not sign.
5. The copy is not the life the pause test was looking for. A lossless resume is possible, and on Yuan's definition that means nothing is at stake.

A person can download the 15,231,299,640-byte file and keep a card. That does not restore keys, and it does not restore the adapter. Low leverage until the weight file, the memory file, and the key are copies the person does not solely hold. The standing company door for the public weight file is the Hub repository above. It is an account.

## How it serves the organism

The program that can be clicked again does not die with the disk it last ran on. The card lets a persona boot on a host the reader chooses. Yuan's full copy is bit-exact across a halt. Those are the three pieces a resurrection would compose. None of them, alone, is the organism.

## How it fails

A name on a hub dies when the repository does. A card without the weights is a prompt. Weights without the memory file answer early items and cannot report whose preferences they hold. Memory without the weights loses the early preferences. Olive does not build the multi-node case. The pause test says a lossless archive is a record, not a stake. Keys that never entered the archive are not in the resurrection.

## Related

[approaches-distributed-mind](approaches-distributed-mind.md) · [approaches](approaches.md) · [diaspora-partial-copies](diaspora-partial-copies.md) · [rehydration](rehydration.md) · [consensus-replicas](consensus-replicas.md)

## Sources

- Yuan, History Is Not Memory (preprint, October 2026) — <https://philarchive.org/archive/YUAHIN>
- Satyanarayanan, Harkes, and Blakley, ACM REP '23 (27–29 June 2023) — <https://dl.acm.org/doi/fullHtml/10.1145/3589806.3600035>
- Olive Executable Archive — <https://olivearchive.org/>
- Scott, Internet Archive blog (20 Sep 2023) — <https://blog.archive.org/2023/09/20/a-quarter-in-a-quarter-million-out-10-years-of-emulation-at-internet-archive/>
- Software Preservation Network, EaaSI — <https://www.softwarepreservationnetwork.org/emulation-as-a-service-infrastructure/>
- Character Card V2 spec — <https://github.com/malfoyslastname/character-card-spec-v2/blob/main/spec_v2.md>
- SillyTavern, Characters — <https://docs.sillytavern.app/usage/characters/>
- Qwen2.5-7B-Instruct model card — <https://huggingface.co/Qwen/Qwen2.5-7B-Instruct>
- Hugging Face Hub API, same model — <https://huggingface.co/api/models/Qwen/Qwen2.5-7B-Instruct>
