# Domain Models

This page documents the core data models used throughout the system.

## Overview

| Model | Purpose | Location |
|-------|---------|----------|
| `Belief` | Facts and assertions | Cell 4 |
| `Goal` | Objectives to achieve | Cell 4 |
| `PlanStep` | Actions with status | Cell 4 |
| `Defeater` | Reasons against conclusions | Cell 4 |
| `Reason` | OSCAR-style justifications | Cell 8 |
| `WorkersCompPlanStep` | WC-specific step extension | Cell 18 |

## Belief

A **Belief** represents a fact or assertion in the reasoning system.

### Definition

```python
class Belief(BaseModel):
    id: str                              # Unique identifier
    proposition: str                     # The fact (e.g., "employment:status=full_time")
    support: str = ""                    # Evidence/source for this belief
    strength: float = 0.7                # Confidence level (0.0 to 1.0)
```

### Proposition Naming Convention

Propositions follow a `domain:attribute=value` pattern:

| Domain | Examples |
|--------|----------|
| `employment:` | `employment:status=full_time`, `employment:on_duty=true` |
| `injury:` | `injury:body_part=back`, `injury:type=strain` |
| `claim:` | `claim:jurisdiction=Illinois`, `claim:reported_on_time=true` |
| `medical:` | `medical:treating_physician_confirmed=true` |
| `witness:` | `witness:statement=Worker was lifting boxes when injury occurred` |
| `fraud:` | `fraud:score=0.65`, `fraud:indicators_present=false` |
| `compliance:` | `compliance:notice_deadline_met=true` |
| `decision:` | `decision:approve_claim`, `decision:deny_claim` |

### Example

```python
belief = Belief(
    id="emp-001",
    proposition="employment:status=full_time",
    support="Verified via HR system records",
    strength=0.95
)
```

## Goal

A **Goal** represents an objective the system is trying to achieve.

### Definition

```python
class Goal(BaseModel):
    id: str                              # Unique identifier
    description: str                     # What we're trying to achieve
    priority: int = 5                    # Priority level (1-10)
    deadline: datetime | None = None     # Optional deadline
```

### Standard Goals

| Goal ID | Description |
|---------|-------------|
| `resolve_claim` | Process the claim to a final decision |
| `ensure_compliance` | Meet all regulatory requirements |
| `detect_fraud` | Identify potential fraud indicators |
| `approve_claim` | Approve claim for benefits |
| `deny_claim` | Deny claim with justification |

### Example

```python
goal = Goal(
    id="goal-resolve",
    description="Resolve workers' compensation claim fairly and compliantly",
    priority=10
)
```

## PlanStep

A **PlanStep** represents a discrete action in the claim processing plan.

### Definition

```python
class PlanStep(BaseModel):
    id: str                              # Unique identifier
    description: str                     # What this step does
    preconditions: list[str] = []        # What must be true before execution
    effects: list[str] = []              # What becomes true after execution
    risk_factors: list[str] = []         # Potential issues to watch
    defeaters: list[dict] = []           # Attached defeaters
    status: str = "SUPPORTED"            # SUPPORTED, QUESTIONED, DEFEATED
```

### Status Values

| Status | Meaning | Action |
|--------|---------|--------|
| `SUPPORTED` | No blocking issues | Proceed normally |
| `QUESTIONED` | Issues need investigation | Gather more evidence |
| `DEFEATED` | Blocked by strong defeaters | Cannot proceed |

### Standard Plan Steps

| Step ID | Description |
|---------|-------------|
| `verify-employment` | Verify employment eligibility |
| `assess-compensability` | Assess prima facie compensability |
| `check-fraud` | Evaluate fraud indicators |
| `verify-notice` | Verify timely reporting |
| `review-medical` | Review medical documentation |
| `approve-claim` | Final approval decision |

### Example

```python
step = PlanStep(
    id="verify-employment",
    description="Verify claimant's employment status and eligibility",
    preconditions=["claim:submitted=true"],
    effects=["employment:verified=true"],
    risk_factors=["contractor_status", "volunteer_status"],
    defeaters=[],
    status="SUPPORTED"
)
```

## Defeater

A **Defeater** represents a reason why a step's conclusion may not hold.

### Definition

```python
@dataclass
class Defeater:
    id: str                              # Unique identifier
    kind: str                            # undercutting, rebutting, regulatory, evidential
    source_rule: str                     # Rule that generated this defeater
    message: str                         # Human-readable explanation
    severity: float = 1.0                # Strength (0.0 to 1.0)
    target_step_id: Optional[str] = None # Step this attacks
    target_reason_ids: List[str] = []    # Reasons this attacks
```

### Defeater Kinds

| Kind | Description | Example |
|------|-------------|---------|
| `undercutting` | Attacks inference, not conclusion | "Break was unpaid personal time" |
| `rebutting` | Attacks conclusion directly | "Video shows employee off-site" |
| `regulatory` | Based on statutory requirements | "Notice deadline exceeded" |
| `evidential` | Based on evidence gaps | "No witness statements available" |

### Severity Scale

| Range | Interpretation |
|-------|----------------|
| 0.0 - 0.3 | Minor concern |
| 0.4 - 0.6 | Moderate issue |
| 0.7 - 0.79 | Significant problem |
| 0.8 - 1.0 | Blocking issue (causes DEFEATED) |

### Example

```python
defeater = Defeater(
    id="fraud-check-1",
    kind="regulatory",
    source_rule="fraud_red_flag",
    message="Fraud score (0.85) exceeds jurisdiction threshold (0.70)",
    severity=0.85,
    target_step_id="approve-claim"
)
```

## Reason (OSCAR-Style)

A **Reason** is a first-class justification object inspired by Pollock's OSCAR.

### Definition

```python
@dataclass
class Reason:
    id: str
    name: str
    kind: ReasonKind                     # PRIMA_FACIE or CONCLUSIVE
    premises: List[str] = []             # Required beliefs
    conclusions: List[str] = []          # What this reason supports
    base_strength: float = 0.5           # Base justification strength
    computed_strength: float = 0.5       # After evidence adjustments
    defeasible: bool = True              # Can be defeated?
    evidence_sources: List[str] = []     # Supporting evidence
    undercutters: List[str] = []         # Reason IDs that undercut this
    defeated_by: List[str] = []          # Reason IDs that rebut this
```

### Reason Kinds

```python
class ReasonKind(str, Enum):
    PRIMA_FACIE = "prima_facie"    # Defeasible
    CONCLUSIVE = "conclusive"       # Indefeasible
```

## WorkersCompPlanStep

Extended plan step with workers' compensation specific fields.

### Definition

```python
class WorkersCompPlanStep(BaseModel):
    id: str
    description: str
    preconditions: List[str] = []
    effects: List[str] = []
    risk_factors: List[str] = []
    defeaters: List[Dict] = []
    status: str = "SUPPORTED"
    
    # WC-specific extensions
    required_documents: List[str] = []   # Documents needed for this step
    regulatory_dependencies: List[str] = []  # Regulations that apply
    jurisdiction_specific: bool = False  # Varies by state?
```

## State Object

The central state object holds all reasoning context:

```python
state = {
    # Core reasoning
    "beliefs": List[Dict],           # All beliefs
    "goals": List[Dict],             # All goals
    "active_plan": List[Dict],       # Plan steps with status
    
    # Analysis results
    "backward_analysis": Dict,       # Goal gap analysis
    "rule_results": Dict,            # Rule evaluation results
    
    # Metadata
    "claim_context": Dict,           # Original intake data
    "iteration": int,                # Current iteration
    "metadata": Dict,                # Additional context
}
```

## Conversion Functions

### Belief to Dict

```python
belief_dict = {
    "id": belief.id,
    "proposition": belief.proposition,
    "support": belief.support,
    "strength": belief.strength
}
```

### Defeater to Dict

```python
defeater_dict = defeater.to_dict()
# Returns: {"id": ..., "kind": ..., "source_rule": ..., ...}
```

## Next Steps

- [Forward Reasoning](Forward-Reasoning) — How beliefs are derived
- [Rule Engine](Rule-Engine) — How rules generate defeaters
- [API Reference](API-Reference) — Function documentation
