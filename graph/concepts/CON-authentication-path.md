---
id: "CON-authentication-path"
type: "concept"
title: "Merkle authentication path"
summary: "The sibling hashes that let a verifier recompute a Merkle root from one leaf: log2(n) nodes for n leaves. Every XMSS, FXMSS and FORS signature in SHRINCS carries one or more such paths, so path length sets much of the signature size."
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
    target: "CON-merkle-tree"
    note: "siblings are Merkle tree nodes"
  - type: "depends-on"
    target: "CON-hash-function"
    note: "each level is one hash call"
  - type: "explains"
    target: "CON-hypertree"
    note: "each hypertree layer authenticates the layer below with a path"
  - type: "explains"
    target: "SPC-xmss"
    note: "XMSS signatures carry the leaf-to-root path"
  - type: "explains"
    target: "SPC-fors"
    note: "FORS reveals one path per tree"
sources:
  - url: "https://www.rfc-editor.org/rfc/rfc8391"
    accessed: "2026-12-14"
  - url: "https://doi.org/10.6028/NIST.FIPS.205"
    accessed: "2026-12-14"
license: "MIT"
---

# Merkle authentication path

An authentication path is the list of sibling nodes on the way from a leaf to the root of a
Merkle tree (`CON-merkle-tree`). Given the leaf value, its index, and the path, a verifier hashes
upward level by level, ordering each pair by the index bits, and checks that the result equals the
published root. No other leaves are needed, which is why a tree of a million leaves needs only
about twenty sibling hashes to authenticate one of them.

In SHRINCS the path is the recurring cost of every layer: an XMSS signature (`SPC-xmss`) carries
the path from the one-time key's leaf to the tree root, the hypertree (`CON-hypertree`) stacks
several such paths, and FORS (`SPC-fors`) reveals one path in each of its ten trees. Shortening
trees therefore trades state or key count against signature bytes, and any error in index-bit
ordering makes an honest path recompute to the wrong root.
