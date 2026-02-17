# Command-Line Calculator — Module 4 (IS601)

A professional-grade command-line calculator built in Python featuring a REPL interface, abstract base classes, a factory pattern with decorator-based registration, calculation history, and 100% test coverage enforced via GitHub Actions.

---

## Features

- **REPL Interface** — continuous interactive loop with `>>` prompt.
- **Arithmetic Operations** — addition, subtraction, multiplication, and division.
- **Special Commands** — `help`, `history`, and `exit`.
- **Calculation History** — every successful calculation is stored and viewable during the session.
- **Abstract Base Class** — `Calculation` ABC defines the contract; concrete classes (`AddCalculation`, `SubtractCalculation`, etc.) implement `execute()`.
- **CalculationFactory** — decorator-based registration (`@CalculationFactory.register_calculation`) with dynamic instance creation.
- **LBYL & EAFP** — demonstrates both error-handling paradigms:
  - *LBYL*: empty input check, special command checks, division-by-zero guard.
  - *EAFP*: input parsing via try/except, KeyboardInterrupt/EOFError handling.
- **100% Test Coverage** — enforced locally and in CI with branch coverage.

---

## Project Structure

```
.
├── .github/workflows/tests.yml        # GitHub Actions CI pipeline
├── app/
│   ├── __init__.py
│   ├── calculator/__init__.py          # REPL logic with help, history, exit
│   ├── calculation/__init__.py         # ABC, concrete classes, CalculationFactory
│   └── operation/__init__.py           # Static arithmetic methods
├── tests/
│   ├── __init__.py
│   ├── conftest.py                     # Factory reset fixture
│   ├── test_operations.py              # Unit + parameterized tests for Operation
│   ├── test_calculation.py             # Unit + parameterized tests for Calculation classes & factory
│   └── test_calculator.py             # REPL integration tests
├── main.py                             # Entry point
├── pytest.ini
├── .coveragerc
├── requirements.txt
└── README.md
```

---

## Setup

```bash
# Clone the repository
git clone <repository-url>
cd <repository-directory>

# Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate        # macOS / Linux
venv\Scripts\activate.bat       # Windows

# Install dependencies
pip install -r requirements.txt
```

---

## Usage

```bash
python main.py
```

### Commands

| Input              | Description                              |
|--------------------|------------------------------------------|
| `add 10 5`        | Addition → AddCalculation: 10.0 Add 5.0 = 15.0 |
| `subtract 20 3`   | Subtraction → SubtractCalculation: 20.0 Subtract 3.0 = 17.0 |
| `multiply 7 8`    | Multiplication → MultiplyCalculation: 7.0 Multiply 8.0 = 56.0 |
| `divide 20 4`     | Division → DivideCalculation: 20.0 Divide 4.0 = 5.0 |
| `help`            | Display usage instructions                |
| `history`         | Show calculation history                  |
| `exit`            | Quit the calculator                       |

---

## Testing

```bash
# Run all tests with coverage
python -m pytest

# Enforce 100% threshold explicitly
python -m pytest --cov=app --cov-fail-under=100
```

### Test Files

| File                          | Tests | Scope                                                  |
|-------------------------------|-------|--------------------------------------------------------|
| `tests/test_operations.py`    | 21    | Unit tests for all arithmetic operations + invalid types |
| `tests/test_calculation.py`   | 29    | Calculation classes, factory, __str__/__repr__, parameterized |
| `tests/test_calculator.py`    | 17    | Full REPL integration: commands, errors, edge cases     |

---

## Continuous Integration

GitHub Actions (`.github/workflows/tests.yml`) runs on every push/PR to `main`:

1. Checks out the code.
2. Installs dependencies.
3. Runs `pytest --cov=app --cov-fail-under=100` — **build fails if coverage drops below 100%**.

---

## Design Decisions

- **Abstract Base Class** — `Calculation` ABC enforces that all subclasses implement `execute()`, enabling polymorphism.
- **Factory + Decorator Registration** — `@CalculationFactory.register_calculation('add')` registers classes dynamically, following the Open/Closed Principle.
- **DRY** — arithmetic lives in `Operation`; calculation classes delegate to it.
- **Separation of Concerns** — `operation` (math), `calculation` (data model + factory), `calculator` (UI/REPL).
- **LBYL vs EAFP** — both paradigms demonstrated where each is most appropriate.
- **`# pragma: no cover`** — used on unreachable lines (`pass` in abstract method, `continue` on empty input, `if __name__` guard).
