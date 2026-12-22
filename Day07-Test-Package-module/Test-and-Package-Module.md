# Day 07 - Test and Package Python Module

## Problem Statement

The xFusionCorp Industries deployment team requires the fraud-detection module to be validated through unit tests and packaged as an installable Python distribution. The module's source code and a draft `pyproject.toml` file can be found at `/root/code/fraud-detection/`. The task is to create unit tests for the module, rectify the packaging configuration, and build a compliant wheel.

### Environment Details

- **Project Path**: `/root/code/fraud-detection/`
- **Module Source**: `src/fraud_detection/`
- **Function**: `predict()` - flags transactions as fraud when amount (first feature) exceeds 100
- **Tools**: `pytest` and `build` (already installed)
- **Python Version**: Use `python3`

### Requirements

The end state must satisfy the following criteria:

#### Unit Tests
- ✅ `tests/test_predict.py` contains at least **two tests**:
  - One fraudulent row (amount > 100, expect 1)
  - One legitimate row (amount ≤ 100, expect 0)
- ✅ Tests import `predict` from `fraud_detection` and assert on its output
- ✅ `pytest` run from project directory passes

#### Packaging Configuration
- ✅ Corrected `pyproject.toml` satisfies all of the following:
  - `[build-system]` section with:
    - `requires = ["setuptools>=61.0", "wheel"]`
    - `build-backend = "setuptools.build_meta"`
  - `name` is `fraud_detection`
  - `version` is `0.1.0`
  - `requires-python` is `>=3.10`
  - `dependencies` is `["scikit-learn", "pandas", "numpy"]`
  - `[tool.pytest.ini_options]` with `pythonpath = ["src"]` (allows pytest to import from src/)

#### Built Artifact
- ✅ Building the package produces a wheel named `fraud_detection-0.1.0-*.whl` under `dist/`

---

## Solution

### Step 1: Inspect Existing Code and Configuration

Navigate to the project directory and examine the module source code and current packaging configuration.

```bash
cd /root/code/fraud-detection/
cat src/fraud_detection/predict.py
cat pyproject.toml
```

![Inspect Code](Screenshots/Screenshot-1.png)

**What to Check**:
- The `predict()` function logic (should not need modification)
- Current `pyproject.toml` structure and what's missing
- Project layout (src-layout pattern)

---

### Step 2: Create Proper pyproject.toml

Replace the draft configuration with a complete, standards-compliant `pyproject.toml`.

```bash
cat > pyproject.toml << 'TOMLEOF'
[build-system]
requires = ["setuptools>=61.0", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "fraud_detection"
version = "0.1.0"
description = "Fraud detection model for xFusionCorp Industries"
requires-python = ">=3.10"
dependencies = [
    "scikit-learn",
    "pandas",
    "numpy",
]

[tool.setuptools.packages.find]
where = ["src"]

[tool.pytest.ini_options]
pythonpath = ["src"]
TOMLEOF
```

![Update Configuration](Screenshots/Screenshot-2.png)

**Configuration Breakdown**:

**`[build-system]`**: Defines how to build the package
- `requires`: Build dependencies (setuptools and wheel)
- `build-backend`: Build backend to use (setuptools)

**`[project]`**: Package metadata following PEP 621
- `name`: Package name (use underscores, not hyphens)
- `version`: Semantic version number
- `requires-python`: Minimum Python version required
- `dependencies`: Runtime dependencies

**`[tool.setuptools.packages.find]`**: Package discovery
- `where = ["src"]`: Tell setuptools to find packages in src/ directory

**`[tool.pytest.ini_options]`**: Pytest configuration
- `pythonpath = ["src"]`: Add src/ to Python path so pytest can import the module

---

### Step 3: Create Unit Tests

Write unit tests that validate the fraud detection logic with boundary conditions.

```bash
cat > tests/test_predict.py << 'PYEOF'
from fraud_detection import predict


def test_flags_high_amount():
    """Test that amounts over 100 are flagged as fraud."""
    assert predict([[150.0]]) == [1]


def test_passes_low_amount():
    """Test that amounts at or below 100 are not flagged."""
    assert predict([[50.0]]) == [0]
PYEOF

python3 -m pytest tests/ -q
```

![Create and Run Tests](Screenshots/Screenshot-3.png)
![Test Results](Screenshots/Screenshot-4.png)

**Test Strategy**:
- **`test_flags_high_amount()`**: Tests the positive case (fraud detected)
  - Input: Transaction amount = 150.0 (> 100)
  - Expected: 1 (fraud flag)
  
- **`test_passes_low_amount()`**: Tests the negative case (legitimate transaction)
  - Input: Transaction amount = 50.0 (≤ 100)
  - Expected: 0 (no fraud)

**Why These Tests Matter**:
- Cover both sides of the threshold boundary (100)
- Validate the core business logic
- Ensure the function returns expected data types
- Provide confidence for deployment

---

### Step 4: Build the Distribution Package

Use Python's `build` module to create wheel and source distributions.

```bash
python3 -m build
```

**Build Process**:
1. Reads `pyproject.toml` for build configuration
2. Discovers packages in `src/fraud_detection/`
3. Creates both `.whl` (wheel) and `.tar.gz` (source) distributions
4. Outputs to `dist/` directory

---

### Step 5: Verify the Build Artifacts

Confirm that the wheel file was created with the correct naming convention.

```bash
ls dist/
```

![Verify Build](Screenshots/Screenshot-5.png)

**Expected Output**:
- `fraud_detection-0.1.0-py3-none-any.whl` - Universal Python wheel
- `fraud_detection-0.1.0.tar.gz` - Source distribution

**Wheel Naming Convention**:
- `fraud_detection` - Package name
- `0.1.0` - Version
- `py3` - Python 3 compatible
- `none` - No specific ABI
- `any` - Works on any platform

---

## Understanding Python Packaging

### Modern Python Packaging (PEP 517/518/621)

The Python packaging ecosystem has evolved significantly:

| Standard | Purpose |
|----------|---------|
| **PEP 517** | Build system interface |
| **PEP 518** | `pyproject.toml` as build configuration |
| **PEP 621** | Project metadata in `pyproject.toml` |

### Src-Layout Pattern

```
fraud-detection/
├── src/
│   └── fraud_detection/      # Package code here
│       ├── __init__.py
│       └── predict.py
├── tests/
│   └── test_predict.py
├── pyproject.toml            # Modern configuration
└── dist/                      # Built artifacts
```

**Benefits**:
- ✅ Prevents accidental imports from local directory
- ✅ Forces proper installation before testing
- ✅ Cleaner separation of source and tests
- ✅ Industry best practice

### Build Backends

```toml
[build-system]
requires = ["setuptools>=61.0", "wheel"]
build-backend = "setuptools.build_meta"
```

**Common Build Backends**:
- **setuptools**: Traditional, most common
- **flit**: Simpler, for pure Python packages
- **poetry**: Includes dependency management
- **hatchling**: Modern, fast alternative

---

## Unit Testing Best Practices

### Writing Effective Tests

```python
# Good: Clear test names and documentation
def test_flags_high_amount():
    """Test that amounts over 100 are flagged as fraud."""
    assert predict([[150.0]]) == [1]

# Better: Multiple edge cases
def test_boundary_conditions():
    """Test values at the threshold boundary."""
    assert predict([[100.0]]) == [0]   # At threshold
    assert predict([[100.1]]) == [1]   # Just over
    assert predict([[99.9]]) == [0]    # Just under
```

### Test Organization

```python
import pytest
from fraud_detection import predict


class TestFraudDetection:
    """Test suite for fraud detection module."""
    
    def test_single_fraud_transaction(self):
        """Single high-value transaction flagged."""
        assert predict([[500.0]]) == [1]
    
    def test_single_legitimate_transaction(self):
        """Single low-value transaction passes."""
        assert predict([[25.0]]) == [0]
    
    @pytest.mark.parametrize("amount,expected", [
        (0.0, 0),
        (50.0, 0),
        (100.0, 0),
        (100.1, 1),
        (1000.0, 1),
    ])
    def test_various_amounts(self, amount, expected):
        """Parametrized test for multiple amounts."""
        assert predict([[amount]]) == [expected]
```

---

## Distribution and Installation

### Installing the Built Package

```bash
# Install from wheel
pip install dist/fraud_detection-0.1.0-py3-none-any.whl

# Or install in editable mode for development
pip install -e .
```

### Using the Package

```python
# After installation
from fraud_detection import predict

# Single transaction
result = predict([[150.0]])
print(result)  # [1]

# Multiple transactions
transactions = [[50.0], [150.0], [75.0]]
results = predict(transactions)
print(results)  # [0, 1, 0]
```

### Publishing to PyPI

```bash
# Install twine
pip install twine

# Upload to Test PyPI (for testing)
python3 -m twine upload --repository testpypi dist/*

# Upload to PyPI (production)
python3 -m twine upload dist/*
```

---

## CI/CD Integration

### GitHub Actions Example

```yaml
name: Test and Build

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'
      
      - name: Install dependencies
        run: |
          pip install pytest build
          pip install -e .
      
      - name: Run tests
        run: pytest tests/ -v
      
      - name: Build package
        run: python3 -m build
      
      - name: Upload artifacts
        uses: actions/upload-artifact@v3
        with:
          name: dist
          path: dist/
```

---

## Best Practices

### Package Development Workflow

- ✅ **Use src-layout**: Prevents import issues
- ✅ **Write tests first**: Test-driven development
- ✅ **Pin build dependencies**: Ensure reproducible builds
- ✅ **Use semantic versioning**: Clear version progression
- ✅ **Document requirements**: Clear Python version and dependencies
- ✅ **Test before building**: Ensure tests pass before distribution
- ✅ **Use virtual environments**: Isolate development dependencies

### Testing Strategy

- ✅ **Boundary testing**: Test edge cases at thresholds
- ✅ **Positive and negative cases**: Both expected outcomes
- ✅ **Fast tests**: Unit tests should run quickly
- ✅ **Independent tests**: Each test should be self-contained
- ✅ **Clear assertions**: One logical assertion per test
- ✅ **Descriptive names**: Test names explain what they validate

---

## Key Learnings

- Understanding modern Python packaging with `pyproject.toml` (PEP 517/518/621)
- Implementing src-layout pattern for clean package structure
- Writing effective unit tests with pytest
- Configuring pytest to work with src-layout projects
- Building wheel distributions with the `build` module
- Understanding wheel naming conventions
- Setting up proper build systems with setuptools
- Declaring project metadata and dependencies
- Testing boundary conditions in ML models
- Best practices for distributable Python packages