# Getting Started

This guide walks you through setting up and running the Pollock Workers' Compensation Agent.

## Prerequisites

- **Python 3.10+** 
- **Google API Key** with access to Gemini models
- **Git** (for cloning the repository)

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/hartungsol/pollock-wc-agent.git
cd pollock-wc-agent
```

### 2. Create Virtual Environment

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure API Key

```bash
cp .env.example .env
```

Edit `.env` and add your Google API key:

```
GOOGLE_API_KEY=your-google-api-key-here
```

## Running the Notebook

### In VS Code

1. Open VS Code
2. Install the Jupyter extension if not already installed
3. Open `pollock_WC_Defeasibility_agent.ipynb`
4. Select the Python interpreter from your virtual environment
5. Run cells sequentially (or use "Run All")

### In JupyterLab

```bash
pip install jupyterlab
jupyter lab
```

Then navigate to and open the notebook.

## Quick Test

After running the core cells, test with this minimal example:

```python
# Create a simple claim context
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

# Run analysis
state = seed_state_from_intake(intake_data)
result = run_iterative_wc_analysis(state, max_iterations=3, verbose=True)
```

## Notebook Execution Order

For proper initialization, run cells in this order:

| Order | Section | Purpose |
|-------|---------|---------|
| 1 | Imports & Config | Load libraries, set API key |
| 2 | Core Models | Define Belief, Goal, PlanStep, Defeater |
| 3 | SimpleContext | Load context adapter |
| 4 | OSCAR Reasoning | Load reason objects and argument graphs |
| 5 | Forward/Backward | Load reasoning layers |
| 6 | WC Domain | Load workers' comp models |
| 7 | Rules | Load defeasibility rules |
| 8+ | Demos | Run specific scenarios |

## Troubleshooting

### API Key Not Found

```
⚠️  WARNING: GOOGLE_API_KEY not set!
```

**Solution**: Ensure `.env` file exists with valid key, or set directly:

```python
import os
os.environ["GOOGLE_API_KEY"] = "your-key-here"
```

### Import Errors

If you see `ModuleNotFoundError`:

```bash
pip install google-adk google-genai pydantic python-dotenv
```

### Pydantic Deprecation Warning

```
PydanticDeprecatedSince20: Support for class-based `config` is deprecated
```

This is a harmless warning and can be ignored. Will be updated in a future version.

## Next Steps

- Read the [Core Concepts](Core-Concepts) to understand defeasible reasoning
- Explore the [Architecture Overview](Architecture-Overview) for system design
- Try the [Examples](Examples) to see different claim scenarios
