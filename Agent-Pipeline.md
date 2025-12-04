# Agent Pipeline

This page describes the multi-agent pipeline for workers' compensation claim processing.

## Pipeline Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                          AGENT PIPELINE                              │
│                                                                      │
│   ┌───────────┐    ┌───────────┐    ┌───────────┐    ┌───────────┐ │
│   │  Intake   │───▶│ Analysis  │───▶│Investigation───▶│ Recommend │ │
│   │  Agent    │    │  Engine   │    │  Agent    │    │  Engine   │ │
│   └───────────┘    └───────────┘    └───────────┘    └───────────┘ │
│         │                │                │                │        │
│         ▼                ▼                ▼                ▼        │
│   Collect claim    Forward/Backward   Suggest new    Generate       │
│   data via Q&A     + Rule evaluation   beliefs       final decision │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

## 1. Intake Agent

The **Intake Agent** is a Gemini-powered conversational agent that collects claim information through sequential Q&A.

### Configuration

```python
INTAKE_APP_NAME = "wc_intake_app"
INTAKE_USER_ID = "wc_intake_user"
```

### Instruction

The agent follows a structured instruction to gather:

1. Jurisdiction (state/province)
2. Employee age
3. Occupation
4. Date of injury
5. Injury description
6. Work-relatedness
7. Date reported
8. Prior injuries
9. Current work status
10. Requested benefits
11. Additional notes

### Usage

```python
# Run interactive intake
intake_data = collect_claim_via_intake_agent(max_rounds=10)

# Result: structured dict with all claim fields
{
    "jurisdiction": "Illinois",
    "employee_age": 35,
    "occupation": "Warehouse Worker",
    "date_of_injury": "2024-11-01",
    "injury_description": "Back strain from lifting",
    "work_related": True,
    "date_reported": "2024-11-03",
    "prior_injuries": False,
    "current_work_status": "light duty",
    "requested_benefits": "medical + TTD",
    "additional_notes": ""
}
```

### Output Parsing

The agent outputs a JSON summary that is parsed:

```python
def parse_intake_json(agent_response: str) -> Optional[Dict]:
    """Extract JSON from agent response."""
```

## 2. State Initialization

After intake, the state is seeded with initial beliefs:

```python
def seed_state_from_intake(intake_data: dict) -> dict:
    """Convert intake data to reasoning state.
    
    Creates:
    - Beliefs from intake fields
    - Standard WC goals
    - Initial plan steps
    """
```

### Generated Beliefs

| Intake Field | Belief |
|--------------|--------|
| `jurisdiction` | `claim:jurisdiction={value}` |
| `employee_age` | `claimant:age={value}` |
| `occupation` | `employment:occupation={value}` |
| `date_of_injury` | `injury:date={value}` |
| `injury_description` | `injury:description={value}` |
| `work_related` | `injury:work_related={true/false}` |
| `prior_injuries` | `medical:prior_injury={true/false}` |
| `current_work_status` | `employment:current_status={value}` |

### Computed Beliefs

| Computation | Belief |
|-------------|--------|
| Days from injury to report | `compliance:notice_days_late={N}` |
| Fraud score (simulated) | `fraud:score={0.0-1.0}` |

## 3. Analysis Engine

The analysis engine runs the core reasoning loop.

### Single Pass

```python
def run_workers_comp_analyst_once(
    state: dict,
    verbose: bool = False
) -> dict:
    """Run one pass of the analysis pipeline.
    
    Steps:
    1. Forward reasoning (derive new beliefs)
    2. Rule evaluation (attach defeaters)
    3. Backward analysis (identify gaps)
    
    Returns:
        {
            "violations": [...],
            "rules_fired": [...],
            "status_summary": {...},
            "forward_beliefs_added": N,
            "backward_analysis_count": N
        }
    """
```

### Iterative Analysis

```python
def run_iterative_wc_analysis(
    state: dict,
    max_iterations: int = 5,
    verbose: bool = True
) -> dict:
    """Run analysis with investigation loop.
    
    Continues until:
    - No QUESTIONED steps remain
    - No new beliefs added
    - Max iterations reached
    
    Returns:
        {
            "iterations": N,
            "final_state": {...},
            "history": [...],
            "converged": True/False
        }
    """
```

## 4. Investigation Agent

The **Investigation Agent** suggests additional beliefs for QUESTIONED steps.

### Instruction

```python
WC_INVESTIGATION_INSTRUCTION = """
You are a Workers' Compensation Investigation Agent. Your job is to identify
missing facts, clarifications, and evidential details needed to resolve
QUESTIONED steps in a workers' compensation claim.
...
"""
```

### Suggestion Format

The agent outputs structured belief suggestions:

```json
{
  "beliefs": [
    {
      "proposition": "witness:supervisor_statement=Worker was on duty",
      "support": "Supervisor interview",
      "strength": 0.8
    }
  ],
  "reasoning": "To resolve the course of employment question, we need..."
}
```

### Usage

```python
def get_investigation_suggestions(
    questioned_steps: List[dict],
    current_beliefs: List[dict]
) -> List[dict]:
    """Get belief suggestions from Investigation Agent.
    
    Returns:
        List of suggested belief dicts
    """
```

## 5. Human-in-the-Loop

The interactive investigation mode allows human review.

### Belief Review

```python
def display_suggested_beliefs(beliefs: List[dict]) -> None:
    """Display beliefs for user review."""

def get_user_belief_selection(beliefs: List[dict]) -> List[dict]:
    """Get user selection (accept/reject/modify)."""
```

### User Inputs

| Input | Action |
|-------|--------|
| `1,3,5` | Accept beliefs 1, 3, and 5 |
| `all` | Accept all suggestions |
| `none` | Reject all suggestions |
| `m2` | Modify belief 2 |

### Manual Entry

```python
def get_manual_beliefs() -> List[dict]:
    """Allow user to enter custom beliefs."""
```

Format: `domain:attribute=value`

Examples:
- `medical:treating_physician_confirmed=true`
- `witness:statement=Worker was observed lifting at time of injury`

### Interactive Loop

```python
def run_interactive_wc_investigation(
    intake_data: dict,
    max_iterations: int = 5,
    verbose: bool = True
) -> dict:
    """Run full interactive investigation.
    
    Flow:
    1. Seed state from intake
    2. Run analysis
    3. If QUESTIONED steps:
       a. Get investigation suggestions
       b. User review/selection
       c. Add selected beliefs
       d. Repeat from step 2
    4. Generate recommendation
    """
```

## 6. Recommendation Engine

Generates final claim recommendation.

### Recommendation Types

| Type | Condition |
|------|-----------|
| **APPROVE** | All steps SUPPORTED, no blocking defeaters |
| **DENY** | Conclusive regulatory violation or policy exclusion |
| **ESCALATE** | Complex case requiring specialist review |

### Generation

```python
def generate_final_recommendation(result: dict) -> dict:
    """Generate recommendation from analysis result.
    
    Returns:
        {
            "decision": "APPROVE" | "DENY" | "ESCALATE",
            "confidence": 0.0-1.0,
            "justification": "...",
            "supporting_beliefs": [...],
            "blocking_defeaters": [...],
            "next_steps": [...]
        }
    """
```

### Display

```python
def print_final_recommendation(recommendation: dict) -> None:
    """Pretty-print the recommendation."""
```

## Complete Pipeline Example

```python
# 1. Collect claim data (interactive or programmatic)
intake_data = {
    "jurisdiction": "Illinois",
    "employee_age": 35,
    "occupation": "Warehouse Worker",
    "date_of_injury": "2024-11-01",
    "injury_description": "Back strain from lifting boxes",
    "work_related": True,
    "date_reported": "2024-11-03",
    "prior_injuries": False,
    "current_work_status": "light duty",
}

# 2. Run interactive investigation
result = run_interactive_wc_investigation(
    intake_data=intake_data,
    max_iterations=5,
    verbose=True
)

# 3. Generate recommendation
recommendation = generate_final_recommendation(result)

# 4. Display final decision
print_final_recommendation(recommendation)
```

## Agent Configuration

### Google ADK Setup

```python
from google.adk.agents import Agent
from google.adk.runners import Runner
from google.adk.sessions import InMemorySessionService

# Create agent
agent = Agent(
    name="wc_intake_agent",
    model="gemini-2.0-flash",
    instruction=WC_INTAKE_INSTRUCTION,
    tools=[...]
)

# Create runner
session_service = InMemorySessionService()
runner = Runner(
    agent=agent,
    app_name=APP_NAME,
    session_service=session_service
)
```

### Model Configuration

The system uses Gemini models:

| Agent | Model | Purpose |
|-------|-------|---------|
| Intake | `gemini-2.0-flash` | Fast Q&A collection |
| Investigation | `gemini-2.0-flash` | Belief suggestions |

## Next Steps

- [Examples](Examples) — Full demo scenarios
- [API Reference](API-Reference) — Function documentation
- [Getting Started](Getting-Started) — Setup guide
