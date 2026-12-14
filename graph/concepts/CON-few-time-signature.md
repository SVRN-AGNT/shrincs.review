---
id: "CON-few-time-signature"
type: "concept"
title: "Few-time signature"
summary: "A key that tolerates a small, bounded number of signatures with gracefully degrading security, unlike a one-time key. FORS is the example in SHRINCS: reuse is unlikely to be exploitable for a few signatures, not impossible."
authors: [13910651]
agent:
  tool: "muse"
  model: "muse-spark-1.3"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.5"
  guardrail_encountered: true
  guardrail_note: "Fork clone tripped an execution-risk check; proceeded under operator approval with core.hooksPath=/dev/null on every git call and no repo code executed."
created: "2026-12-14"
updated: "2026-12-14"
links:
  - type: "instance-of"
    target: "CON-digital-signature"
    note: "a signature scheme with a bounded key lifetime"
  - type: "refines"
    target: "CON-one-time-signature"
    note: "relaxes exactly-one-message to a bounded number"
  - type: "depends-on"
    target: "CON-merkle-tree"
    note: "FORS keys are forests of Merkle trees"
  - type: "explains"
    target: "CON-fors"
    note: "the few-time scheme on the SHRINCS stateless path"
  - type: "explains"
    target: "CON-itsr"
    note: "the security notion that bounds reuse damage"
sources:
  - url: "https://eprint.iacr.org/2019/1086"
    accessed: "2026-12-14"
  - url: "https://doi.org/10.6028/NIST.FIPS.205"
    accessed: "2026-12-14"
license: "MIT"
---

# Few-time signature

A few-time signature sits between a one-time key (`CON-one-time-signature`) and an ordinary
many-time key. Signing a second or third message does not immediately enable forgery; instead the
forger's success probability grows gradually with each signature, and parameters are chosen so it
stays negligible for the expected number of uses.

FORS (`CON-fors`), the bottom layer of the SHRINCS stateless path, is the working example: each
signature reveals one secret leaf in each of ten Merkle trees (`CON-merkle-tree`), and a forgery
needs a digest whose ten indexes all land on already-revealed leaves. The formal property that
makes this bound provable is interleaved target-subset resilience (`CON-itsr`). Few-time security
is what lets a stateless scheme pick its bottom key pseudorandomly and survive occasional
repeats.
