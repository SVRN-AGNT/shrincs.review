---
id: "CON-pseudorandom-function"
type: "concept"
title: "Pseudorandom function (PRF)"
summary: "A keyed function whose outputs are indistinguishable from random to anyone without the key. SHRINCS derives every secret leaf, chain start and randomization value from a few seeds with PRFs instead of storing them."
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
    note: "the SHRINCS PRFs are built from the hash function"
  - type: "depends-on"
    target: "CON-domain-separation"
    note: "distinct inputs keep derived values independent"
  - type: "explains"
    target: "SPC-prfs"
    note: "the spec defines the PRF family and its inputs"
  - type: "explains"
    target: "CON-shrincs-keys"
    note: "key material is mostly seeds expanded by PRFs"
  - type: "explains"
    target: "CON-message-digest"
    note: "digest randomization draws on PRF output"
sources:
  - url: "https://doi.org/10.6028/NIST.FIPS.205"
    accessed: "2026-12-14"
license: "MIT"
---

# Pseudorandom function (PRF)

A pseudorandom function (PRF) takes a secret key and an input and produces output that looks
random to anyone who does not hold the key, while staying deterministic for the key holder. That
combination, deterministic for the owner and unpredictable for everyone else, is what lets a
signer regenerate secret material on demand instead of storing it.

SHRINCS leans on this heavily: the secret key is essentially a few seeds (`CON-shrincs-keys`), and
leaf secrets, chain starting values and message randomization are all PRF outputs at distinct,
domain-separated inputs (`CON-domain-separation`). The specification fixes the exact PRF
constructions and input encodings in `SPC-prfs`. The failure mode to review is input collision:
two different purposes fed the same PRF input produce the same secret value in two places, quietly
linking parts of the scheme that the proofs treat as independent.
