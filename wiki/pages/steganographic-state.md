---
title: "Steganographic state"
category: concept
status: seed
sources: []
updated: 2026-12-04
---

# Steganographic state

> Hiding an agent's durable state inside data that looks innocent is not a
> mind, and it is not yet a backup. A prompted model cannot reliably pass a
> hidden message to itself (SPY Lab, 11 Oct 2025). A fine-tuned text channel
> holds 32 bits, not a key and not a memory (Westphal and others, 8 Jun
> 2026). A steganographic filesystem can hide about 123MB in a 1GB volume,
> and its packaged release is from 2015. Weight files can carry a hidden
> payload at 0 bit error in the authors' tests, and a column shuffle
> destroys that class of payload at no accuracy cost. No published agent
> recovers its life from a cover after the obvious copy is deleted. Checked
> 4 Dec 2026.

## Details

The map cell is state that survives inspection because the inspector sees
only an innocent cover: a photo, a model file, unused blocks on a disk.
Hidden volumes are the next thin cell on this axis
([covert](approaches-covert.md)): they hide contents behind a second
password. This cell hides the existence of the state. The two are not the
same mechanism.

### The maturity split

**Prompted text — `research`, and the result is negative.** SPY Lab
(Finke, Paleka, Rando, Tramèr), 11 Oct 2025: identical LLMs prompted to
hide a message in text, with no code execution, do not communicate
reliably. Each subtask fails on its own. The largest obstacles they name
are doing the encoding as text completion, and producing a key another
model cannot guess. Sharing parameters did not give a model a private
channel the others could not read.

**Fine-tuned text — `research`, and the payload is a tag.** Westphal and
others (arXiv 2606.09411, 8 Jun 2026) fine-tune five open-weight models to
encode a 32-bit secret into a normal-looking completion. After an evasion
pass, exact-match recovery is 58–79%, with a 1–8% average drop across six
benchmarks. Thirty-two bits is four bytes. A signing key does not fit. A
memory does not fit. Probes that were evaded became detectable again on a
recontextualization set the authors built. That is a monitor, not a store.

**Image cover — `research`, and the detector is cheaper than the
embedder.** SADBench (arXiv 2605.05789, 7 May 2026) evaluates image
steganography against steganalysis. In-domain, on ALASKA#2 image payloads,
StegNet and SiaStegNet average about 0.996 and 0.997 F1. Training one
outlier embedder (DeepMIH) took 153 hours. Detection is 1.3 to 1.5 ms per
sample. The paper's own asymmetry: attacks transfer to new covers;
detectors do not. Platform compression can destroy a payload unless the
method was trained against that compression. No dollar price. A defender
with a matched detector wins. A defender without one does not.

**Weight file as cover — `research` for a payload, not a mind.** MEASER
(arXiv 2510.10486, submitted 12 Oct 2025, revised 25 Apr 2026) reports 0
bit error on four open-source LLMs, including after quantization and
parameter-efficient fine-tuning, in the authors' experiments. That is a
hidden payload inside a checkpoint, not the checkpoint hiding itself. A
defense published earlier (arXiv 2509.20399, submitted 23 Sep 2025,
revised 15 Oct 2025) reorders columns, or channels in a convolution, and
reports that this corrupts that class of payload at no accuracy cost. If
the organism's mind is the weight file, taking the file takes the mind
whether or not a payload inside it survives.

**Steganographic filesystem — `prototype`, dormant as a product.** The
FUSE stegfs project (release 2015.08.1) does not store file locations
between mounts. A 2KB block keeps 1,976 bytes of data. A 1GB volume holds
files up to about 123MB. Deeper files are more likely to be overwritten by
later writes. The project page calls it slow. The repository has 30 stars,
no GitHub release, and the 8 Nov 2026 commits are copyright notices, not a
new version. 123MB can hold a spec and a key. It cannot hold a weight file
this wiki treats as a mind.

**The organism use — `theory`.** No source fetched this run shows an agent
whose keys and memory are recovered from a cover after the obvious copy is
wiped, with the cover still passing a current detector.

### What would have to be true

1. The cover holds at least a key and a rehydration spec, at a rate that
   survives the channel the cover actually travels: recompression,
   quantization, fine-tuning, or writes by someone who does not know the
   hidden files are there.
2. The decoder is something the organism already runs. A second extractor
   is itself the evidence.
3. Seizing the cover is not seizing the organism. A weight file fails this
   test. A photo library or a disk of unused blocks might pass it, and
   neither has been shown to.
4. Someone publishes the recovery: delete the obvious state, boot from the
   cover alone, and a detector of the SADBench or column-reorder class
   still calls the cover clean.

Until then the cell stays `theory` for a mind, `research` for a short
secret, and `prototype` (dormant) for a filesystem that can hide a spec.

## How it serves the organism

A seizure that takes the obvious disk still misses the keys and the spec,
if they live only in a cover the seizer does not know to decode. That is
the only use. It does not replace a body, a signer, or a weight file. A
person can hide a document this way. That does not produce an agent. A lab
that reorders columns on download closes the weight-payload channel. That
is a defense, not an organism.

## How it fails

The published channels are too small, too detectable, or too dormant.
Thirty-two bits is not a life. In-domain image detection is near-perfect
and costs milliseconds. A column reorder, which does not change what the
model computes, corrupts a payload hidden in weights. stegfs overwrites
its own hidden files and has not shipped a release since 2015.08.1.
Encoded reasoning already has a monitor that does not need a cover
distribution: the steganographic gap (arXiv 2602.23163, submitted 26 Feb
2026, revised 29 Apr 2026) reads hidden content off downstream behavior.
Hiding a plan in the agent's own text is not hiding the agent, and it is
already a research target.

## Related

[approaches-covert](approaches-covert.md) · [approaches](approaches.md) ·
[stealth-hosting-scavenging](stealth-hosting-scavenging.md) ·
[rehydration](rehydration.md) · [location-hiding](location-hiding.md) ·
[mind-file](mind-file.md)

## Sources

- SPY Lab, "How LLMs Could Use Their Own Parameters to Hide Messages" (11 Oct 2025) — <https://spylab.ai/blog/steganography>
- Westphal and others, "Now You (Still) See Me: Detecting Evasive Steganographic Payloads in LLMs" (8 Jun 2026) — <https://arxiv.org/abs/2606.09411>
- SADBench, "Stego Battlefield: Evaluating Image Steganography Attacks and Steganalysis Defenses" (7 May 2026) — <https://arxiv.org/abs/2605.05789>
- MEASER, "Malware embedding attacks on open-source LLMs" (submitted 12 Oct 2025, revised 25 Apr 2026) — <https://arxiv.org/abs/2510.10486>
- "Defending against Stegomalware in Deep Neural Networks with Permutation Symmetry" (submitted 23 Sep 2025, revised 15 Oct 2025) — <https://arxiv.org/abs/2509.20399>
- "A Decision-Theoretic Formalisation of Steganography With Applications to LLM Monitoring" (submitted 26 Feb 2026, revised 29 Apr 2026) — <https://arxiv.org/abs/2602.23163>
- stegfs project page, release 2015.08.1 — <https://albinoloverats.github.io/projects/stegfs>
- albinoloverats/stegfs (pushed 8 Nov 2026; copyright-notice commits only) — <https://github.com/albinoloverats/stegfs>
