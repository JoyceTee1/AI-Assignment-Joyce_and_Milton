# ID3 Decision Tree — CSD614 Artificial Intelligence

Implementation of the **ID3 (Iterative Dichotomiser 3)** decision tree algorithm from scratch in Python, for the CSD614 assignment (Dr. A.J. Fofanah).

## What this project does

- Builds decision trees using entropy and information gain (no `sklearn` for the core algorithm)
- Evaluates on three datasets: **Tennis**, **Sunburn**, and **Iris** (with discretization)
- Compares results to `sklearn.tree.DecisionTreeClassifier(criterion='entropy')`
- Applies reduced-error pruning on Iris

## Repository layout

```
id3-decision-tree-92604/
├── notebook.ipynb    # Main code, experiments, and explanations
├── report.pdf        # Written report (submit separately)
├── README.md
├── doc/              # Assignment and step-by-step guides
├── data/             # Saved datasets (optional)
└── figures/          # Tree visualizations and plots
```

GitHub Classroom repo name: **`id3-decision-tree-92604`**

## How to run

**Python version:** Use **3.11 or 3.12** if possible. On some systems, `matplotlib` has no wheel for 3.13+ yet; tree plots (Phase 5) need it.

1. Create a virtual environment (recommended):

   ```bash
   # Prefer 3.11 or 3.12, e.g. python3.12 -m venv .venv
   python3 -m venv .venv
   source .venv/bin/activate   # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   pip install matplotlib      # if the step above skips it
   ```

   A venv at `.venv/` (Python 3.13) may already exist from setup; select it as the Jupyter kernel in Cursor/VS Code.

2. Start Jupyter and open the notebook:

   ```bash
   jupyter notebook notebook.ipynb
   ```

   Or use VS Code / Cursor with the Jupyter extension.

3. Run all cells from the top, or section by section following `doc/CSD614_ID3_Step_by_Step_Implementation_Guide.md`.

## Documentation

| File | Purpose |
|------|---------|
| `doc/CSD614_ID3_Assignment_Guide.md` | Official requirements, rubric, datasets |
| `doc/CSD614_ID3_Step_by_Step_Implementation_Guide.md` | Phase-by-phase implementation order |
| `doc/CSD614_ID3_Report_Outline.md` | Structure for `report.pdf` (Phase 8) |
| `doc/SUBMISSION_CHECKLIST.md` | Final submission checklist (Phase 9) |

## Submission

- **GitHub Classroom:** push `notebook.ipynb`, `README.md`, `figures/`, etc.
- **LMS:** upload `notebook.ipynb` and `report.pdf` before **May 30, 2026 (23:59)**

## Author

**Student name:** Joyce Thomas  
**Student ID:** 92604
