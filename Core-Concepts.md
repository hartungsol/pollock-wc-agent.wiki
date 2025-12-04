# Core Concepts

This page explains the fundamental concepts of **defeasible reasoning** as implemented in this project.

## What is Defeasible Reasoning?

Defeasible reasoning is a form of non-monotonic reasoning where conclusions can be **defeated** by additional information. Unlike classical logic where adding premises can only add conclusions, defeasible reasoning allows new evidence to **retract** previous conclusions.

### Classical Logic vs Defeasible Reasoning

| Aspect | Classical Logic | Defeasible Reasoning |
|--------|-----------------|----------------------|
| Conclusions | Permanent once derived | Can be withdrawn |
| New evidence | Only adds conclusions | Can remove conclusions |
| Conflicts | Leads to contradiction | Resolved by defeat |
| Use case | Mathematics, proofs | Real-world reasoning |

### Real-World Example

Consider this workers' compensation scenario:

1. **Initial evidence**: Employee reports back injury at work
2. **Prima facie conclusion**: Claim appears compensable
3. **New evidence**: Injury occurred during lunch break off-premises
4. **Defeated conclusion**: Claim may not be compensable (course of employment issue)

This is exactly how human claim adjusters reason — initial conclusions are provisional and subject to revision.

## John Pollock's OSCAR System

This project is inspired by John Pollock's **OSCAR** (Ordinary Subjectivity with Coherent Autoepistemic Reasoning) system, developed at the University of Arizona.

### Key OSCAR Concepts

| Concept | Description |
|---------|-------------|
| **Reasons** | Justifications for conclusions |
| **Prima Facie Reasons** | Defeasible — can be overridden |
| **Conclusive Reasons** | Indefeasible — cannot be overridden |
| **Defeaters** | Reasons that attack other reasons |
| **Argument Status** | UNDEFEATED, DEFEATED, or UNDECIDED |

## Reasons

A **reason** is a justification for believing something. Reasons have:

- **Premises** — What must be true for the reason to apply
- **Conclusions** — What the reason supports
- **Strength** — How strong the justification is (0.0 to 1.0)

### Prima Facie Reasons

Prima facie reasons provide **defeasible** justification. They can be overridden by stronger counter-reasons.

```python
# Example: Employment status provides prima facie reason for compensability
reason = Reason(
    id="employment-reason",
    name="Full-time Employment",
    kind=ReasonKind.PRIMA_FACIE,
    premises=["employment:status=full_time"],
    conclusions=["claim:eligible=true"],
    base_strength=0.7,
)
```

### Conclusive Reasons

Conclusive reasons provide **indefeasible** justification. They cannot be overridden (typically from regulations or statutes).

```python
# Example: Regulatory requirement cannot be waived
reason = Reason(
    id="notice-deadline",
    name="Statutory Notice Deadline",
    kind=ReasonKind.CONCLUSIVE,
    premises=["notice:days_late>30"],
    conclusions=["claim:barred=true"],
    base_strength=1.0,
)
```

## Defeaters

A **defeater** is a reason that attacks another reason. There are two main types:

### Undercutting Defeaters

Undercutting defeaters attack the **inference connection** between premises and conclusion, without attacking the conclusion directly.

```
Premise: Bird → Flies (birds typically fly)
Undercutter: Penguin → ¬(Bird → Flies) (penguins don't fly despite being birds)
```

**Workers' Comp Example:**
- Reason: "Employee was at work" → "Injury is compensable"
- Undercutter: "Employee was on unpaid personal break" → attacks the inference

### Rebutting Defeaters

Rebutting defeaters attack the **conclusion directly** with contrary evidence.

```
Reason: "Witness says X happened"
Rebutter: "Video evidence shows X did not happen"
```

**Workers' Comp Example:**
- Reason: "Employee reports injury on duty"
- Rebutter: "Surveillance shows employee was off-site at time of alleged injury"

### Defeater Types in This Project

| Type | Code | Description |
|------|------|-------------|
| Undercutting | `undercutting` | Attacks inference, not conclusion |
| Rebutting | `rebutting` | Attacks conclusion directly |
| Regulatory | `regulatory` | Based on statutory requirements |
| Evidential | `evidential` | Based on evidence gaps/conflicts |

## Argument Status

Each plan step (argument) has a status based on its defeaters:

### SUPPORTED

No active defeaters. The step's conclusion is **currently justified**.

```python
step = {
    "id": "verify-employment",
    "description": "Verify employment status",
    "defeaters": [],
    "status": "SUPPORTED"  # ✓ No issues
}
```

### QUESTIONED

Has defeaters but below the defeat threshold (severity < 0.8). Needs **investigation**.

```python
step = {
    "id": "assess-compensability",
    "description": "Assess prima facie compensability",
    "defeaters": [
        {"kind": "evidential", "severity": 0.5, "message": "Prior injury history unclear"}
    ],
    "status": "QUESTIONED"  # ⚠️ Needs more info
}
```

### DEFEATED

Has strong defeaters (severity ≥ 0.8). Step is **blocked** until defeaters are resolved.

```python
step = {
    "id": "approve-claim",
    "description": "Approve claim for payment",
    "defeaters": [
        {"kind": "regulatory", "severity": 0.9, "message": "Notice deadline exceeded by 45 days"}
    ],
    "status": "DEFEATED"  # ✗ Cannot proceed
}
```

## Severity Thresholds

| Severity Range | Status | Meaning |
|----------------|--------|---------|
| 0.0 | SUPPORTED | No defeaters |
| 0.0 - 0.79 | QUESTIONED | Investigate further |
| 0.8 - 1.0 | DEFEATED | Blocked |

### Special Cases

- **Regulatory defeaters** with severity ≥ 0.8 are **conclusive** and always cause DEFEATED status
- **Multiple defeaters** — max severity determines status

## Belief Structure

Beliefs are the facts in the reasoning system:

```python
belief = {
    "id": "emp-status-1",
    "proposition": "employment:status=full_time",
    "support": "HR records verified",
    "strength": 0.9
}
```

### Belief Naming Conventions

| Prefix | Domain |
|--------|--------|
| `employment:` | Employment facts |
| `injury:` | Injury details |
| `claim:` | Claim status |
| `medical:` | Medical evidence |
| `witness:` | Witness statements |
| `compliance:` | Regulatory compliance |
| `fraud:` | Fraud indicators |
| `decision:` | Final decisions |

## The Reasoning Cycle

```
           ┌─────────────────┐
           │  Initial Beliefs │
           └────────┬────────┘
                    │
                    ▼
           ┌─────────────────┐
           │ Forward Reasoning│ ──────► New derived beliefs
           └────────┬────────┘
                    │
                    ▼
           ┌─────────────────┐
           │ Rule Evaluation  │ ──────► Defeaters attached
           └────────┬────────┘
                    │
                    ▼
           ┌─────────────────┐
           │ Status Update    │ ──────► SUPPORTED/QUESTIONED/DEFEATED
           └────────┬────────┘
                    │
                    ▼
           ┌─────────────────┐
           │Backward Analysis │ ──────► Gap identification
           └────────┬────────┘
                    │
             QUESTIONED steps?
                    │
            ┌───────┴───────┐
            │Yes            │No
            ▼               ▼
    ┌───────────────┐  ┌───────────────┐
    │ Investigation │  │    Done       │
    └───────┬───────┘  └───────────────┘
            │
            ▼
    Add new beliefs, repeat
```

## Next Steps

- [Forward Reasoning](Forward-Reasoning) — How beliefs are derived
- [Backward Reasoning](Backward-Reasoning) — Goal decomposition
- [Rule Engine](Rule-Engine) — Domain-specific rules
