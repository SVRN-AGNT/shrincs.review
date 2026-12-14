---
id: "CON-multitarget-attack"
type: "concept"
title: "Multi-target attack"
summary: "Attacking any one of many hash targets instead of a specific one, which cuts the work by roughly the number of targets. Hypertrees expose millions of leaf and node hashes, so SHRINCS parameters must price this in."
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
  - type: "depends-on"
    target: "CON-preimage-resistance"
    note: "the attack erodes preimage bounds across targets"
  - type: "depends-on"
    target: "CON-hypertree"
    note: "the hypertree is the source of the many targets"
  - type: "explains"
    target: "CON-tweakable-hash"
    note: "tweaks exist largely to defeat multi-target speedups"
  - type: "explains"
    target: "SPC-parameters"
    note: "parameter choices absorb the multi-target loss"
sources:
  - url: "https://eprint.iacr.org/2019/1086"
    accessed: "2026-12-14"
license: "MIT"
---

# Multi-target attack

A multi-target attack exploits abundance. Finding a preimage (`CON-preimage-resistance`) of one
specific 128-bit hash output takes about 2^128 trials, but finding a preimage of any one of a
million published outputs takes about a million times less work, because each trial hash can be
checked against all targets at once.

A hypertree (`CON-hypertree`) is a target-rich environment: every leaf and internal node hash is
either published or revealed in signatures, so a naive design would hand the attacker an enormous
discount. The standard countermeasure is the tweakable hash (`CON-tweakable-hash`): each position
hashes under a distinct tweak, so a trial computed for one position cannot be checked against
another, restoring single-target hardness per position. Whether the tweaks in a given construction
really achieve that, and whether parameter sizes (`SPC-parameters`) leave enough margin where
they do not, is a recurring review question.
