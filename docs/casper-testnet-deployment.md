# Casper Testnet Deployment Notes

InvariantLab's current public MVP is a local agentic verification tool. For Casper Agentic Buildathon final review, the BUIDL page should also include a Casper testnet deployment record.

## Required BUIDL Fields

```text
Contract package hash: TODO
Sample testnet transaction: TODO
Description: InvariantLab verification attestation / agent registry MVP
```

## Minimal Deployment Intent

The Casper-side MVP should be small. It only needs to record that a specific invariant check was executed and whether the agent returned `ALLOW`, `BLOCK`, or `REVIEW`.

Suggested fields:

```text
project: InvariantLab
invariant_id: vault_launch_first_share_safety
decision: BLOCK
evidence_hash: hash of the local verification output
timestamp: Casper testnet block timestamp
```

## Manual Steps

1. Deploy the minimal attestation contract to Casper testnet.
2. Run one sample transaction that records the demo decision.
3. Copy the contract package hash and transaction hash into the DoraHacks BUIDL page.
4. Add the same values to this file and README before final judging.

Do not publish private keys or wallet seed phrases.
