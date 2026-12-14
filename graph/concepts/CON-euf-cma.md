---
id: "CON-euf-cma"
type: "concept"
title: "EUF-CMA unforgeability"
summary: "Existential unforgeability under chosen-message attack: even after obtaining signatures on messages of its choice, an adversary cannot sign any new message. The standard security goal for SHRINCS and for signatures generally."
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
    target: "CON-digital-signature"
    note: "the notion is defined for signature schemes"
  - type: "depends-on"
    target: "CON-message-digest"
    note: "the adversary chooses messages, hence digests, adaptively"
  - type: "explains"
    target: "CON-buff-security"
    note: "BUFF properties strengthen EUF-CMA with key and message binding"
  - type: "explains"
    target: "CON-security-analysis-map"
    note: "where the SHRINCS unforgeability bounds are collected"
sources:
  - url: "https://doi.org/10.6028/NIST.FIPS.205"
    accessed: "2026-12-14"
license: "MIT"
---

# EUF-CMA unforgeability

EUF-CMA, existential unforgeability under chosen-message attack, is the standard definition of
signature security. The adversary gets the public key and may request signatures on messages it
chooses, adaptively, up to a stated number. It wins only by producing a valid signature on a
message it never asked about. Existential means any new message counts, even a meaningless one,
so the definition leaves no room for harmless forgeries.

For SHRINCS the interesting parameters are how many signing queries the bound allows, in which
model the hash function is idealized, and how the bound degrades as stateful keys are spent or
stateless few-time keys repeat. Stronger notions add requirements EUF-CMA does not capture, such
as a signature being bound to one key and one message; those are the BUFF properties
(`CON-buff-security`). The collected bounds are mapped in `CON-security-analysis-map`.
