# InvariantLab

> AI-assisted DeFi invariant discovery and fork-ready exploit verification for agentic Web3 workflows.

AI-assisted DeFi invariant discovery and Foundry-based exploit verification agent.

InvariantLab is a hackathon PoC for converting DeFi security reasoning into an execution decision. It focuses on economic invariants such as vault launch state, share accounting, total assets, oracle value, liquidation debt, and settlement state.

The current demo models a vault launch invariant:

```text
A newly deployed vault must not accept the first external share before setup and activation are complete.
```

## Why It Matters

Many DeFi bugs are not isolated code mistakes. They are broken accounting relationships. InvariantLab turns those relationships into a reproducible loop: define the invariant, run a PoC, parse the result, and output the measured impact plus a patch recommendation.

## Demo

Run the public sample:

```bash
python3 scripts/invariantlab_demo.py --sample
```

Expected summary:

```text
tests: 5 passed
reported_protocol_nav: 1208925819614629174706176
attacker_profit_excluding_1_wei: 604462909807314587353087
stuck_cached_total_assets: 604462909807314587353088
agent_decision: BLOCK
```

Run against a private Foundry PoC:

```bash
python3 scripts/invariantlab_demo.py \
  --target-repo /path/to/foundry-repo \
  --poc-file /path/to/InvariantPoC.t.sol \
  --match-path test/unit-test/InvariantPoC.t.sol
```

JSON output:

```bash
python3 scripts/invariantlab_demo.py --sample --json
```

Agent decision output:

```bash
python3 scripts/invariantlab_demo.py --sample --agent-check
```

Demo video asset:

```text
demo/invariantlab-demo.mp4
```

DoraHacks playbook:

```text
docs/dorahacks-playbook.md
```

## DoraHacks / Casper Buildathon Checklist

InvariantLab is submitted as an agentic security MVP. The current public demo is a local verification agent. Casper testnet deployment metadata should be added to the BUIDL page after deployment.

Repository metadata:

```text
Name: invariantlab
Topics: casper-blockchain, casper-network, buildathon, ai-agent, defi-security, invariant-testing
Website: https://github.com/lausiv7/invariantlab
```

Required BUIDL deployment fields:

```text
Casper contract package hash: TODO after testnet deployment
Sample Casper testnet transaction: TODO after testnet deployment
Deployment description: InvariantLab agent registry / verification attestation MVP.
```

Deployment notes:

```text
docs/casper-testnet-deployment.md
```

Quick test instructions:

```bash
python3 scripts/invariantlab_demo.py --sample
python3 scripts/invariantlab_demo.py --sample --agent-check
python3 scripts/invariantlab_demo.py --sample --json
```

Expected decision:

```text
agent_decision: BLOCK
agent_reason: economic invariant violation detected before execution
```

Logo:

```text
assets/invariantlab-logo-480.png
```

## Architecture

```mermaid
flowchart LR
    A[Target DeFi Repo] --> B[Invariant Definition]
    B --> C[Foundry PoC Runner]
    C --> D[Evidence Parser]
    D --> E[Patch Recommendation]
```

The MVP keeps invariant selection human-reviewed. Execution and evidence parsing are automated.

## Hackathon Fit

Project name:

```text
InvariantLab
```

Tagline:

```text
AI-assisted DeFi invariant discovery and fork-ready exploit verification.
```

Tracks:

```text
AI x Crypto
DeFi
Security
Developer Tools
Data / Risk Infrastructure
```

Current online targets:

```text
DoraHacks Casper Agentic Buildathon 2026
DoraHacks / Mantle Turing Test Hackathon 2026
```

Positioning:

```text
InvariantLab is a safety agent for DeFi workflows. Before an agent moves capital, it checks protocol-specific economic invariants and returns ALLOW/BLOCK/REVIEW with executable evidence.
```

## Repository Layout

```text
scripts/invariantlab_demo.py
examples/sample_foundry_output.txt
docs/architecture.md
docs/dorahacks-playbook.md
docs/casper-testnet-deployment.md
docs/ethglobal-newyork2026-submission.md
docs/061-dorahacks-casper-agentic-buildathon-submission.md
docs/062-dorahacks-mantle-turing-test-submission.md
```

## Roadmap

The next step is a Casper testnet attestation adapter and a mainnet-fork adapter. Local Foundry tests are fast for hypothesis validation; fork replay and testnet attestations are stronger for production-state evidence.
