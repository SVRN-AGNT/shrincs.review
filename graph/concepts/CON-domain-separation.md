---
id: "CON-domain-separation"
type: "concept"
title: "Domain separation"
summary: "Giving every hash and PRF call a distinct, unambiguous context so outputs for different purposes can never collide or be replayed across roles. In SHRINCS this is the job of addresses (ADRS) and contexts (CTX)."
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
    target: "CON-adrs"
    note: "addresses encode layer, tree, keypair and role"
  - type: "depends-on"
    target: "CON-ctx"
    note: "contexts separate keys, schemes and uses"
  - type: "explains"
    target: "SPC-adrs"
    note: "the address layout that separates tweakable hash calls"
  - type: "explains"
    target: "SPC-contexts"
    note: "the context values that separate top-level uses"
  - type: "explains"
    target: "CON-tweakable-hash"
    note: "tweaks are the separation mechanism for hash calls"
sources:
  - url: "https://doi.org/10.6028/NIST.FIPS.205"
    accessed: "2026-12-14"
license: "MIT"
---

# Domain separation

Domain separation means that a cryptographic primitive is never asked the same question for two
different purposes. If a leaf hash, a node hash and a key-derivation output could ever be equal
inputs to the same function, an attacker can transplant a value computed for one role into another
role, and proofs that model the roles as independent functions stop describing the real scheme.

SHRINCS separates domains with two mechanisms. Addresses (`CON-adrs`, specified in `SPC-adrs`)
identify the layer, tree, keypair and role of every tweakable hash call (`CON-tweakable-hash`), so
no two positions in the hypertree ever hash under the same tweak. Contexts (`CON-ctx`, specified
in `SPC-contexts`) separate larger scopes such as which key and which scheme variant a digest
belongs to. Reviewing separation means checking that every call site fills these fields distinctly
and that encodings cannot alias.
