# Architecture Overview

This page describes the high-level architecture of the Pollock Workers' Compensation Agent.

## System Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                         USER INTERFACE                               │
│                    (Jupyter Notebook / API)                          │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      CLAIM INTAKE LAYER                              │
│  ┌─────────────────┐    ┌─────────────────┐    ┌────────────────┐  │
│  │  Intake Agent   │    │  JSON Parsing   │    │  Validation    │  │
│  │  (Gemini LLM)   │───▶│  & Extraction   │───▶│  & Seeding     │  │
│  └─────────────────┘    └─────────────────┘    └────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      REASONING ENGINE                                │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    STATE MANAGEMENT                          │   │
│  │   beliefs: []  │  goals: []  │  active_plan: []  │  meta    │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                  │                                   │
│         ┌────────────────────────┼────────────────────────┐         │
│         ▼                        ▼                        ▼         │
│  ┌─────────────┐         ┌─────────────┐         ┌─────────────┐   │
│  │  Forward    │         │    Rule     │         │  Backward   │   │
│  │  Reasoning  │────────▶│  Evaluation │────────▶│  Reasoning  │   │
│  └─────────────┘         └─────────────┘         └─────────────┘   │
│         │                        │                        │         │
│         └────────────────────────┴────────────────────────┘         │
│                                  │                                   │
│                                  ▼                                   │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                   DEFEATER MANAGEMENT                        │   │
│  │   Attach defeaters  │  Compute severity  │  Update status   │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    INVESTIGATION LAYER                               │
│  ┌─────────────────┐    ┌─────────────────┐    ┌────────────────┐  │
│  │  Investigation  │    │  Human Review   │    │  Belief        │  │
│  │  Agent (Gemini) │◀──▶│  Interface      │───▶│  Integration   │  │
│  └─────────────────┘    └─────────────────┘    └────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      OUTPUT LAYER                                    │
│  ┌─────────────────┐    ┌─────────────────┐    ┌────────────────┐  │
│  │  Recommendation │    │  Justification  │    │  Audit Trail   │  │
│  │  Generation     │    │  Report         │    │  Export        │  │
│  └─────────────────┘    └─────────────────┘    └────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

## Component Details

### 1. Claim Intake Layer

| Component | Description |
|-----------|-------------|
| **Intake Agent** | Gemini-powered conversational agent that collects claim data via sequential Q&A |
| **JSON Parsing** | Extracts structured data from agent responses |
| **Validation & Seeding** | Validates intake data and seeds initial beliefs |

### 2. State Management

The central state object holds all reasoning context:

```python
state = {
    "beliefs": [...],           # Facts about the claim
    "goals": [...],             # What we're trying to achieve
    "active_plan": [...],       # Plan steps with status
    "backward_analysis": {...}, # Goal gap analysis
    "claim_context": {...},     # Original claim data
    "iteration": 0,             # Current iteration count
}
```

### 3. Reasoning Engine

The reasoning engine operates in three phases:

| Phase | Function | Purpose |
|-------|----------|---------|
| **Forward** | `run_forward_reasoning_step()` | Derive new beliefs from existing ones |
| **Rule Evaluation** | `evaluate_workers_comp_rules()` | Apply domain rules, attach defeaters |
| **Backward** | `run_backward_analysis_for_key_goals()` | Analyze what's needed for goals |

### 4. Defeater Management

Defeaters are the core of defeasible reasoning:

```python
defeater = {
    "id": "fraud-check-1",
    "kind": "regulatory",        # undercutting, rebutting, regulatory, evidential
    "source_rule": "fraud_red_flag",
    "message": "Fraud score exceeds threshold",
    "severity": 0.85,
    "target_step_id": "step-approve",
}
```

### 5. Investigation Layer

Handles QUESTIONED steps through iterative refinement:

| Component | Description |
|-----------|-------------|
| **Investigation Agent** | Suggests additional beliefs to resolve issues |
| **Human Review** | Allows user to accept/reject/modify suggestions |
| **Belief Integration** | Adds approved beliefs, re-runs analysis |

### 6. Output Layer

Produces final recommendations with full justification:

- **APPROVE** — All requirements met, no blocking defeaters
- **DENY** — Conclusive regulatory violations or policy exclusions
- **ESCALATE** — Complex cases requiring human specialist review

## Data Flow

```
Claim Intake
     │
     ▼
seed_state_from_intake()
     │
     ▼
┌────────────────────────────────────────┐
│     ITERATION LOOP (max N times)       │
│  ┌──────────────────────────────────┐  │
│  │  1. run_forward_reasoning_step() │  │
│  │  2. evaluate_workers_comp_rules()│  │
│  │  3. run_backward_analysis()      │  │
│  │  4. check for QUESTIONED steps   │  │
│  │  5. investigation if needed      │  │
│  └──────────────────────────────────┘  │
│           ↓ (if converged)             │
└────────────────────────────────────────┘
     │
     ▼
generate_final_recommendation()
     │
     ▼
Output Report
```

## Key Design Principles

### 1. Separation of Concerns

- **Models** — Pure data structures (Belief, Defeater, PlanStep)
- **Rules** — Domain logic (employment, fraud, deadlines)
- **Reasoning** — Inference engine (forward, backward)
- **Agents** — LLM integration (intake, investigation)

### 2. Testability

The `SimpleContext` adapter allows running the reasoning engine without ADK:

```python
# Demo mode — no LLM needed
ctx = create_demo_context(beliefs=[...], claim_context={...})
result = evaluate_workers_comp_rules(ctx)
```

### 3. Transparency

Every decision includes:

- Which rules fired
- What defeaters were attached
- Why the status changed
- What evidence supports/contradicts

### 4. Extensibility

Add new rules easily:

```python
def rule_my_new_check(context: RuleContext) -> List[Dict]:
    # Implementation
    return violations

WORKERS_COMP_RULES["my_check"] = rule_my_new_check
```

## Technology Integration

| Technology | Role |
|------------|------|
| **Google ADK** | Agent orchestration, session management |
| **Google Gemini** | LLM for conversational intake and investigation |
| **Pydantic** | Data validation, model definitions |
| **Python dataclasses** | Lightweight domain objects |

## Next Steps

- [Core Concepts](Core-Concepts) — Understand defeasible reasoning
- [Rule Engine](Rule-Engine) — See how domain rules work
- [API Reference](API-Reference) — Function documentation
