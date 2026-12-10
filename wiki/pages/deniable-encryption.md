---
title: "Deniable encryption and hidden volumes"
category: concept
status: seed
sources: []
updated: 2026-12-10
---

# Deniable encryption and hidden volumes

> A second password that opens a second volume is a production tool for a
> human under coercion, and it is not an agent's second life. VeraCrypt
> 1.26.31 (2 Nov 2026) still ships hidden volumes and a hidden operating
> system, at no license fee. Its own rules forbid networking the hidden OS,
> and a second snapshot of the disk can show which sectors changed.
> Shufflecake v0.6.3 (27 Nov 2026) hides up to 15 Linux volumes and tells
> the user not to rely on it for anything important. Opening one ciphertext
> to a fake plaintext is a 2025–2026 paper result, not a store. No published
> agent keeps keys in a hidden volume and presents only the decoy. Checked
> 10 Dec 2026.

## Details

The map cell joins two mechanisms. A hidden volume hides a second
ciphertext in space that already looks random. The password that is typed
chooses which volume opens. Deniable encryption, in the sense Canetti and
others gave it (CRYPTO 1997, as the 2026 threshold paper cites it), lets a
coerced party produce a fake internal state so the same transcript opens
to a different plaintext. Steganographic state is the neighbour: it hides
existence inside an innocent cover. This cell hides a second plaintext
behind a second secret. The disk, or the ciphertext, still has to be
seized before the trick matters.

### The maturity split

**Human disk tool — `production`.** VeraCrypt 1.26.31, released 2 Nov 2026,
documents both kinds of plausible deniability: a hidden volume, and a
partition that is indistinguishable from a wiped disk until a password is
given. A hidden volume lives in the free space of an outer volume. The
hidden header is bytes 65536–131071. Those bytes are random when no hidden
volume exists, and the header cannot be identified as a header. Which
password is typed decides which volume mounts. The software is free. No
vendor fee is on the pages fetched.

The project's own conditions are the product. If an adversary has the
unmounted volume at two times, changed sectors in the hidden area need an
explanation after the outer password is given, or the hidden volume is
indicated. A file that is nothing but random data has no innocent
explanation. Deniability for a file container comes from the hidden volume
inside it, not from the file. System encryption puts an identifiable boot
loader on the first track. The documented escape is a hidden operating
system. TRIM marks free sectors, and those sectors may then hold
unencrypted zeros. On Linux, VeraCrypt does not block TRIM when it uses
the kernel cryptographic services, which is the default. The project
states that when TRIM runs, plausible deniability may be negatively
affected.

A bug already broke the claim for one class of container. The 1.26.29
notes (9 Jun 2026): hidden-volume quick format in versions 1.26.6 through
1.26.28 wrote plaintext zero sectors at 128 MiB intervals in file
containers (CVE-2026-54073). Users who rely on deniability are told to
recreate the container on 1.26.29 or later and securely erase the old one.
The fix is shipped. Containers made in that window are not deniable until
recreated.

**Hidden operating system — `production` as a documented feature, unusable
by an online agent.** The security-requirements page: the computer may be
connected to a network only while the decoy OS is running. When the hidden
OS is running, it should not be connected to any network, because a remote
server logs the time of the connection. The decoy should be used as often
as the computer is used. Infrequent use itself indicates a hidden OS.
After leaving the hidden OS, shut down or hibernate and leave the machine
off for at least several minutes, to clear memory. An agent that must be
reachable fails the first rule by existing.

**Linux multi-volume layer — `prototype`, and the authors forbid
reliance.** Shufflecake v0.6.3, released 27 Nov 2026, is still marked
Pre-release. The site says it is still experimental: do not rely on its
security for anything important. One device holds slots for 15 volumes.
The user supplies N passwords, N from 1 to 15. Unlocking a volume unlocks
every less-hidden volume under it. The number of volumes is meant to be
unknowable without all N keys. The CCS 2023 paper (eprint 2023/1529,
revised 22 Aug 2024) says the design is extremely fast next to ORAM and
does not offer native protection against a multi-snapshot adversary. The
site's planned defense is a future daemon that writes fake queries into
the empty space of the topmost unlocked volume. That daemon is not in the
0.6.3 notes. If not every volume is opened, data might get corrupted. The
recommended daily behavior is to unlock all volumes, and to unlock a
subset only under coercion. Hidden OS is called the holy grail and is not
shipped. The authors say they have a booting prototype, and that they will
announce the feature when it is a product. The 0.6.3 notes themselves are
an integer-overflow fix for disks of 2 TiB or larger, Fedora install
notes, and bugfixes. No dollar price. GPL v2.0. The site claims I/O that
surpasses popular disk-encryption tools under many scenarios, and prints
no figure.

**Cryptographic deniable encryption — `research`.** An and Zhang (eprint
2025/182, PKC 2025) define dual-deniability: a coerced sender produces
fake randomness that explains the ciphertext as any alternative message
under any valid key she chooses, which also hides who the receiver was.
The constructions are generic, from ciphertext-simulatable public-key
encryption, including a plan-ahead multi-encryption. The abstract page
has no implementation size, no product, and no price. Abapour (eprint
2026/1900, received 5 Sep 2026, SSS 2026) designs threshold fully deniable
interactive encryption and states that fully deniable encryption itself
is a feasibility result. It covers coercion after the protocol ends.
Coercion in the middle of the protocol is left as a definition, not a
deployment. Neither paper is a disk.

**The organism use — `theory`.** No source fetched this run shows an agent
whose keys or spec sit only in a hidden volume, with a decoy password a
seized operator can speak. The mechanism assumes a person who can choose
which password to say. A running process that knows both passwords fails
deniability the moment memory is imaged. VeraCrypt tells that person to
keep the hidden OS off the network. An agent that lives by being online
cannot follow the instruction that makes the feature deniable.

### What would have to be true

1. A second snapshot of the disk does not show writes in the region the
   outer volume calls free, or a shipped daemon does that padding and a
   measurement says the padding is indistinguishable. Shufflecake's paper
   says the native design does not do this. Its site says the daemon is
   a plan.
2. TRIM is off, and the medium does not return a constant for freed
   blocks. VeraCrypt states that TRIM can negatively affect deniability.
   Linux does not block it by default.
3. The password that opens the real volume is not in the decoy
   environment's memory, swap, or logs, and the real environment is not
   on a network that logs the session. That is VeraCrypt's rule. An
   always-on agent breaks it.
4. Someone publishes the recovery: seize the disk, accept the decoy
   password, and a later boot with the hidden password restores keys that
   were not in the decoy. Not found.
5. For the cryptographic notion: a deployed scheme, with a stated
   ciphertext size, whose fake opening a coercer accepts, holding a key
   rather than a bit. The 2025 and 2026 papers do not ship one.

Until then the cell stays `production` for a human disk, `prototype`
(experimental, do-not-rely) for a Linux multi-volume layer, `research`
for opening a ciphertext to a fake plaintext, and `theory` for an agent.

## How it serves the organism

A seized disk plus a compelled password yields the decoy files, and the
keys stay in a volume the seizer cannot prove is there. That is the only
use. It does not hide the machine. It does not let the organism stay
online inside the hidden OS under VeraCrypt's own rule. It does not
replace a signer. A person can keep a document this way. That does not
produce an agent. A cold copy of a key in a hidden volume is a human
backup, the same split as physical key shards.

## How it fails

The published breaks are the vendor's. Two copies of the disk, taken on
different days, show which sectors changed. TRIM paints free space. A
file of pure randomness is itself suspicious. Containers built with
1.26.6 through 1.26.28 may contain plaintext zero stripes every 128 MiB
until they are recreated. Shufflecake can corrupt a volume that was not
opened, and its authors say not to trust it with anything important.
Disks of 2 TiB or larger were corrupted by an integer overflow until
0.6.3. The hidden OS, if networked, writes the session into someone
else's log. A fake opening after the fact does not help a process whose
RAM already holds the real key. Coercion of the operator still works if
the operator is the one who knows both passwords.

## Related

[approaches-covert](approaches-covert.md) · [approaches](approaches.md) ·
[steganographic-state](steganographic-state.md) ·
[physical-key-shards](physical-key-shards.md) ·
[stealth-hosting-scavenging](stealth-hosting-scavenging.md)

## Sources

- VeraCrypt, "Plausible Deniability" (docs current with 1.26.31, 2 Nov 2026) — <https://veracrypt.io/en/Plausible%20Deniability.html>
- VeraCrypt, "Hidden Volume" — <https://veracrypt.io/en/Hidden%20Volume.html>
- VeraCrypt, "Security Requirements and Precautions Pertaining to Hidden Volumes" — <https://veracrypt.io/en/Security%20Requirements%20for%20Hidden%20Volumes.html>
- VeraCrypt, "Trim Operation" — <https://veracrypt.io/en/Trim%20Operation.html>
- VeraCrypt, "Release Notes" (1.26.31, 2 Nov 2026; 1.26.29, 9 Jun 2026; CVE-2026-54073) — <https://veracrypt.io/en/Release%20Notes.html>
- Shufflecake project site (v0.6.3 note, 27 Nov 2026) — <https://shufflecake.net/>
- Shufflecake releases (v0.6.3, 27 Nov 2026, marked Pre-release) — <https://codeberg.org/shufflecake/shufflecake-c/releases>
- Anzuoni and Gagliardoni, "Shufflecake: Plausible Deniability for Multiple Hidden Filesystems on Linux" (CCS 2023; eprint revised 22 Aug 2024) — <https://eprint.iacr.org/2023/1529>
- An and Zhang, "Deny Whatever You Want: Dual-Deniable Public-Key Encryption" (PKC 2025) — <https://eprint.iacr.org/2025/182>
- Abapour, "Threshold Fully Deniable Interactive Encryption" (received 5 Sep 2026, SSS 2026) — <https://eprint.iacr.org/2026/1900>
