# CLAUDE.md — AI Assistant Guide for amortization-table

## Project Overview

This is a single-file Jupyter Notebook project that implements a **mortgage amortization calculator with prepayment support**. Created in 2018 by CY Zhu, it is primarily educational/demonstration code showing how to model amortization calculations in Python.

- **License:** MIT (Copyright © 2018 CY Zhu)
- **Language:** Python (Jupyter Notebook)
- **Dependencies:** `pandas`, `matplotlib`
- **No build system, package manager, test suite, or CI/CD pipeline**

---

## Repository Structure

```
amortization-table/
├── CLAUDE.md           # This file
├── LICENSE             # MIT License
└── amortTable.ipynb    # Main (and only) source file — Jupyter Notebook
```

---

## Main Source File: `amortTable.ipynb`

The notebook has 6 cells:

| Cell | Type     | Purpose |
|------|----------|---------|
| 0    | Markdown | Introduction to amortization concepts and summary of loan parameters |
| 1    | Code     | Imports: `pandas`, `matplotlib` |
| 2    | Code     | Loan parameter setup and monthly payment calculation |
| 3    | Code     | Main amortization loop — builds the cashflow `DataFrame` |
| 4    | Code     | Line chart: Interest, Principal, and combined payment over time |
| 5    | Code     | Line chart: Accumulated total interest and remaining balance over time |

### Key Parameters (Cell 2)

```python
loanAmount = 240000          # Principal in dollars
iR = 4                       # Annual interest rate (%)
term = 30                    # Loan term in years
monthlyRate = iR / (12 * 100)
loanTerm = term * 12         # 360 monthly periods

# Monthly payment formula
pmt = loanAmount * (monthlyRate / (1 - (1 + monthlyRate) ** (-loanTerm)))

# Prepayment schedule: {month_number: extra_payment_amount}
prepayment = {2: 100, 5: 500}
```

### Amortization Loop (Cell 3)

The loop iterates from month 1 to `loanTerm`, computing for each period:
- **Interest** = `balance × monthlyRate`
- **Principal** = `pmt − interest`
- **Prepayment** = extra amount from the prepayment schedule (if any)
- **Balance** = `balance − principal − prepayment`

Terminates early when balance reaches or goes below zero. The output is a `pandas.DataFrame` with columns `[PmtNo, Interest, Principle, Prepayment, Balance]`, rounded to 2 decimal places.

> **Note:** "Principle" is a misspelling of "Principal" that is present throughout the existing code. Preserve this spelling when editing to avoid breaking column references.

---

## Development Workflow

### Running the Notebook

```bash
# Install dependencies (if not already available)
pip install pandas matplotlib jupyter

# Launch the notebook
jupyter notebook amortTable.ipynb
# or
jupyter lab amortTable.ipynb
```

Run cells in order (top to bottom). Cell 3 depends on variables from Cell 2; Cells 4–5 depend on the DataFrame produced in Cell 3.

### Editing the Notebook

- Edit via Jupyter UI, or use a text editor that supports `.ipynb` (VS Code with Jupyter extension, etc.)
- The notebook file is JSON — avoid editing it raw unless you are familiar with the format.
- Clear all cell outputs before committing to keep diffs readable:
  - Jupyter: **Kernel → Restart & Clear Output**, then save.
  - CLI: `jupyter nbconvert --ClearOutputPreprocessor.enabled=True --to notebook --inplace amortTable.ipynb`

### No Tests or Linting

There are no automated tests, linters, or formatters configured. Validate correctness by running the notebook end-to-end and spot-checking the output table and charts.

---

## Git Conventions

- **Main branch:** `master`
- **Feature branches:** `claude/<description>-<id>` (e.g., `claude/add-claude-documentation-e5zBR`)
- Two commits in history (both from the initial upload in 2018); keep commit messages descriptive.
- Clear notebook outputs before committing to minimize diff noise.

---

## Key Conventions for AI Assistants

1. **Single-file scope** — All logic lives in `amortTable.ipynb`. Do not add new Python files or restructure unless explicitly requested.
2. **Preserve misspelling** — The column name `Principle` (should be "Principal") appears throughout. Keep it consistent to avoid breaking downstream cell references.
3. **No package manager** — Do not add `requirements.txt`, `setup.py`, `pyproject.toml`, or similar unless asked.
4. **No test framework** — Do not add pytest/unittest stubs unless asked.
5. **Minimal changes** — This is a simple, self-contained notebook. Favour targeted edits over refactoring.
6. **Clear outputs before committing** — Notebook outputs (tables, plots) should be stripped before git commits to keep diffs clean.
7. **Python scientific stack** — Stick to `pandas` and `matplotlib` for data manipulation and visualization; do not introduce heavy dependencies (numpy is acceptable as it is already a transitive dependency).
