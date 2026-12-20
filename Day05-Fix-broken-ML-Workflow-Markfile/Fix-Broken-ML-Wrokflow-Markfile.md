# Day 05 - Fix Broken ML Workflow Makefile

## Problem Statement

The xFusionCorp Industries Machine Learning team utilizes a Makefile to streamline essential tasks such as data processing, training, testing, and cleanup. A preliminary Makefile exists at `/root/code/fraud-detection/Makefile`, but the execution of `make all` does not complete successfully. The task is to ensure that the Makefile is aligned with the team's standards and executes without errors.

### Environment Details

- **Makefile Path**: `/root/code/fraud-detection/Makefile`
- **Project**: Fraud Detection ML Pipeline
- **Issue**: Current Makefile fails when running `make all`

### Requirements

The end state must satisfy the following criteria:

- ✅ The Makefile declares **six targets** with specific behavior:
  - **`setup`**: Creates a virtual environment at `mlops-venv/` and installs dependencies from `requirements.txt`
  - **`data`**: Runs `python3 src/data/process_data.py`
  - **`train`**: Runs `python3 src/models/train.py`
  - **`test`**: Runs `pytest tests/`
  - **`clean`**: Recursively removes `__pycache__` directories, removes `.pytest_cache`, and clears `models/` contents
  - **`all`**: Runs `setup`, `data`, `train`, and `test` in that order
- ✅ All six target names are declared as `.PHONY` to prevent confusion with files
- ✅ `make all` completes without error
- ✅ Makefile recipes are indented with **tab characters** (not spaces)

---

## Solution

### Step 1: Inspect Current Makefile and Identify Issues

Navigate to the project directory, run the Makefile to observe failures, and inspect the file structure.

```bash
cd /root/code/fraud-detection/
make all
cat -A Makefile
```

![Identify Issues](Screenshots/Screenshot-1.png)

**Common Issues to Check**:
- Incorrect indentation (spaces instead of tabs)
- Missing `.PHONY` declarations
- Incorrect command syntax
- Missing dependencies between targets

**Note**: `cat -A` displays hidden characters, showing `^I` for tabs and `$` for line endings.

---

### Step 2: Rewrite Makefile with Correct Syntax

Create a properly formatted Makefile with correct tab indentation and all required targets.

```bash
{
  printf '.PHONY: setup data train test clean all\n\n'
  printf 'setup:\n\tpython3 -m venv mlops-venv && mlops-venv/bin/pip install -r requirements.txt\n\n'
  printf 'data:\n\tpython3 src/data/process_data.py\n\n'
  printf 'train:\n\tpython3 src/models/train.py\n\n'
  printf 'test:\n\tpytest tests/\n\n'
  printf 'clean:\n\tfind . -type d -name __pycache__ -exec rm -rf {} +\n\trm -rf .pytest_cache\n\trm -rf models/*\n\n'
  printf 'all: setup data train test\n'
} > Makefile
```

![Update Makefile](Screenshots/Screenshot-2.png)

**Why use `printf`?**
- Ensures proper tab characters (`\t`) are inserted
- Prevents shell from converting tabs to spaces
- Portable across different systems

**Target Breakdown**:
- **`.PHONY`**: Declares targets as non-file targets
- **`setup`**: Creates isolated Python environment and installs dependencies
- **`data`**: Processes raw data for training
- **`train`**: Trains the ML model
- **`test`**: Runs test suite for validation
- **`clean`**: Removes generated artifacts and caches
- **`all`**: Orchestrates the complete ML pipeline

---

### Step 3: Dry Run and Test Clean Target

Perform a dry run to verify the command sequence without executing, then test the clean target.

```bash
make -n all
make clean
```

![Dry Run](Screenshots/Screenshot-3.png)

**Command Breakdown**:
- `make -n all`: Shows what commands would run without executing them
- `make clean`: Tests the cleanup target to ensure it works correctly

**What the clean target does**:
- `find . -type d -name __pycache__ -exec rm -rf {} +`: Removes all Python cache directories
- `rm -rf .pytest_cache`: Removes pytest cache
- `rm -rf models/*`: Clears trained model files

---

### Step 4: Execute Complete ML Pipeline

Run the full pipeline to verify all targets execute successfully in sequence.

```bash
make all
```

![Pipeline Execution - Part 1](Screenshots/Screenshot-4.png)
![Pipeline Execution - Part 2](Screenshots/Screenshot-5.png)

**Expected Execution Order**:
1. **Setup**: Virtual environment created and dependencies installed
2. **Data**: Data processing completes successfully
3. **Train**: Model training completes
4. **Test**: All tests pass

---

## Understanding Makefiles in ML Projects

### Why Use Makefiles for ML?

Makefiles provide several benefits for ML workflows:

- **Reproducibility**: Standardized commands ensure consistent execution
- **Automation**: Chain multiple steps in the correct order
- **Efficiency**: Only rebuild targets when dependencies change
- **Documentation**: Self-documenting workflow commands
- **Team Collaboration**: Everyone uses the same commands

### Critical Makefile Concepts

#### 1. Tab Indentation Requirement

```makefile
# WRONG - will fail
target:
    echo "spaces"

# CORRECT - will work
target:
	echo "tabs"
```

**Why tabs?** Historical Make design decision; recipes must be tab-indented.

#### 2. .PHONY Declaration

```makefile
.PHONY: clean test all
```

Without `.PHONY`, if a file named `clean` exists, `make clean` won't run because Make thinks the target is up-to-date.

#### 3. Target Dependencies

```makefile
all: setup data train test
```

This ensures `setup` runs before `data`, which runs before `train`, etc.

---

## Common Makefile Patterns for ML

### Extended Example

```makefile
.PHONY: setup data train evaluate deploy clean help

PYTHON := mlops-venv/bin/python
PIP := mlops-venv/bin/pip

setup:
	python3 -m venv mlops-venv
	$(PIP) install --upgrade pip
	$(PIP) install -r requirements.txt

data: setup
	$(PYTHON) src/data/process_data.py

train: data
	$(PYTHON) src/models/train.py

evaluate: train
	$(PYTHON) src/models/evaluate.py

deploy: evaluate
	$(PYTHON) src/deploy/deploy_model.py

clean:
	find . -type d -name __pycache__ -exec rm -rf {} +
	rm -rf .pytest_cache mlops-venv models/*

help:
	@echo "Available targets:"
	@echo "  make setup    - Create venv and install dependencies"
	@echo "  make data     - Process raw data"
	@echo "  make train    - Train ML model"
	@echo "  make test     - Run test suite"
	@echo "  make clean    - Remove generated files"
	@echo "  make all      - Run complete pipeline"
```

---

## Best Practices

### ML Pipeline Makefiles

- ✅ **Always declare `.PHONY`** for non-file targets
- ✅ **Use variables** for Python interpreter and common paths
- ✅ **Add dependencies** between targets to enforce order
- ✅ **Include a `help` target** to document available commands
- ✅ **Use `&&` for chained commands** in a single recipe to stop on first error
- ✅ **Add a `test` target** to run validation after training
- ✅ **Document each target** with comments

### Debugging Makefiles

```bash
# Dry run - see commands without executing
make -n target

# Check for tab issues
cat -A Makefile

# Run with debugging output
make -d target

# Print variables
make -p
```

---

## Key Learnings

- Understanding Makefile syntax requirements (tab indentation is mandatory)
- Using `.PHONY` to prevent conflicts with file names
- Structuring ML pipelines with Make targets
- Creating reproducible workflows for data science teams
- Debugging common Makefile errors
- Best practices for ML project automation
- Using `printf` to ensure correct tab characters in scripts
- Chaining ML pipeline steps with target dependencies
