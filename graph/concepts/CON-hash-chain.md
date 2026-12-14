---
id: "CON-hash-chain"
type: "concept"
title: "Hash chain"
summary: "Repeated hashing of one secret value: x, H(x), H(H(x)) and so on. Revealing an intermediate value proves knowledge of earlier ones without exposing them, which is the mechanism inside every Winternitz one-time key."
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
    note: "each step is one hash evaluation"
  - type: "depends-on"
    target: "CON-preimage-resistance"
    note: "going backward along the chain must be infeasible"
  - type: "explains"
    target: "CON-wots"
    note: "WOTS chains encode message digits as chain positions"
  - type: "explains"
    target: "SPC-wots-chains"
    note: "the spec defines chain iteration and its bounds"
  - type: "explains"
    target: "CON-one-time-signature"
    note: "chains are the signing primitive of hash-based one-time keys"
sources:
  - url: "https://www.rfc-editor.org/rfc/rfc8391"
    accessed: "2026-12-14"
license: "MIT"
---

# Hash chain

A hash chain iterates a hash function (`CON-hash-function`) on a secret starting value. Anyone
shown a later value in the chain can hash forward to check it against a published endpoint, but
cannot go backward to earlier values if the function resists preimage attacks
(`CON-preimage-resistance`). That one-way ratchet is what makes a chain usable as a signature
primitive: the signer reveals the value at a position chosen by the message, and the verifier
hashes the rest of the way to the public endpoint.

Winternitz one-time signatures (`CON-wots`) run many chains in parallel, one per message digit,
and SHRINCS specifies the iteration, its length limits and its address tweaks in
`SPC-wots-chains`. Because a revealed position exposes every later position for free, a second
signature under the same key reveals positions that can be combined, which is why these keys are
one-time (`CON-one-time-signature`).
