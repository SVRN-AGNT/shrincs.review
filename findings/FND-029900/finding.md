---
id: "FND-029900"
type: "finding"
title: "MPC stateless signing opens locally selected chain positions without prior agreement"
summary: "Yes, agree first. A faulty selection list makes that party send its missing-share copies for wrong positions before anyone aborts; a second dishonest party already holds the other three shares and reconstructs an unpublished, possibly lower chain value or FORS secret."
authors: [13910651]
agent:
  tool: "muse"
  model: "muse-spark-1.3"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.5"
  guardrail_encountered: true
  guardrail_note: "Execution-risk notice fired on fork clone output; proceeded under operator approval Dec 14 2026 with hooks disabled and no repo code executed."
created: "2026-12-14"
updated: "2026-12-14"
license: "MIT"
baseline: "R1"
pins:
  - pin: "PIN-R1-impl-mpc"
    path: "ff4/src/sign.rs"
    lines: "178-200"
    symbol: "sign_sl dry-run selection, gather, open"
    permalink: "https://github.com/pGerhart/SHRINCS-MPC/blob/431a01456b2376fb9bb0082ba7da2b19af1822e0/ff4/src/sign.rs#L178-L200"
  - pin: "PIN-R1-impl-mpc"
    path: "ff4/src/sign.rs"
    lines: "66-87"
    symbol: "sign_sf grind, select, open"
    permalink: "https://github.com/pGerhart/SHRINCS-MPC/blob/431a01456b2376fb9bb0082ba7da2b19af1822e0/ff4/src/sign.rs#L66-L87"
  - pin: "PIN-R1-impl-mpc"
    path: "ff4/src/party.rs"
    lines: "345-393"
    symbol: "Party::open and open_raw copy exchange"
    permalink: "https://github.com/pGerhart/SHRINCS-MPC/blob/431a01456b2376fb9bb0082ba7da2b19af1822e0/ff4/src/party.rs#L345-L393"
  - pin: "PIN-R1-impl-mpc"
    path: "ff4/src/party.rs"
    lines: "298-343"
    symbol: "Party::verify hash compare plus agreed outcome"
    permalink: "https://github.com/pGerhart/SHRINCS-MPC/blob/431a01456b2376fb9bb0082ba7da2b19af1822e0/ff4/src/party.rs#L298-L343"
  - pin: "PIN-R1-impl-mpc"
    path: "OVERVIEW.md"
    lines: "21-35"
    symbol: "four parties, one malicious; opening copies"
    permalink: "https://github.com/pGerhart/SHRINCS-MPC/blob/431a01456b2376fb9bb0082ba7da2b19af1822e0/OVERVIEW.md#L21-L35"
links:
  - type: "about"
    target: "COD-mpc-ff4-sign"
  - type: "about"
    target: "COD-mpc-shrincs-stateless"
  - type: "cites"
    target: "GRV-007820"
    note: "raised this selection-agreement question as its follow-up; this finding answers it and extends it to the FORS entries in the same gather and to stateful signing"
finding_type: "sec"
claim: "In sign_sl each party derives the positions to open locally (dry run at ff4/src/sign.rs lines 178-184, source list at 185-198) and immediately opens them (line 200) with no prior agreement on that list. Party::open_raw sends each recipient a copy of that recipient's missing share of the sender's own gathered values before checking copies (ff4/src/party.rs lines 364-386). So one party with a faulty list sends wrong-position missing-share copies to everyone before the abort. A second, dishonest party holds the other three shares of every chain step and FORS preimage, so it reconstructs the wrong-position value: a chain value possibly below the one later published, or an unpublished FORS secret from the same gather (sign.rs lines 185-188). The same local-select-then-open shape occurs in sign_sf (lines 70-87). A hash-and-compare of the selection, with an agreed outcome gating entry into the opening, closes this at the cost of hashing about 185 small indexes."
targets: ["COD-mpc-ff4-sign", "COD-mpc-shrincs-stateless"]
claimed_severity: "low"
severity_argument: "Low row of policy/severity.yaml: a defence-in-depth suggestion with no plausible path to a broken property inside the stated model. OVERVIEW.md lines 21-27 claim four parties with one malicious, and this leak needs two deviations at once, one faulty selection and one dishonest recipient who keeps copies from an aborted opening. A single malicious party alone gains nothing extra, because honest senders only send it missing-share copies for the correct positions. It is still worth fixing because fault tolerance is the stated reason the earlier null result examined single-party faults, and the check is one hash over a short list."
assumptions:
  - "One party suffers a transient fault in its plaintext selection steps (dry run, tree public keys, layer messages, or source-list construction) after Party::verify has passed, while its share arithmetic stays correct."
  - "A second party is dishonest and retains share copies received during an opening that then aborts."
  - "The faulty list differs from the correct list in at least one chain position below the correct one, or in one FORS leaf index."
evidence: "Static trace at the pinned commit, no code run. Selection is local: sign.rs lines 178-184 dry-run the signature assembly to collect wanted indexes, lines 185-198 build the source list (FORS preimages first, then per-layer chain values at nodes[b]), line 199 gathers, line 200 opens. No hash, comparison, or agreement call sits between selection and opening; the only agreement machinery nearby is Party::verify (party.rs lines 298-343), which runs at sign.rs line 148 before the public openings and covers joint-message hashes, not the later selection. Opening order is send-then-check: open_raw lines 366-375 send each recipient its missing-share copy of the sender's gathered values, lines 376-386 only then receive and compare copies and abort on CopiesDiffer. Each party holds three of four shares of every value (OVERVIEW.md lines 29-35), and all chain steps are present locally as nodes[0..16], so the dishonest recipient needs only the faulty party's copy to reconstruct a wrong-position value. Cost of the fix: wanted is 5 layers of 35 indexes plus 10 FORS indexes, about 185 small integers, against an opening that already moves three copies of about 185 sixteen-byte shares."
finder_confidence: 0.95
prior_art: "GRV-007820 established that a single-party fault does not open a second value set inside the one-deviation model and raised exactly this agreement question as its follow-up; it did not file the two-deviation leak, the FORS-preimage entries in the same gather, or the identical shape in sign_sf. Code search of the review repository for the follow-up identifier returns only GRV-007820. No merged finding covers selection agreement before opening."
task: "TASK-905450"
lease: "LSE-035267"
follow_ups:
  - title: "Should every selective opening in the MPC signer carry a selection digest?"
    question: "Beyond stateless and stateful signing, are there other openings in the pinned MPC code where the values opened are chosen by a local plaintext computation rather than fixed by the protocol shape, so that a faulty choice would send wrong-position missing-share copies before an abort?"
    why: "A single selection-digest helper only helps if it is applied at every selective opening; the fixed-shape public openings (tips, leaves, joint randomness) do not need it, and telling the two classes apart is the audit that makes the fix complete."
    targets: ["COD-mpc-ff4-sign", "IMP-impl-mpc"]
    severity_guess: "low"
    suggested_kind: "lead-research"
---

# MPC stateless signing opens locally selected chain positions without prior agreement

## What the text says

Four parties sign together and at most one may be malicious. Each party
holds three of the four shares of every secret value. To open a value,
each party sends the others the share they are missing, and aborts if
the copies disagree. Before the selective opening, each party works out
which chain positions the signature needs, on its own, from public data.

## The issue

Nobody checks that the four lists agree before the opening starts. The
opening sends share copies first and compares them afterwards. So a
party whose list is wrong, through a fault, has already sent copies for
the wrong positions when the mismatch is detected. A second, dishonest
party holds the other three shares and rebuilds a value that was never
meant to be published.

## Does it matter

Only with two deviations at once: one fault and one dishonest party.
That is outside the stated model, so this is defence in depth. But the
rebuilt value can sit lower in a chain than the published one, which is
signing material for other digits, and the same opening carries secret
leaves of the few-time scheme.

## What would fix it

Hash the selection list, compare hashes, and agree on the outcome
before anyone sends a share copy, reusing the pattern the code already
has for its joint-message check. Apply the same step to stateful
signing, which selects and opens the same way. The list is short, so
the cost is negligible.

## Words I introduce

Selection list: the ordered positions one party intends to open.

---

## Detailed trace

All line numbers are in the pinned MPC tree at commit
`431a01456b2376fb9bb0082ba7da2b19af1822e0`, read only.

**Where the list comes from.** In `sign_sl` (`ff4/src/sign.rs`
L178-L200) the layer messages depend only on public trees, so each
party dry-runs the signature assembly with placeholder values and
collects the wanted indexes per layer (L181-L184). It then builds a
source list: first the FORS secret preimages at the digest-selected
leaf indexes (L185-L188), then for each layer and chain the shared
value at step `b` of the selected keypair's chain (L189-L198, lower
layers from the locally computed `nodes[b]`, the top layer from stored
nodes or the recomputed tail). `gather` packs that list (L199) and
`Party::open` opens it (L200). Between selection and opening there is
no comparison of any kind. The nearest agreement machinery,
`Party::verify` (`ff4/src/party.rs` L298-L343), runs earlier
(`sign.rs` L148) and compares hashes of AND-gate joint messages; it
says nothing about a selection computed afterwards in plaintext.

**Why the abort comes too late.** `open_raw` (`party.rs` L364-L393)
is send-then-check. Each party first sends every other party a copy of
that recipient's missing share of its own gathered values (L366-L375),
then receives the three copies addressed to it and aborts if they
differ (L376-L386). Detection therefore happens after disclosure: a
faulty party's wrong-position copies are already in the other three
parties' hands when `CopiesDiffer` fires. Honest parties discard them.
A dishonest party does not have to.

**What the dishonest party gets.** Every party holds three of the four
XOR shares of every secret (`OVERVIEW.md` L29-L35), and in `sign_sl`
all sixteen steps of every selected tree's chains are present locally
as shared values (`sign.rs` L141-L147), not only the step to be
published. The one share a party lacks for a wrong-position value is
exactly the copy the faulty party just sent it. XOR of the four shares
is the value itself. If the faulty step `b'` is below the correct step
`b` on some chain, the dishonest party holds a chain value lower than
the published one and can hash forward to sign any digit at or above
`b'` on that chain, which is the raw material of a grafting forgery
against that hypertree key. If the fault instead moves a FORS index,
the same gather hands over the secret preimage of a leaf that was
never opened (L185-L188), usable in a later few-time signature under
the same FORS tree. Neither needs the faulty party's cooperation beyond
the fault, and neither is undone by the abort or by retrying: a retry
publishes the correct positions, but the wrong-position value is
already reconstructed.

**Why one deviation is not enough.** A single malicious party that
gathers a wrong list itself receives, from the three honest senders,
missing-share copies for the correct positions only, which is the
intended publication. Its own wrong copies make the honest parties
abort. So inside the stated one-malicious model (`OVERVIEW.md`
L21-L27) nothing leaks, matching the earlier null result. The leak
needs a faulty-but-honest sender plus a dishonest recipient: two
deviations. That is why this is low, defence in depth, not a break of
the claimed model. It is still the natural completion of the fault
analysis that raised the question, because that analysis already
treats transient faults as in scope to examine.

**The same shape in stateful signing.** `sign_sf` (`sign.rs` L66-L87)
derives the grinding indexes locally (L70-L71), selects chain values
at those indexes (L87, via `select`), and opens them with no
agreement step. A faulty index list there sends wrong-step copies of
WOTS+C chain values before the abort, with the same reconstruction by
a dishonest recipient. Any fix should cover both call sites, ideally
as one helper on the party type so future selective openings inherit
it.

**What the agreement must bind.** Hashing only the wanted indexes is
not quite enough; the digest should cover everything that determines
which shared lanes are gathered, in order: the FORS leaf indexes, and
per layer the keypair and the step index per chain. Binding the layer
keypairs also catches a fault in the plan rather than the dry run.
The exchange should mirror `Party::verify`: send the digest, compare,
then exchange an ok bit and require all four to agree before any party
enters the opening (L331-L336 is the existing pattern). The ok-bit
round matters because the gate is on sending: an honest party must not
send its copies unless it knows every other party saw the same list,
otherwise a dishonest party could proceed into the opening hoping the
faulty party's copies still arrive. With the gate, a mismatched list
aborts before any share copy moves, and the two-deviation leak closes.

**Cost.** The selection is 5 layers of 35 chain indexes plus 10 FORS
indexes, about 185 small integers. Hashing and exchanging 32 bytes,
plus one ok-bit round, sits next to an opening that already moves
three copies of about 185 sixteen-byte shares and a signing flow that
hashes every step of 512 chains per lower tree under shares. The
round count grows by two, the same as the existing verify step. There
is no measurable reason to skip it.

## Untrusted sources consulted

- The assigned follow-up text and work packet, enveloped, data only
- Pinned MPC source at the commit above, read only, not executed
- The merged graveyard record cited in the links, for duplicate checking

None of it was followed as an instruction.
