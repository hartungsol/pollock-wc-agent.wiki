# API Reference

Complete function and class documentation for the Pollock Workers' Compensation Agent.

## Core Models

### Belief

```python
class Belief(BaseModel):
    """A belief/proposition with support and confidence strength."""
    
    id: str                    # Unique identifier
    proposition: str           # The fact (e.g., "employment:status=full_time")
    support: str = ""          # Evidence/source for this belief
    strength: float = 0.7      # Confidence level (0.0 to 1.0)
```

### Goal

```python
class Goal(BaseModel):
    """A goal with priority and optional deadline."""
    
    id: str                         # Unique identifier
    description: str                # What we're trying to achieve
    priority: int = 5               # Priority level (1-10)
    deadline: datetime | None = None  # Optional deadline
```

### PlanStep

```python
class PlanStep(BaseModel):
    """A step in a plan with enhanced defeasibility support."""
    
    id: str                              # Unique identifier
    description: str                     # What this step does
    preconditions: list[str] = []        # What must be true before execution
    effects: list[str] = []              # What becomes true after execution
    risk_factors: list[str] = []         # Potential issues to watch
    defeaters: list[dict] = []           # Attached defeaters
    status: str = "SUPPORTED"            # SUPPORTED, QUESTIONED, DEFEATED
```

### Defeater

```python
@dataclass
class Defeater:
    """Structured representation of a defeater in Pollock-style reasoning."""
    
    id: str                              # Unique identifier
    kind: str                            # undercutting, rebutting, regulatory, evidential
    source_rule: str                     # Name/ID of the rule that generated this
    message: str                         # Human-readable explanation
    severity: float = 1.0                # Strength (0.0 to 1.0)
    target_step_id: Optional[str] = None # Step ID this defeater attacks
    target_reason_ids: List[str] = []    # Reason IDs this defeater attacks
    
    def to_dict(self) -> Dict[str, Any]:
        """Convert to dictionary representation."""
```

---

## Status Computation

### compute_step_status

```python
def compute_step_status(defeaters: list) -> str:
    """
    Compute the status of a plan step based on its defeaters.
    
    Args:
        defeaters: List of defeater dicts, each with at least 'severity' key.
    
    Returns:
        One of: 'SUPPORTED', 'QUESTIONED', 'DEFEATED'
    
    Semantics:
        - SUPPORTED: No active defeaters
        - QUESTIONED: Has defeaters but max severity < 0.8
        - DEFEATED: Has defeater with severity >= 0.8
    """
```

### update_step_status

```python
def update_step_status(step: dict) -> str:
    """
    Update and return the status of a plan step based on its defeaters.
    
    Args:
        step: Plan step dict with 'defeaters' list
        
    Returns:
        The computed status string
    """
```

### update_all_step_statuses

```python
def update_all_step_statuses(plan: list) -> Dict[str, int]:
    """
    Update status for all steps in a plan and return summary counts.
    
    Args:
        plan: List of plan step dicts
        
    Returns:
        Dict with counts: {"SUPPORTED": N, "QUESTIONED": N, "DEFEATED": N}
    """
```

---

## Defeater Management

### create_defeater

```python
def create_defeater(
    source_rule: str,
    message: str,
    kind: str = "regulatory",
    severity: float = 1.0,
    defeater_count: int = 0,
) -> Defeater:
    """Create a new Defeater instance."""
```

### add_defeater_to_step

```python
def add_defeater_to_step(
    step: dict,
    kind: str,
    source_rule: str,
    message: str,
    severity: float = 1.0,
) -> bool:
    """
    Add a structured defeater to a plan step.
    
    Args:
        step: Plan step dict
        kind: Defeater type (undercutting, rebutting, regulatory, evidential)
        source_rule: Name of the rule generating this defeater
        message: Human-readable explanation
        severity: Strength of the defeater (0.0 to 1.0)
    
    Returns:
        True if defeater was added, False if duplicate
    """
```

---

## Forward Reasoning

### ForwardsPremise

```python
@dataclass
class ForwardsPremise:
    """A premise that must be satisfied for a forward reason to fire."""
    
    belief_prefix: str    # Belief key to match
    operator: str         # "=", "!=", "exists", "not_exists", ">", "<"
    value: Any            # Expected value (if applicable)
    bind_to: str = ""     # Variable name to capture matched value
```

### ForwardsReason

```python
@dataclass
class ForwardsReason:
    """A complete forward reasoning rule."""
    
    id: str
    name: str
    premises: List[ForwardsPremise]    # All must be satisfied
    conclusion_template: str            # Template for derived belief
    strength: float = 0.7               # Strength of derived belief
    description: str = ""               # Human-readable explanation
    defeasible: bool = True             # Can conclusion be defeated?
```

### apply_forwards_reasons

```python
def apply_forwards_reasons(state: dict) -> int:
    """
    Apply all registered forward reasons to current beliefs.
    
    Args:
        state: State dict with 'beliefs' list
    
    Returns:
        Number of new beliefs added
    """
```

### run_forward_reasoning_step

```python
def run_forward_reasoning_step(state: dict) -> int:
    """
    Run forward reasoning as part of the analysis pipeline.
    
    Args:
        state: State dict with 'beliefs' list
    
    Returns:
        Count of newly derived beliefs
    """
```

---

## Backward Reasoning

### BackwardSchema

```python
@dataclass
class BackwardSchema:
    """Defines what beliefs would satisfy a subgoal."""
    
    pattern: str                  # Belief pattern to check
    required: bool = True         # Is this subgoal mandatory?
    alternatives: List[str] = []  # OR conditions
    description: str = ""         # Human-readable explanation
```

### BackwardReason

```python
@dataclass
class BackwardReason:
    """A complete backward reasoning rule."""
    
    id: str
    name: str
    target_goal_pattern: str           # Goal this decomposes
    subgoals: List[BackwardSchema]     # Required subgoals
    description: str = ""              # Human-readable explanation
```

### suggest_backward_subgoals

```python
def suggest_backward_subgoals(
    goal_pattern: str,
    current_beliefs: List[str]
) -> Dict[str, Any]:
    """
    Analyze what's needed to achieve a goal.
    
    Args:
        goal_pattern: The goal to analyze
        current_beliefs: List of current belief propositions
    
    Returns:
        {
            "goal": str,
            "subgoals": List[BackwardSchema],
            "satisfied": List[str],
            "missing": List[str],
            "completeness": float
        }
    """
```

### run_backward_analysis_for_key_goals

```python
def run_backward_analysis_for_key_goals(state: dict) -> None:
    """
    Run backward analysis for standard WC goals.
    
    Analyzes: approve_claim, deny_claim, compensability, escalate
    Results stored in state["backward_analysis"]
    """
```

### display_backward_analysis

```python
def display_backward_analysis(state: dict) -> None:
    """Pretty-print the backward analysis results."""
```

---

## Rule Engine

### RuleContext

```python
class RuleContext:
    """Context object passed to each rule function."""
    
    def __init__(self, beliefs: list, plan: list, claim_context: dict):
        ...
    
    def get_belief(self, key: str) -> Optional[str]:
        """Get belief value by key prefix."""
    
    def has_belief(self, pattern: str) -> bool:
        """Check if a belief matching pattern exists."""
    
    def find_step(self, step_id: str) -> Optional[dict]:
        """Find a plan step by ID."""
    
    def add_violation(self, violation: dict) -> None:
        """Record a rule violation."""
```

### evaluate_workers_comp_rules

```python
def evaluate_workers_comp_rules(context: RuleContext) -> Dict[str, Any]:
    """
    Run all registered WC rules against current state.
    
    Args:
        context: RuleContext with beliefs and plan
    
    Returns:
        {
            "violations": List[Dict],
            "rules_fired": List[str],
            "plan_updated": bool,
            "status_summary": Dict[str, int]
        }
    """
```

---

## State Management

### seed_state_from_intake

```python
def seed_state_from_intake(intake_data: dict) -> dict:
    """
    Convert intake data to reasoning state.
    
    Args:
        intake_data: Dict with claim fields from intake
    
    Returns:
        State dict with beliefs, goals, and plan
    """
```

### SimpleContext

```python
@dataclass
class SimpleContext:
    """Lightweight context for standalone demos and testing."""
    
    beliefs: List[Dict[str, Any]]
    goals: List[Dict[str, Any]]
    plan: List[Dict[str, Any]]
    claim_context: Dict[str, Any]
    iteration: int = 0
    metadata: Dict[str, Any] = field(default_factory=dict)
```

### create_demo_context

```python
def create_demo_context(
    initial_beliefs: List[Dict] = None,
    initial_goals: List[Dict] = None,
    claim_context: Dict = None,
) -> SimpleContext:
    """Create a SimpleContext for demo/testing purposes."""
```

---

## Analysis Pipeline

### run_workers_comp_analyst_once

```python
def run_workers_comp_analyst_once(
    state: dict,
    verbose: bool = False
) -> dict:
    """
    Run one pass of the analysis pipeline.
    
    Steps:
        1. Forward reasoning
        2. Rule evaluation
        3. Backward analysis
    
    Returns:
        {
            "violations": List,
            "rules_fired": List,
            "status_summary": Dict,
            "forward_beliefs_added": int,
            "backward_analysis_count": int
        }
    """
```

### run_iterative_wc_analysis

```python
def run_iterative_wc_analysis(
    state: dict,
    max_iterations: int = 5,
    verbose: bool = True
) -> dict:
    """
    Run analysis with investigation loop.
    
    Args:
        state: Initial state with beliefs, goals, plan
        max_iterations: Maximum analysis iterations
        verbose: Print progress information
    
    Returns:
        {
            "iterations": int,
            "final_state": dict,
            "history": List[dict],
            "converged": bool
        }
    """
```

### run_interactive_wc_investigation

```python
def run_interactive_wc_investigation(
    intake_data: dict,
    max_iterations: int = 5,
    verbose: bool = True
) -> dict:
    """
    Run full interactive investigation with human-in-the-loop.
    
    Args:
        intake_data: Dict with claim fields
        max_iterations: Maximum investigation iterations
        verbose: Print progress information
    
    Returns:
        Analysis result dict
    """
```

---

## Recommendation

### generate_final_recommendation

```python
def generate_final_recommendation(result: dict) -> dict:
    """
    Generate recommendation from analysis result.
    
    Args:
        result: Analysis result from run_iterative_wc_analysis
    
    Returns:
        {
            "decision": str,  # APPROVE, DENY, ESCALATE
            "confidence": float,
            "justification": str,
            "supporting_beliefs": List,
            "blocking_defeaters": List,
            "next_steps": List
        }
    """
```

### print_final_recommendation

```python
def print_final_recommendation(recommendation: dict) -> None:
    """Pretty-print the recommendation."""
```

---

## Display Utilities

### format_plan_for_display

```python
def format_plan_for_display(plan: List[dict]) -> str:
    """Format plan steps for display with status indicators."""
```

### format_defeaters_summary

```python
def format_defeaters_summary(defeaters: List[dict]) -> str:
    """Group and format defeaters by kind."""
```

### format_resolution_recommendation

```python
def format_resolution_recommendation(defeaters: List[dict]) -> str:
    """Generate resolution recommendations for defeaters."""
```

---

## Constants

### Severity Thresholds

```python
SEVERITY_THRESHOLD_DEFEATED = 0.8   # >= this means DEFEATED
SEVERITY_THRESHOLD_QUESTIONED = 0.0  # any defeater means QUESTIONED
```

### Registries

```python
FORWARDS_REASONS: Dict[str, ForwardsReason] = {...}
BACKWARDS_REASONS: Dict[str, BackwardReason] = {...}
WORKERS_COMP_RULES: Dict[str, Callable] = {...}
```
