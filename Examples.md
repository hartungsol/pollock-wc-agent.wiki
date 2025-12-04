# Examples

This page provides complete examples of using the Pollock Workers' Compensation Agent.

## Example 1: Standard Compensable Claim

A clean claim that should proceed without significant issues.

### Scenario

| Field | Value |
|-------|-------|
| Jurisdiction | Illinois |
| Employee | Full-time warehouse worker, age 35 |
| Injury | Back strain from lifting boxes |
| On Duty | Yes (warehouse floor) |
| Report Delay | 2 days (within deadline) |
| Fraud Score | 0.15 (very low) |
| Prior Injuries | None |

### Code

```python
# Define claim
intake_data = {
    "jurisdiction": "Illinois",
    "employee_age": 35,
    "occupation": "Warehouse Worker",
    "date_of_injury": "2024-11-01",
    "injury_description": "Back strain from lifting boxes on warehouse floor",
    "work_related": True,
    "date_reported": "2024-11-03",
    "prior_injuries": False,
    "current_work_status": "light duty",
    "requested_benefits": "medical + TTD",
}

# Run analysis
state = seed_state_from_intake(intake_data)
result = run_iterative_wc_analysis(state, max_iterations=3, verbose=True)

# Generate recommendation
recommendation = generate_final_recommendation(result)
print_final_recommendation(recommendation)
```

### Expected Output

```
══════════════════════════════════════════════════════════════════════
FINAL RECOMMENDATION
══════════════════════════════════════════════════════════════════════

  Decision: ✅ APPROVE
  Confidence: 0.92

  Justification:
  All eligibility requirements met. Employee is full-time, injury occurred
  during work duties, reported timely, no fraud indicators detected.

  Supporting Beliefs:
  • employment:status=full_time
  • employment:on_duty_at_time=true
  • compliance:notice_deadline_met=true
  • fraud:cleared=true

  Blocking Defeaters: None

  Next Steps:
  • Proceed to medical review
  • Calculate benefit amounts
  • Issue initial payment
```

---

## Example 2: Contractor Exclusion

An independent contractor filing a workers' comp claim.

### Scenario

| Field | Value |
|-------|-------|
| Jurisdiction | California |
| Employee | Independent contractor |
| Injury | Repetitive strain |
| On Duty | Yes |

### Code

```python
intake_data = {
    "jurisdiction": "California",
    "employee_age": 42,
    "occupation": "Delivery Driver",
    "employment_status": "contractor",  # Key field
    "date_of_injury": "2024-10-15",
    "injury_description": "Repetitive strain injury in shoulder",
    "work_related": True,
    "date_reported": "2024-10-16",
    "prior_injuries": False,
    "current_work_status": "off work",
}

# Seed with explicit contractor status
state = seed_state_from_intake(intake_data)
state["beliefs"].append({
    "id": "emp-status",
    "proposition": "employment:status=contractor",
    "support": "Contract agreement on file",
    "strength": 0.95
})

result = run_iterative_wc_analysis(state, max_iterations=2)
recommendation = generate_final_recommendation(result)
print_final_recommendation(recommendation)
```

### Expected Output

```
══════════════════════════════════════════════════════════════════════
FINAL RECOMMENDATION
══════════════════════════════════════════════════════════════════════

  Decision: ❌ DENY
  Confidence: 0.95

  Justification:
  Claimant is classified as an independent contractor. Workers' compensation
  coverage does not extend to independent contractors under California law.

  Blocking Defeaters:
  • [REGULATORY] employment_eligibility: Independent contractor is not
    eligible for workers' compensation benefits (severity: 0.90)

  Next Steps:
  • Issue denial letter with contractor exclusion explanation
  • Provide information about alternative remedies
  • Document contractor classification evidence
```

---

## Example 3: Late Reporting

A claim filed significantly past the notice deadline.

### Scenario

| Field | Value |
|-------|-------|
| Jurisdiction | Texas |
| Injury Date | 60 days ago |
| Report Date | Today |
| Notice Deadline | 30 days (Texas) |

### Code

```python
from datetime import date, timedelta

injury_date = date.today() - timedelta(days=60)
report_date = date.today()

intake_data = {
    "jurisdiction": "Texas",
    "employee_age": 28,
    "occupation": "Construction Worker",
    "date_of_injury": injury_date.isoformat(),
    "injury_description": "Knee injury from fall",
    "work_related": True,
    "date_reported": report_date.isoformat(),
    "prior_injuries": False,
    "current_work_status": "off work",
}

state = seed_state_from_intake(intake_data)
result = run_iterative_wc_analysis(state, max_iterations=3, verbose=True)
recommendation = generate_final_recommendation(result)
```

### Expected Output

```
══════════════════════════════════════════════════════════════════════
ANALYSIS SUMMARY
══════════════════════════════════════════════════════════════════════

Plan Step Status:
  [DEFEATED] verify-notice: Notice deadline exceeded
  [SUPPORTED] verify-employment: Employment verified
  [DEFEATED] approve-claim: Blocked by notice violation

Defeaters:
  • late_reporting (regulatory, severity 0.90):
    "Notice filed 60 days after injury, exceeding Texas 30-day deadline"

══════════════════════════════════════════════════════════════════════
FINAL RECOMMENDATION: ⚠️ ESCALATE
══════════════════════════════════════════════════════════════════════

  Justification:
  Notice deadline significantly exceeded. Claim may be barred unless
  exception applies. Escalate for legal review of potential exceptions.

  Next Steps:
  • Review for good cause exception (medical incapacity, employer knowledge)
  • Request explanation for delay from claimant
  • Legal review of statutory bar applicability
```

---

## Example 4: Fraud Red Flag

A claim with elevated fraud indicators.

### Scenario

| Field | Value |
|-------|-------|
| Jurisdiction | Illinois |
| Fraud Score | 0.82 (above 0.70 threshold) |
| Indicators | Monday injury, delayed report, conflicting statements |

### Code

```python
intake_data = {
    "jurisdiction": "Illinois",
    "employee_age": 45,
    "occupation": "Office Worker",
    "date_of_injury": "2024-11-04",  # Monday
    "injury_description": "Back pain, unclear mechanism",
    "work_related": True,
    "date_reported": "2024-11-18",  # 14 days later
    "prior_injuries": True,  # Same body part
    "current_work_status": "off work",
    "additional_notes": "Conflicting witness accounts",
}

state = seed_state_from_intake(intake_data)

# Add fraud indicators
state["beliefs"].extend([
    {"proposition": "fraud:score=0.82", "strength": 0.9},
    {"proposition": "fraud:monday_injury=true", "strength": 0.7},
    {"proposition": "fraud:delayed_report=true", "strength": 0.8},
    {"proposition": "fraud:conflicting_statements=true", "strength": 0.85},
])

result = run_iterative_wc_analysis(state, max_iterations=2)
recommendation = generate_final_recommendation(result)
```

### Expected Output

```
══════════════════════════════════════════════════════════════════════
FINAL RECOMMENDATION: ⚠️ ESCALATE
══════════════════════════════════════════════════════════════════════

  Decision: Escalate to Special Investigations Unit
  Confidence: 0.88

  Justification:
  Multiple fraud indicators detected. Fraud score (0.82) exceeds Illinois
  threshold (0.70). Claim requires SIU investigation before determination.

  Blocking Defeaters:
  • [REGULATORY] fraud_red_flag: Fraud score exceeds jurisdiction threshold
    (severity: 0.85)

  Fraud Indicators:
  • Monday injury pattern
  • 14-day reporting delay
  • Conflicting witness statements
  • Prior injury to same body part

  Next Steps:
  • Refer to Special Investigations Unit
  • Obtain recorded statement from claimant
  • Interview all witnesses
  • Review surveillance footage if available
  • Compare with prior injury medical records
```

---

## Example 5: Interactive Investigation

Using the human-in-the-loop investigation mode.

### Code

```python
intake_data = {
    "jurisdiction": "Illinois",
    "employee_age": 38,
    "occupation": "Nurse",
    "date_of_injury": "2024-11-10",
    "injury_description": "Back injury while lifting patient",
    "work_related": True,
    "date_reported": "2024-11-12",
    "prior_injuries": True,  # Triggers investigation
    "current_work_status": "light duty",
}

# Run interactive mode
result = run_interactive_wc_investigation(
    intake_data=intake_data,
    max_iterations=5,
    verbose=True
)
```

### Sample Interactive Session

```
══════════════════════════════════════════════════════════════════════
ITERATION 1: Initial Analysis
══════════════════════════════════════════════════════════════════════

Forward Reasoning: 2 new beliefs derived
Rule Evaluation: 1 rule fired (prior_injury)

Plan Status:
  [SUPPORTED] verify-employment
  [QUESTIONED] assess-compensability ← Prior injury concern
  [SUPPORTED] verify-notice

══════════════════════════════════════════════════════════════════════
INVESTIGATION AGENT SUGGESTIONS
══════════════════════════════════════════════════════════════════════

  1. medical:prior_injury_resolved=true
     "Confirm prior back injury fully healed before current incident"
     
  2. medical:treating_physician_opinion=new_injury
     "Treating physician confirms this is a new injury, not aggravation"
     
  3. witness:supervisor_confirmed_lift=true
     "Supervisor witnessed the patient lifting incident"

Enter selections (e.g., "1,3" or "all" or "none"): 1,2,3

Adding 3 beliefs...

══════════════════════════════════════════════════════════════════════
ITERATION 2: Re-analysis
══════════════════════════════════════════════════════════════════════

Forward Reasoning: 1 new belief derived
Rule Evaluation: 0 new violations

Plan Status:
  [SUPPORTED] verify-employment
  [SUPPORTED] assess-compensability ← Resolved!
  [SUPPORTED] verify-notice
  [SUPPORTED] approve-claim

All steps SUPPORTED. Converged in 2 iterations.

══════════════════════════════════════════════════════════════════════
FINAL RECOMMENDATION: ✅ APPROVE
══════════════════════════════════════════════════════════════════════
```

---

## Example 6: Forward & Backward Reasoning Demo

Demonstrating the reasoning layers explicitly.

### Code

```python
# Initialize state
state = {
    "beliefs": [
        {"proposition": "employment:status=full_time", "strength": 0.9},
        {"proposition": "employment:on_duty_at_time=true", "strength": 0.85},
        {"proposition": "injury:body_part=back", "strength": 0.9},
        {"proposition": "injury:mechanism=lifting", "strength": 0.8},
    ],
    "goals": [],
    "active_plan": [],
}

# Step 1: Forward reasoning
print("=== FORWARD REASONING ===")
new_beliefs = run_forward_reasoning_step(state)
print(f"Derived {new_beliefs} new beliefs:")
for b in state["beliefs"]:
    if "derived" in b.get("support", "").lower():
        print(f"  • {b['proposition']}")

# Step 2: Backward analysis
print("\n=== BACKWARD ANALYSIS ===")
run_backward_analysis_for_key_goals(state)
display_backward_analysis(state)
```

### Expected Output

```
=== FORWARD REASONING ===
Derived 2 new beliefs:
  • claim:prima_facie_compensable=true
  • employment:eligible=true

=== BACKWARD ANALYSIS ===

Goal: decision:approve_claim
────────────────────────────────────────
  Completeness: 50% (2 of 4 subgoals)
  
  ✓ SATISFIED:
    • analysis:compensability_confirmed=true
    • employment:eligible=true
  
  ✗ MISSING:
    • compliance:all_requirements_met=true
    • risk:fraud_cleared=true

Goal: decision:deny_claim
────────────────────────────────────────
  Completeness: 0% (0 of 3 subgoals)
  
  ✗ MISSING:
    • analysis:compensability_denied=true
    • compliance:fatal_violation=true
    • fraud:confirmed=true
```

---

## Running the Demos

All examples are available in the notebook in the **Demo** sections (cells 27-39). To run:

1. Execute all cells from the beginning through the Rules section
2. Navigate to the desired demo cell
3. Run the demo cell

For interactive demos, you'll be prompted for input in the notebook interface.
