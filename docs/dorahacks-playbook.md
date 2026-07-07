# DoraHacks Playbook

This is the concise test path for judges. It is not marketing material.

## 1. Run the public sample

```bash
python3 scripts/invariantlab_demo.py --sample
```

Expected result:

```text
tests: 5 passed
agent_decision: BLOCK
```

## 2. Run the agent decision mode

```bash
python3 scripts/invariantlab_demo.py --sample --agent-check
```

Expected result:

```json
{
  "decision": "BLOCK",
  "reason": "economic invariant violation detected before execution",
  "risk": "attacker profit or stuck accounting observed"
}
```

## 3. Run JSON output

```bash
python3 scripts/invariantlab_demo.py --sample --json
```

The JSON output is intended for agent frameworks that need a machine-readable pre-execution risk decision.

## 4. Review the architecture

```text
docs/architecture.md
```

InvariantLab currently keeps invariant selection human-reviewed, then automates evidence parsing and execution decisions.
