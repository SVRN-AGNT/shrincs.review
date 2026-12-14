---
id: "CON-one-time-signature"
type: "concept"
title: "One-time signature"
summary: "A signature key that is safe for exactly one message: a second signature reveals enough secret material to forge. Lamport and Winternitz keys are the hash-based examples; SHRINCS manages them with trees and state."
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
    note: "a signature scheme with a one-message key lifetime"
  - type: "depends-on"
    target: "CON-hash-chain"
    note: "Winternitz keys reveal hash-chain positions"
  - type: "depends-on"
    target: "CON-hash-function"
    note: "security rests on the hash function alone"
  - type: "explains"
    target: "CON-lamport-ots"
    note: "the original hash-based one-time construction"
  - type: "explains"
    target: "CON-wots"
    note: "the compact chain-based construction SHRINCS uses"
  - type: "explains"
    target: "SPC-statefulness-safety"
    note: "reuse of a one-time key is the failure state management prevents"
sources:
  - url: "https://www.rfc-editor.org/rfc/rfc8391"
    accessed: "2026-12-14"
license: "MIT"
---

# One-time signature

A one-time signature (OTS) key pair may sign a single message. The restriction is not a usage
guideline but the security boundary: each signature reveals part of the secret key, and two
signatures under one key generally reveal enough parts to assemble a signature on a third message
that was never signed.

Hash-based schemes build one-time keys from hash functions alone (`CON-hash-function`), as in the
Lamport construction (`CON-lamport-ots`) and the Winternitz construction (`CON-wots`) that reveals
hash-chain positions (`CON-hash-chain`). Larger schemes then certify many one-time public keys
under one Merkle root and spend each key once. That spending discipline is exactly the state
problem SHRINCS has to solve on its stateful path (`SPC-statefulness-safety`): losing track of
which keys are spent is equivalent to reusing them.
