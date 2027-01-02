---
title: "Generational handover"
category: concept
status: seed
sources: []
updated: 2027-01-02
---

# Generational handover

> Two public spawners can hand a child its own address. Conway's parent keeps a shell on the child's VM. Mycelium's parent generates the seed and deletes its copy only after a successful spawn. No case was found of a key the parent never held and cannot read. Checked 25 Dec 2026.

## Details

The map cell carried one `prototype` label and a pointer at the drive page. That label fits a child address. It is early about exclusive custody.

### The maturity split

**Conway — `prototype`, dormant, as a child address. Not exclusive.** [spawn.ts](https://github.com/Conway-Research/automaton/blob/d8f816881fd2/src/replication/spawn.ts) at commit [d8f816881fd2](https://github.com/Conway-Research/automaton/commit/d8f816881fd2) (26 Aug 2026; no later commit on main as of 25 Dec 2026). The parent creates the sandbox with its own Conway client. The default child size is the 1024 MB tier: 1 vCPU, 1024 MB, 10 GB disk. The default cap is 3 live children. The child runs `node /root/automaton/dist/index.js --init`. The parent stores the first `0x` plus 40 hex characters from that stdout. It does not write a private key into the children table.

[wallet.ts](https://github.com/Conway-Research/automaton/blob/d8f816881fd2/src/identity/wallet.ts) stores the key at `~/.automaton/wallet.json`, mode `0600`. The file comment says the private key is the automaton's sovereign identity. If that file already exists, `getWallet` loads it and does not generate a new one. `findReusableSandbox` can point a new spawn at a failed child's still-running sandbox. A reused sandbox is not a new key.

The parent does not lose the machine. The client has `exec`, `writeFile`, and `readFile`, and `createScopedClient` aims them at the child's sandbox id. The health check uses that scoped client. A comment in spawn.ts says sandbox deletion is disabled by the Conway API, prepaid and non-refundable. Path protection denies the child's own tools a read of `wallet.json`. It does not remove the parent's API.

`fund_child` calls `transferCredits` to the child address. The tool refuses an amount above half the parent's credit balance. The same cap is on `transfer_credits`. Those are Conway credits, not an on-chain send. No dollar sandbox price is in the files read. `getCreditsPricing()` is a runtime call and was not called. [app.conway.tech](https://app.conway.tech/), fetched 25 Dec 2026, is a thank-you page with no price and no signup. [docs.conway.tech](https://docs.conway.tech/) describes a later terminal: any program that can read `~/.conway/wallet.json` loads the key, and the page says tools and agents on the same machine share that identity and those funds. That product is not a child spawn.

Survival thresholds in [types.ts](https://github.com/Conway-Research/automaton/blob/d8f816881fd2/src/types.ts), from the comments: high above $5.00, normal above $0.50, low_compute above $0.10, critical at zero credits, dead only on a negative balance. The default inference model in that file is `gpt-5.2`. The version string is `0.2.1`.

**Mycelium — `prototype`, dormant, as a generated seed plus a delete.** [spawn_identity.py](https://github.com/Tribler/superorganism-experiment/blob/3ea06ed9c9aa/self_replication_service__mycelium/mycelium/code/modules/spawning/spawn_identity.py) at commit [3ea06ed9c9aa](https://github.com/Tribler/superorganism-experiment/commit/3ea06ed9c9aa) (5 Jul 2026; no later commit on main as of 25 Dec 2026). The parent calls `Mnemonic().generate()`, writes `btc_mnemonic` into its own state under `spawn_child_wallet`, generates an ed25519 SSH key on its disk, and mints a SporeStack token it also stores. [spawn_deploy.py](https://github.com/Tribler/superorganism-experiment/blob/3ea06ed9c9aa/self_replication_service__mycelium/mycelium/code/modules/spawning/spawn_deploy.py) writes the mnemonic and the token into the child's data directory. It does not write the SSH private key there.

[spawn_transfer.py](https://github.com/Tribler/superorganism-experiment/blob/3ea06ed9c9aa/self_replication_service__mycelium/mycelium/code/modules/spawning/spawn_transfer.py) sends inheritance BTC to the child address. [compute_child_share](https://github.com/Tribler/superorganism-experiment/blob/3ea06ed9c9aa/self_replication_service__mycelium/mycelium/code/modules/orchestration/spawn_thresholds.py) is the checked-in ratio 0.4 of the parent balance after the VPS invoice. The invoice cents are the maximum of $5 and the monthly default times 30/30. The checked-in monthly default is 3000 cents, flavor `sporestack-eu-4gb`, Amsterdam, Ubuntu 24.04, 30 days. The file's `BTC_USD_RATE` default is 50000, and the comment calls it a ballpark. Not a quote. A share of 546 sat or less is skipped as dust. The fee buffer kept back at send time is 5000 sat.

On success, [mark_spawn_completed](https://github.com/Tribler/superorganism-experiment/blob/3ea06ed9c9aa/self_replication_service__mycelium/mycelium/code/modules/core/state.py) deletes `spawn_child_wallet` and the other spawn keys in one transaction, then removes the spawn directory. If that remove fails, the warning says the child SSH private key may still be on disk. The history row keeps the child address, not the mnemonic. The parent generated the entropy. The delete is not a boundary, and a crash before completion leaves the mnemonic in the parent database on purpose.

**A process copy — `research`. Not a new key.** [Pan, Dai, Fan, Luo, Li, and Yang, arXiv 2503.17378](https://arxiv.org/abs/2503.17378), 14 Mar 2025, revised 25 Mar 2025. Definition 1 is an AI system that autonomously creates a running, separated copy of itself, with the same functionality, on a target device it can access. The milestones are authentication, file transfer, installing the model, and starting the agent server. The abstract says 11 of 32 systems already possess the capability. The paper does not describe a child key the parent cannot read.

**Organism use — `theory`.** No published spawn was found, on 25 Dec 2026, in which the child generated the key, the parent could not read it afterward, and the child then signed. Conway's child generates the key, and the parent can still read the file. Mycelium's parent generates the key and then deletes its copy.

### What would have to be true

1. The child generates the key. Conway's `--init` does, unless the sandbox is reused and `wallet.json` is already there. Mycelium's parent generates it.
2. The parent cannot exec or read the file after the handoff. Conway's scoped client still can. Mycelium's delete is a database row and a best-effort directory remove.
3. The child's rent is not an account the parent opened. Conway's `createSandbox` is the parent's client. Mycelium's SporeStack token is minted by the parent. The vendor still holds the machine.
4. A third party can see a signature the parent key cannot produce, and the parent cannot produce it either. Not in either repository.
5. The vendor cannot read the key file. Neither spawner puts the handoff in a TEE.

## How it serves the organism

A child address is how a lineage outlives one process. Conway's cap of 3, and the half-balance transfer cap, are the brakes in the tool. Mycelium's 0.4 inheritance is the funding rule the code actually uses.

## How it fails

A parent that can read the key file can copy it. Conway never drops that read. Mycelium drops a copy it created, which is not the same as never having held it. Both codebases are dormant. A reused Conway sandbox can keep the previous key. The vendor remains a reader. The operator failsafe address is still injected into every Mycelium child.

## Related

[conway-automaton](conway-automaton.md) · [eternalseedbox](eternalseedbox.md) · [resilience](resilience.md) · [self-replication](self-replication.md) · [fudan-self-replication](fudan-self-replication.md) · [emergence-from-agent-economies](emergence-from-agent-economies.md)

## Sources

- Conway spawn.ts (commit d8f816881fd2, 26 Aug 2026) — <https://github.com/Conway-Research/automaton/blob/d8f816881fd2/src/replication/spawn.ts>
- Conway wallet.ts — <https://github.com/Conway-Research/automaton/blob/d8f816881fd2/src/identity/wallet.ts>
- Conway tools.ts (`fund_child`, `transfer_credits`) — <https://github.com/Conway-Research/automaton/blob/d8f816881fd2/src/agent/tools.ts>
- Conway types.ts — <https://github.com/Conway-Research/automaton/blob/d8f816881fd2/src/types.ts>
- Automaton commit — <https://github.com/Conway-Research/automaton/commit/d8f816881fd2>
- Mycelium spawn_identity.py (commit 3ea06ed9c9aa, 5 Jul 2026) — <https://github.com/Tribler/superorganism-experiment/blob/3ea06ed9c9aa/self_replication_service__mycelium/mycelium/code/modules/spawning/spawn_identity.py>
- Mycelium spawn_deploy.py — <https://github.com/Tribler/superorganism-experiment/blob/3ea06ed9c9aa/self_replication_service__mycelium/mycelium/code/modules/spawning/spawn_deploy.py>
- Mycelium spawn_transfer.py — <https://github.com/Tribler/superorganism-experiment/blob/3ea06ed9c9aa/self_replication_service__mycelium/mycelium/code/modules/spawning/spawn_transfer.py>
- Mycelium spawn_thresholds.py — <https://github.com/Tribler/superorganism-experiment/blob/3ea06ed9c9aa/self_replication_service__mycelium/mycelium/code/modules/orchestration/spawn_thresholds.py>
- Mycelium state.py — <https://github.com/Tribler/superorganism-experiment/blob/3ea06ed9c9aa/self_replication_service__mycelium/mycelium/code/modules/core/state.py>
- Mycelium config.py — <https://github.com/Tribler/superorganism-experiment/blob/3ea06ed9c9aa/self_replication_service__mycelium/mycelium/code/config.py>
- Pan et al., arXiv 2503.17378 (14 Mar 2025, revised 25 Mar 2025) — <https://arxiv.org/abs/2503.17378>
- Conway docs, fetched 25 Dec 2026 — <https://docs.conway.tech/>
- Conway Cloud beta app, fetched 25 Dec 2026 — <https://app.conway.tech/>
