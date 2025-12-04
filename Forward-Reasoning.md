# Forward Reasoning

Forward reasoning automatically derives new beliefs from existing ones. When premises are satisfied, the reasoner infers new conclusions.

## Overview

```
Existing Beliefs          Forward Reason           Derived Belief
─────────────────────────────────────────────────────────────────
employment:status=full_time    ┐
                               ├──► employment:eligible=true
employment:on_duty=true        ┘
```

## How It Works

1. **Check premises** — Does the current belief set satisfy all premises?
2. **Match patterns** — Premises can use exact match, prefix, or variable binding
3. **Generate conclusion** — If premises match, add the conclusion as a new belief
4. **Mark as derived** — Derived beliefs track their source reason

## ForwardsPremise

A premise that must be satisfied for a forward reason to fire.

### Definition

```python
@dataclass
class ForwardsPremise:
    belief_prefix: str      # Belief key to match
    operator: str           # "=", "!=", "exists", "not_exists", ">", "<"
    value: Any              # Expected value (if applicable)
    bind_to: str = ""       # Variable name to capture matched value
```

### Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `=` | Exact value match | `employment:status = full_time` |
| `!=` | Value not equal | `fraud:score != 0` |
| `exists` | Belief exists | `medical:report exists` |
| `not_exists` | Belief missing | `witness:statement not_exists` |
| `>` | Greater than | `fraud:score > 0.7` |
| `<` | Less than | `claim:days_to_report < 30` |

### Example

```python
premise = ForwardsPremise(
    belief_prefix="employment:status",
    operator="=",
    value="full_time",
    bind_to="emp_status"  # Captures "full_time" as variable
)
```

## ForwardsReason

A complete forward reasoning rule.

### Definition

```python
@dataclass
class ForwardsReason:
    id: str
    name: str
    premises: List[ForwardsPremise]      # All must be satisfied
    conclusion_template: str              # Template for derived belief
    strength: float = 0.7                 # Strength of derived belief
    description: str = ""                 # Human-readable explanation
    defeasible: bool = True               # Can conclusion be defeated?
```

### Example

```python
employment_eligibility = ForwardsReason(
    id="fw-emp-eligible",
    name="Employment Eligibility",
    premises=[
        ForwardsPremise("employment:status", "=", "full_time"),
        ForwardsPremise("employment:on_duty_at_time", "=", "true"),
    ],
    conclusion_template="claim:prima_facie_compensable=true",
    strength=0.8,
    description="Full-time employee on duty → prima facie compensable",
    defeasible=True
)
```

## Registered Forward Reasons

The system includes these pre-registered forward reasons:

### Employment & Eligibility

| ID | Premises | Conclusion |
|----|----------|------------|
| `fw-emp-eligible` | `employment:status=full_time` ∧ `employment:on_duty=true` | `claim:prima_facie_compensable=true` |
| `fw-contractor-ineligible` | `employment:status=contractor` | `claim:eligible=false` |

### Compliance

| ID | Premises | Conclusion |
|----|----------|------------|
| `fw-timely-notice` | `compliance:notice_days_late<30` | `compliance:notice_timely=true` |
| `fw-late-notice` | `compliance:notice_days_late>=30` | `compliance:notice_violation=true` |

### Fraud Detection

| ID | Premises | Conclusion |
|----|----------|------------|
| `fw-fraud-clear` | `fraud:score<0.7` | `fraud:cleared=true` |
| `fw-fraud-flag` | `fraud:score>=0.7` | `fraud:investigation_required=true` |

### Medical

| ID | Premises | Conclusion |
|----|----------|------------|
| `fw-medical-confirmed` | `medical:treating_physician_confirmed=true` ∧ `medical:causation_opinion=work_related` | `medical:work_relatedness_confirmed=true` |

## Using Forward Reasoning

### Apply Forward Reasons

```python
def apply_forwards_reasons(state: dict) -> int:
    """Apply all registered forward reasons to current beliefs.
    
    Returns:
        Number of new beliefs added
    """
```

### Integration Helper

```python
def run_forward_reasoning_step(state: dict) -> int:
    """Run forward reasoning as part of the analysis pipeline.
    
    Wraps apply_forwards_reasons() with logging and state updates.
    
    Returns:
        Count of newly derived beliefs
    """
```

### Example Usage

```python
# Initial beliefs
state = {
    "beliefs": [
        {"proposition": "employment:status=full_time", "strength": 0.9},
        {"proposition": "employment:on_duty_at_time=true", "strength": 0.85},
    ]
}

# Run forward reasoning
new_count = run_forward_reasoning_step(state)

# Result: state["beliefs"] now includes:
# {"proposition": "claim:prima_facie_compensable=true", "strength": 0.8, 
#  "support": "Derived by fw-emp-eligible"}
```

## Adding Custom Forward Reasons

### Register a New Reason

```python
FORWARDS_REASONS["my-custom-reason"] = ForwardsReason(
    id="my-custom-reason",
    name="My Custom Inference",
    premises=[
        ForwardsPremise("some:condition", "=", "true"),
        ForwardsPremise("another:fact", "exists", None),
    ],
    conclusion_template="derived:my_conclusion=true",
    strength=0.75,
    description="When X and Y, conclude Z"
)
```

### Variable Binding

Use `bind_to` to capture values and `{variable}` in templates:

```python
ForwardsReason(
    id="fw-jurisdiction-specific",
    premises=[
        ForwardsPremise("claim:jurisdiction", "exists", None, bind_to="jurisdiction"),
    ],
    conclusion_template="compliance:jurisdiction_rules_apply={jurisdiction}",
    description="Captures jurisdiction for compliance lookup"
)
```

## Chained Inference

Forward reasons can chain — derived beliefs can trigger additional reasons:

```
Initial: employment:status=full_time
    │
    ▼ (fw-emp-eligible)
Derived: claim:prima_facie_compensable=true
    │
    ▼ (fw-compensable-to-review)
Derived: workflow:medical_review_required=true
```

The `apply_forwards_reasons()` function runs until no new beliefs are derived (fixpoint).

## Defeasibility

Forward-derived conclusions are **defeasible by default**:

- Derived beliefs can be defeated by later evidence
- Set `defeasible=False` for conclusive inferences
- Defeat doesn't remove beliefs but affects plan step status

## Next Steps

- [Backward Reasoning](Backward-Reasoning) — Goal decomposition
- [Rule Engine](Rule-Engine) — How domain rules attach defeaters
- [Core Concepts](Core-Concepts) — Defeasibility fundamentals
