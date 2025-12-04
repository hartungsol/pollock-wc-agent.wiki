# Pollock Workers' Compensation Agent Wiki

Welcome to the wiki for the **Pollock Workers' Compensation Defeasibility Agent** — a Pollock-style defeasible reasoning system for workers' compensation claim analysis.

## Quick Navigation

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Installation and configuration |
| [Architecture Overview](Architecture-Overview) | System design and components |
| [Core Concepts](Core-Concepts) | Defeasible reasoning fundamentals |
| [Domain Models](Domain-Models) | Belief, Goal, PlanStep, Defeater |
| [Forward Reasoning](Forward-Reasoning) | Deriving new beliefs automatically |
| [Backward Reasoning](Backward-Reasoning) | Goal decomposition and gap analysis |
| [Rule Engine](Rule-Engine) | Workers' compensation rules |
| [Agent Pipeline](Agent-Pipeline) | Intake, investigation, and analysis |
| [API Reference](API-Reference) | Function and class documentation |
| [Examples](Examples) | Demo scenarios and use cases |

## What is This Project?

This project implements John Pollock's **OSCAR-style defeasible reasoning** for analyzing workers' compensation claims. Unlike traditional rule-based systems, defeasible reasoning allows conclusions to be:

- **Provisional**: Initial conclusions can change
- **Revisable**: New evidence can override prior judgments  
- **Transparent**: Every decision includes its justification chain
- **Auditable**: The reasoning trail is preserved for compliance

## Key Features

```
┌─────────────────────────────────────────────────────────────┐
│  🧠 Defeasible Reasoning    │  📋 WC Domain Rules          │
│  • Prima facie reasons      │  • Employment eligibility    │
│  • Undercutting defeaters   │  • Course of employment      │
│  • Rebutting defeaters      │  • Notice deadlines          │
│  • Severity-based status    │  • Fraud detection           │
├─────────────────────────────────────────────────────────────┤
│  🔄 Forward Reasoning       │  🎯 Backward Reasoning       │
│  • Auto-derive beliefs      │  • Goal decomposition        │
│  • Premise matching         │  • Subgoal identification    │
│  • Transitive inference     │  • Gap analysis              │
├─────────────────────────────────────────────────────────────┤
│  🤖 Multi-Agent Pipeline    │  👤 Human-in-the-Loop        │
│  • Intake agent (Gemini)    │  • Belief review             │
│  • Investigation agent      │  • Manual entry              │
│  • Analysis orchestration   │  • Override capability       │
└─────────────────────────────────────────────────────────────┘
```

## Technology Stack

- **Python 3.10+**
- **Google Agent Development Kit (ADK)** — Agent orchestration
- **Google Gemini** — LLM for intake and investigation
- **Pydantic** — Data validation and models

## License

This project is licensed under the MIT License.

