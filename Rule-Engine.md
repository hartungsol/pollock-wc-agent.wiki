# Rule Engine

The rule engine evaluates workers' compensation domain rules and attaches defeaters to plan steps.

## Overview

Rules inspect the current belief state and flag issues by attaching **defeaters** to relevant plan steps.

```
Beliefs ────► Rule Engine ────► Defeaters attached to Plan Steps
```

## RuleContext

Rules receive a `RuleContext` that provides access to beliefs and plan steps.

### Definition

```python
class RuleContext:
    def __init__(self, beliefs: list, plan: list, claim_context: dict):
        self.plan = plan
        self.claim_context = claim_context
        self.violations = []
        self._belief_index = {}  # Indexed for fast lookup
    
    def get_belief(self, key: str) -> Optional[str]:
        """Get belief value by key prefix."""
        
    def has_belief(self, pattern: str) -> bool:
        """Check if a belief matching pattern exists."""
        
    def find_step(self, step_id: str) -> Optional[dict]:
        """Find a plan step by ID."""
        
    def add_violation(self, violation: dict) -> None:
        """Record a rule violation."""
```

## Rule Function Signature

Each rule is a function that:
1. Receives a `RuleContext`
2. Checks conditions against beliefs
3. Attaches defeaters to plan steps
4. Returns a list of violations

```python
def rule_example(context: RuleContext) -> List[Dict[str, Any]]:
    """Check for [condition] and attach defeaters if found.
    
    Args:
        context: RuleContext with beliefs and plan
        
    Returns:
        List of violation dicts (for reporting)
    """
    violations = []
    
    # Check condition
    if context.get_belief("some:condition") == "bad_value":
        # Find relevant step
        step = context.find_step("some-step-id")
        if step:
            # Attach defeater
            add_defeater_to_step(
                step,
                kind="regulatory",
                source_rule="example_rule",
                message="Condition violated",
                severity=0.8
            )
            violations.append({"rule": "example", "issue": "..."})
    
    return violations
```

## Implemented Rules

### 1. Employment Eligibility

Checks if the claimant is an eligible employee (not contractor/volunteer).

```python
def rule_employment_eligibility(context: RuleContext) -> List[Dict]:
```

| Trigger | Effect | Severity |
|---------|--------|----------|
| `employment:status=contractor` | Defeats compensability | 0.9 |
| `employment:status=volunteer` | Defeats compensability | 0.9 |

### 2. Course of Employment

Checks if injury occurred during work duties.

```python
def rule_course_of_employment(context: RuleContext) -> List[Dict]:
```

| Trigger | Effect | Severity |
|---------|--------|----------|
| `employment:on_duty=false` | Defeats compensability | 0.85 |
| `injury:location=off_premises` (personal) | Questions compensability | 0.7 |

### 3. Late Reporting

Checks if claim was reported within jurisdiction deadline.

```python
def rule_late_reporting(context: RuleContext) -> List[Dict]:
```

| Trigger | Effect | Severity |
|---------|--------|----------|
| Days late > 45 | Defeats approval | 0.9 |
| Days late > 30 | Questions approval | 0.7 |
| Days late > 15 | Minor flag | 0.5 |

Jurisdiction-specific deadlines:
| Jurisdiction | Notice Deadline |
|--------------|-----------------|
| California | 30 days |
| Illinois | 45 days |
| Texas | 30 days |
| New York | 30 days |
| Default | 30 days |

### 4. Fraud Red Flag

Checks fraud score against jurisdiction threshold.

```python
def rule_fraud_red_flag(context: RuleContext) -> List[Dict]:
```

| Trigger | Effect | Severity |
|---------|--------|----------|
| Score ≥ threshold | Defeats auto-approval, requires SIU | 0.85 |
| Score ≥ 0.6 | Questions approval | 0.6 |

Jurisdiction-specific thresholds:
| Jurisdiction | Fraud Threshold |
|--------------|-----------------|
| California | 0.75 |
| Illinois | 0.70 |
| Texas | 0.65 |
| Default | 0.70 |

### 5. Mandatory Review

Checks if injury severity requires additional review.

```python
def rule_mandatory_review(context: RuleContext) -> List[Dict]:
```

| Trigger | Effect | Severity |
|---------|--------|----------|
| `injury:severity=catastrophic` | Requires special review | 0.7 |
| `injury:severity=severe` | Requires additional review | 0.5 |

### 6. Prior Injury Check

Flags claims with pre-existing condition concerns.

```python
def rule_prior_injury(context: RuleContext) -> List[Dict]:
```

| Trigger | Effect | Severity |
|---------|--------|----------|
| `medical:prior_injury=true` + same body part | Questions causation | 0.6 |

## Rule Registry

All rules are registered in `WORKERS_COMP_RULES`:

```python
WORKERS_COMP_RULES: Dict[str, Callable] = {
    "employment_eligibility": rule_employment_eligibility,
    "course_of_employment": rule_course_of_employment,
    "late_reporting": rule_late_reporting,
    "fraud_red_flag": rule_fraud_red_flag,
    "mandatory_review": rule_mandatory_review,
    "prior_injury": rule_prior_injury,
}
```

## Running Rules

### Evaluate All Rules

```python
def evaluate_workers_comp_rules(context: RuleContext) -> Dict[str, Any]:
    """Run all registered WC rules against current state.
    
    Returns:
        {
            "violations": [...],
            "rules_fired": ["employment_eligibility", ...],
            "plan_updated": True,
            "status_summary": {"SUPPORTED": 3, "QUESTIONED": 1, "DEFEATED": 1}
        }
    """
```

### Example Usage

```python
# Create context
context = RuleContext(
    beliefs=state["beliefs"],
    plan=state["active_plan"],
    claim_context=state.get("claim_context", {})
)

# Run all rules
results = evaluate_workers_comp_rules(context)

# Check results
print(f"Rules fired: {results['rules_fired']}")
print(f"Violations: {len(results['violations'])}")
print(f"Status summary: {results['status_summary']}")
```

## Adding Custom Rules

### Step 1: Define the Rule Function

```python
def rule_my_custom_check(context: RuleContext) -> List[Dict[str, Any]]:
    """Check for my custom condition."""
    violations = []
    
    # Get relevant belief
    my_value = context.get_belief("my:condition")
    
    if my_value == "problematic":
        # Find step to attach defeater
        step = context.find_step("relevant-step-id")
        if step:
            add_defeater_to_step(
                step,
                kind="regulatory",  # or undercutting, rebutting, evidential
                source_rule="my_custom_check",
                message="Custom condition violated: explanation here",
                severity=0.75
            )
            violations.append({
                "rule": "my_custom_check",
                "issue": "Problematic condition detected",
                "value": my_value
            })
    
    return violations
```

### Step 2: Register the Rule

```python
WORKERS_COMP_RULES["my_custom_check"] = rule_my_custom_check
```

### Step 3: Test the Rule

```python
# Create test context
test_context = RuleContext(
    beliefs=[{"proposition": "my:condition=problematic"}],
    plan=[{"id": "relevant-step-id", "defeaters": [], "status": "SUPPORTED"}],
    claim_context={}
)

# Run rule
violations = rule_my_custom_check(test_context)
assert len(violations) == 1
assert test_context.plan[0]["status"] == "QUESTIONED"  # or DEFEATED
```

## Defeater Attachment

### add_defeater_to_step

```python
def add_defeater_to_step(
    step: dict,
    kind: str,           # undercutting, rebutting, regulatory, evidential
    source_rule: str,    # Rule ID that generated this
    message: str,        # Human-readable explanation
    severity: float = 1.0
) -> bool:
    """Add a defeater to a plan step.
    
    Returns:
        True if added, False if duplicate
    """
```

### update_step_status

```python
def update_step_status(step: dict) -> str:
    """Recompute step status based on current defeaters.
    
    Returns:
        New status: SUPPORTED, QUESTIONED, or DEFEATED
    """
```

## Status Computation

The central `compute_step_status()` function determines status:

```python
def compute_step_status(defeaters: list) -> str:
    if not defeaters:
        return "SUPPORTED"
    
    max_severity = max(d.get("severity", 1.0) for d in defeaters)
    
    # Regulatory defeaters with high severity are conclusive
    if any(d.get("kind") == "regulatory" and d.get("severity", 1.0) >= 0.8 
           for d in defeaters):
        return "DEFEATED"
    
    if max_severity >= 0.8:
        return "DEFEATED"
    
    return "QUESTIONED"
```

## Next Steps

- [Agent Pipeline](Agent-Pipeline) — How rules integrate with agents
- [Examples](Examples) — See rules in action
- [API Reference](API-Reference) — Complete function documentation
