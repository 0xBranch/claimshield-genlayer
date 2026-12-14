# ClaimShield

Insurance-style claims adjudicated by GenLayer validator consensus
against policy terms frozen on-chain.

**Live contract (Studio Next, chain 61997):**
`0xb1271977e958090e23Bb1E0b955848f1c6fdD037`
([explorer](https://explorer-studio-dev.genlayer.com/address/0xb1271977e958090e23Bb1E0b955848f1c6fdD037))

## Problem

Claim decisions are one-sided: the insurer interprets its own policy
wording, the claimant cannot see the reasoning, and disputes drag on.
Both sides need a neutral record where the terms are frozen before the
claim, evidence is fetched live, and the decision — with reasoning —
is agreed by independent validators.

## How it works

1. **Register a policy**: covered events, exclusions, coverage limit,
   deductible. Terms are frozen on-chain and cannot be edited.
2. **File a claim**: incident description, claimed amount, evidence
   URL. Validators fetch the live evidence; an LLM judges under
   consensus — **APPROVED**, **DENIED**, or **NEEDS_INFO**.
3. **Deterministic payout math**: if approved, payable =
   `min(claimed, coverage limit) − deductible`, floored at zero,
   computed by the contract. ClaimShield records decisions; it does
   not custody funds, so any payout rail can settle against the
   on-chain decision.

Evidence is fenced as untrusted data against prompt injection;
validators must agree on the decision label. Amounts are integers in
the policy's own unit (e.g. USD cents). This is an adjudication
record, not a regulated insurance product.

## Verified on-chain

- Deploy tx `0x0b0640f63bdd6a2be7da85cc1a099209437c7775863528aaafc778a936bb11df` (ACCEPTED)
- Policy #1 "Flight Delay Cover" registered, tx
  `0xe44ae2dbd7638093de450c34106d8f309899214c5abc06de1048f55febc51fe5`
- Claim #1 (5-hour delay, claimed 32000, generic evidence page) →
  **NEEDS_INFO**, payable 0, tx
  `0xa2c93dac1ceb5e2ab9da04d5152360f424e6924dd65f35aeda1a8d2d516a2cd6`

## Run locally

No build step. Serve the folder with any static server, e.g.
`python3 -m http.server`, then open `index.html`. Reads call the
Studio Next RPC (`gen_call`) directly from the browser; writes connect
an EVM wallet, add/switch to chain 61997, and submit through the
ConsensusMain `addTransaction` entrypoint with a test-GEN fee deposit
(no asset transfer). The page tracks the full lifecycle:
wallet confirm → PENDING → PROPOSING/COMMITTING → ACCEPTED → FINALIZED,
and previews the payable amount for a policy before filing.

## Files

- `contract.py` — the intelligent contract (one class, pinned runner)
- `index.html` — single-page app with a hand-written GenLayer RPC +
  wallet client (calldata codec, RLP, fee-aware `addTransaction` ABI)
- `logo.png` — project logo

Hosted Studio state is not guaranteed permanent; the contract can be
redeployed as-is to Studionet/Bradbury from `contract.py`.
