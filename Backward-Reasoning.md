# Backward Reasoning

Backward reasoning decomposes goals into subgoals. Given a target conclusion, it identifies what must be established to achieve it.

## Overview

```
Goal: decision:approve_claim
           │
           ▼
    ┌──────┴──────┐
    │  Subgoals   │
    └─────────────┘
           │
    ┌──────┼──────┬──────────────┐
    ▼      ▼      ▼              ▼
analysis: compliance: risk:      medical:
compensability all_requirements fraud_cleared work_relatedness
_confirmed=true _met=true                     _confirmed=true
```

## How It Works

1. **Target a goal** — Specify what you want to achieve
2. **Find matching schema** — Lookup backward reason for this goal pattern
3. **Identify subgoals** — What beliefs/conditions are needed?
4. **Check satisfaction** — Which subgoals are already satisfied?
5. **Report gaps** — What's still missing?

## BackwardSchema

Defines what beliefs would satisfy a subgoal.

### Definition

```python
@dataclass
class BackwardSchema:
    pattern: str                    # Belief pattern to check
    required: bool = True           # Is this subgoal mandatory?
    alternatives: List[str] = []    # OR conditions (any one satisfies)
    description: str = ""           # Human-readable explanation
```

### Example

```python
schema = BackwardSchema(
    pattern="compliance:notice_deadline_met=true",
    required=True,
    alternatives=["compliance:notice_exception_granted=true"],
    description="Notice must be timely or have exception"
)
```

## BackwardReason

A complete backward reasoning rule.

### Definition

```python
@dataclass  
class BackwardReason:
    id: str
    name: str
    target_goal_pattern: str             # Goal this decomposes
    subgoals: List[BackwardSchema]       # Required subgoals
    description: str = ""                # Human-readable explanation
```

### Example

```python
approve_claim = BackwardReason(
    id="bw-approve-claim",
    name="Approve Claim Requirements",
    target_goal_pattern="decision:approve_claim",
    subgoals=[
        BackwardSchema("analysis:compensability_confirmed=true", required=True),
        BackwardSchema("compliance:all_requirements_met=true", required=True),
        BackwardSchema("risk:fraud_cleared=true", required=True),
        BackwardSchema("medical:work_relatedness_confirmed=true", required=True),
    ],
    description="All conditions required to approve a claim"
)
```

## Registered Backward Reasons

### decision:approve_claim

What's needed to approve a workers' compensation claim:

| Subgoal | Required | Description |
|---------|----------|-------------|
| `analysis:compensability_confirmed=true` | ✓ | Injury is compensable |
| `compliance:all_requirements_met=true` | ✓ | All regulatory requirements satisfied |
| `risk:fraud_cleared=true` | ✓ | No fraud indicators |
| `medical:work_relatedness_confirmed=true` | ✓ | Medical causation confirmed |

### decision:deny_claim

What's needed to deny a workers' compensation claim:

| Subgoal | Required | Description |
|---------|----------|-------------|
| `analysis:compensability_denied=true` | ✓ (or) | Not compensable |
| `compliance:fatal_violation=true` | ✓ (or) | Compliance violation |
| `fraud:confirmed=true` | ✓ (or) | Fraud confirmed |

### analysis:compensability_confirmed

What establishes compensability:

| Subgoal | Required | Description |
|---------|----------|-------------|
| `employment:eligible=true` | ✓ | Eligible employee |
| `employment:on_duty_at_time=true` | ✓ | Injury during work |
| `injury:work_caused=true` | ✓ | Work-related causation |

### decision:escalate_claim

When escalation is needed:

| Subgoal | Required | Description |
|---------|----------|-------------|
| `fraud:score>=0.8` | ✓ (or) | High fraud score |
| `injury:severity=catastrophic` | ✓ (or) | Severe injury |
| `compliance:complex_jurisdiction=true` | ✓ (or) | Complex regulations |

## Using Backward Reasoning

### Suggest Subgoals

```python
def suggest_backward_subgoals(
    goal_pattern: str,
    current_beliefs: List[str]
) -> Dict[str, Any]:
    """Analyze what's needed to achieve a goal.
    
    Returns:
        {
            "goal": "decision:approve_claim",
            "subgoals": [...],
            "satisfied": ["analysis:compensability_confirmed=true"],
            "missing": ["compliance:all_requirements_met=true"],
            "completeness": 0.5  # 50% complete
        }
    """
```

### Check Subgoals

```python
def check_subgoals_satisfied(
    subgoals: List[BackwardSchema],
    beliefs: List[str]
) -> Tuple[List[str], List[str]]:
    """Check which subgoals are satisfied by current beliefs.
    
    Returns:
        (satisfied_list, missing_list)
    """
```

### Integration Helper

```python
def run_backward_analysis_for_key_goals(state: dict) -> None:
    """Run backward analysis for standard WC goals.
    
    Analyzes:
    - decision:approve_claim
    - decision:deny_claim  
    - analysis:compensability_confirmed=true
    - decision:escalate_claim
    
    Results stored in state["backward_analysis"]
    """
```

### Display Helper

```python
def display_backward_analysis(state: dict) -> None:
    """Pretty-print the backward analysis results."""
```

## Example Usage

```python
# Current beliefs
state = {
    "beliefs": [
        {"proposition": "employment:eligible=true"},
        {"proposition": "employment:on_duty_at_time=true"},
        {"proposition": "injury:work_caused=true"},
        # Missing: compliance, fraud clearance, medical confirmation
    ]
}

# Run backward analysis
run_backward_analysis_for_key_goals(state)

# Display results
display_backward_analysis(state)
```

Output:
```
══════════════════════════════════════════════════════════════
BACKWARD ANALYSIS: What's Needed for Key Goals
══════════════════════════════════════════════════════════════

Goal: decision:approve_claim
──────────────────────────────────────────────────────────────
  Completeness: 25% (1 of 4 subgoals)
  
  ✓ SATISFIED:
    • analysis:compensability_confirmed=true
  
  ✗ MISSING:
    • compliance:all_requirements_met=true
    • risk:fraud_cleared=true
    • medical:work_relatedness_confirmed=true
```

## Adding Custom Backward Reasons

### Register a New Reason

```python
BACKWARDS_REASONS["my-custom-goal"] = BackwardReason(
    id="bw-my-goal",
    name="My Custom Goal",
    target_goal_pattern="custom:my_goal_achieved",
    subgoals=[
        BackwardSchema("prerequisite:condition_a=true", required=True),
        BackwardSchema("prerequisite:condition_b=true", required=True),
        BackwardSchema(
            "optional:nice_to_have=true",
            required=False,
            description="Optional enhancement"
        ),
    ],
    description="Decomposes my custom goal into subgoals"
)
```

### With Alternatives

```python
BackwardSchema(
    pattern="compliance:notice_on_time=true",
    required=True,
    alternatives=[
        "compliance:notice_exception=true",
        "compliance:notice_waiver=true"
    ],
    description="Timely notice OR exception OR waiver"
)
```

## Integration with Forward Reasoning

Backward and forward reasoning work together:

1. **Forward** derives new beliefs automatically
2. **Backward** shows what's still needed for goals
3. **Investigation** gathers missing evidence
4. **Forward** runs again with new beliefs
5. **Backward** re-evaluates progress

```
┌─────────────────────────────────────────────────────────┐
│                    REASONING LOOP                        │
│                                                          │
│   Forward Reasoning                                      │
│         │                                                │
│         ▼                                                │
│   Rule Evaluation ──► Attach Defeaters                  │
│         │                                                │
│         ▼                                                │
│   Backward Analysis ──► Identify Gaps                   │
│         │                                                │
│         ▼                                                │
│   Investigation ──► Gather Evidence                     │
│         │                                                │
│         └────────────────────────────────────────────┐  │
│                                                       │  │
│   ◄──────────────────────────────────────────────────┘  │
│   (loop until converged or max iterations)              │
└─────────────────────────────────────────────────────────┘
```

## Use Cases

| Use Case | Backward Reasoning Role |
|----------|-------------------------|
| **Gap Analysis** | "What's missing to approve?" |
| **Investigation Guidance** | "What evidence should we gather?" |
| **Progress Tracking** | "How close are we to the goal?" |
| **Justification** | "Why can't we decide yet?" |

## Next Steps

- [Forward Reasoning](Forward-Reasoning) — Deriving beliefs
- [Rule Engine](Rule-Engine) — Domain rules and defeaters
- [Agent Pipeline](Agent-Pipeline) — Investigation workflow
