---
id: "CON-random-oracle-model"
type: "concept"
title: "Random oracle model (ROM)"
summary: "A proof model where the hash function is an ideal random function everyone can query but nobody can predict. Hash-based signature proofs are usually stated in the ROM or its quantum analogue, the QROM."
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
    target: "CON-hash-function"
    note: "the oracle idealizes the hash function"
  - type: "explains"
    target: "CON-qrom"
    note: "the quantum-access version of the same model"
  - type: "explains"
    target: "CON-security-analysis-map"
    note: "which SHRINCS claims are ROM and which are QROM"
  - type: "explains"
    target: "CON-tweakable-hash"
    note: "tweakable hashes are modeled as families of random functions"
sources:
  - url: "https://eprint.iacr.org/2019/1086"
    accessed: "2026-12-14"
license: "MIT"
---

# Random oracle model (ROM)

In the random oracle model, a hash function is replaced by an ideal oracle: a truly random
function that all parties, including the adversary, may query, but whose answers nobody can
predict or invert except by querying. Proofs in this model show that a scheme is secure for any
hash function that behaves like a random one, which real functions such as SHA-256 only
approximate.

For SHRINCS the model matters because the tweakable hash (`CON-tweakable-hash`) is analyzed as a
family of independent random functions, one per tweak, and the security bounds count how many
oracle queries an attacker can make. The quantum version, where the adversary queries in
superposition, is the QROM (`CON-qrom`), and its bounds are weaker. Which SHRINCS claims hold in
which model is tracked in `CON-security-analysis-map`; a bound proved only in the ROM does not by
itself cover a quantum adversary.
