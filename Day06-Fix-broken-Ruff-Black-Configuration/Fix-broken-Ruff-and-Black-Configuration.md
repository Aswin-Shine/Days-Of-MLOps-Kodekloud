# Day 06 - Fix Broken Ruff and Black Configuration

## Problem Statement

The xFusionCorp Industries ML team enforces code quality standards using **Ruff** and **Black** for every pull request. The current project located at `/root/code/fraud-detection/` is failing both tools. The task is to apply the necessary modifications to ensure the code passes the checks for both Ruff and Black.

### Environment Details

- **Project Path**: `/root/code/fraud-detection/`
- **Configuration File**: `pyproject.toml`
- **Source Directory**: `src/`
- **Tools**: Ruff and Black (already installed)

### Requirements

The end state must satisfy the following criteria:

- ✅ Both **Ruff** and **Black** are configured with a line length of **120 characters**
- ✅ Ruff lint rule selection includes: **E** (errors), **F** (pyflakes), **W** (warnings), and **I** (isort/imports)
- ✅ Running `ruff check src/` from the project directory exits with **status 0** (no errors)
- ✅ Running `black --check src/` from the project directory exits with **status 0** (no formatting issues)

---

## Solution

### Step 1: Identify Current Issues

Navigate to the project directory and run both linters to identify what's failing.

```bash
cd /root/code/fraud-detection
ruff check src/
black --check src/
```

![Identify Issues](Screenshots/Screenshot-1.png)

**Common Issues to Look For**:
- Incorrect or missing line-length configuration
- Missing lint rule selections
- Import order violations
- Code formatting inconsistencies
- Unused imports

---

### Step 2: Configure pyproject.toml

Update the `pyproject.toml` file with the correct configuration for both Ruff and Black.

```bash
cat > pyproject.toml << 'TOMLEOF'
[project]
name = "fraud-detection"
version = "0.1.0"

[tool.ruff]
line-length = 120

[tool.ruff.lint]
select = ["E", "F", "W", "I"]

[tool.black]
line-length = 120
TOMLEOF

ruff check src/
black --check src/
```

![Configure Tools](Screenshots/Screenshot-2.png)

**Configuration Breakdown**:

**Ruff Configuration**:
- `line-length = 120`: Sets maximum line length to 120 characters
- `select = ["E", "F", "W", "I"]`: Enables specific lint rules
  - **E**: PEP 8 error codes (e.g., E501 line too long)
  - **F**: Pyflakes checks (unused imports, undefined names)
  - **W**: PEP 8 warning codes
  - **I**: Import sorting rules (isort)

**Black Configuration**:
- `line-length = 120`: Matches Ruff's line length for consistency

---

### Step 3: Auto-Fix Issues

Use the automatic fixing capabilities of both tools to resolve detected issues.

```bash
ruff check --fix src/
black src/
```

![Auto-Fix Issues](Screenshots/Screenshot-3.png)

**What Gets Fixed**:
- **Ruff `--fix`**:
  - Removes unused imports (like `import os` if not used)
  - Fixes import order violations
  - Auto-fixes safe, deterministic issues
  
- **Black**:
  - Reformats code to match style guide
  - Adjusts line lengths
  - Standardizes quotes, spacing, and formatting

---

### Step 4: Verify Compliance

Run both checks again to confirm all issues are resolved.

```bash
ruff check src/
black --check src/
```

![Verify Success](Screenshots/Screenshot-4.png)

**Expected Output**: Both commands should exit with status 0 and no error messages.

---

## Understanding Ruff and Black

### What is Ruff?

**Ruff** is an extremely fast Python linter written in Rust that:
- Replaces multiple tools: Flake8, isort, pydocstyle, pyupgrade, and more
- Runs 10-100x faster than traditional Python linters
- Provides automatic fixes for many rule violations
- Fully compatible with Flake8 plugin ecosystem

### What is Black?

**Black** is "The Uncompromising Code Formatter" that:
- Automatically formats Python code to a consistent style
- Removes style debates from code reviews
- Ensures uniform formatting across the entire codebase
- Minimal configuration by design

### Why Use Both?

| Tool | Purpose | Focus |
|------|---------|-------|
| **Ruff** | Linting | Code quality, bugs, imports, complexity |
| **Black** | Formatting | Visual consistency, style |

They complement each other:
- **Black** handles formatting (how code looks)
- **Ruff** handles linting (code quality and correctness)

---

## Common Ruff Rule Categories

### Selected Rules Explained

```toml
select = ["E", "F", "W", "I"]
```

- **E (Error codes)**: PEP 8 violations
  - E501: Line too long
  - E711: Comparison to None should be `if cond is None:`
  - E712: Comparison to True should be `if cond is True:`

- **F (Pyflakes)**: Logical errors
  - F401: Unused import
  - F841: Unused variable
  - F821: Undefined name

- **W (Warning codes)**: PEP 8 warnings
  - W291: Trailing whitespace
  - W292: No newline at end of file

- **I (isort)**: Import organization
  - I001: Import block is unsorted
  - I002: Missing required import

### Additional Useful Rule Categories

```toml
# Common extended configuration
select = [
    "E",    # pycodestyle errors
    "F",    # Pyflakes
    "W",    # pycodestyle warnings
    "I",    # isort
    "N",    # pep8-naming
    "UP",   # pyupgrade
    "B",    # flake8-bugbear
    "C4",   # flake8-comprehensions
]
```

---

## Best Practices

### Code Quality Setup for ML Projects

#### 1. Consistent Configuration

Always align line-length settings across all tools:

```toml
[tool.ruff]
line-length = 120

[tool.black]
line-length = 120

[tool.isort]
line_length = 120
```

#### 2. Pre-commit Integration

Add to `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/psf/black
    rev: 24.1.0
    hooks:
      - id: black
        language_version: python3.11

  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.1.9
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format
```

#### 3. CI/CD Pipeline Checks

```yaml
# GitHub Actions example
- name: Lint with Ruff
  run: ruff check src/

- name: Check formatting with Black
  run: black --check src/
```

#### 4. VS Code Integration

```json
{
  "python.linting.enabled": true,
  "ruff.enable": true,
  "editor.formatOnSave": true,
  "python.formatting.provider": "black"
}
```

---

## Workflow for Code Quality

### Development Cycle

```bash
# 1. Write code
vim src/models/train.py

# 2. Format with Black
black src/

# 3. Lint with Ruff and auto-fix
ruff check --fix src/

# 4. Verify both pass
ruff check src/ && black --check src/

# 5. Commit
git add .
git commit -m "Add training pipeline"
```

### Team Standards

- ✅ **Configure once**: Use `pyproject.toml` for all Python tools
- ✅ **Run before commit**: Integrate with pre-commit hooks
- ✅ **Fail fast in CI**: Block merges if checks fail
- ✅ **Auto-fix when possible**: Use `ruff --fix` and `black` before manual fixes
- ✅ **Document exceptions**: Use `# noqa` comments sparingly with justification

---

## Troubleshooting

### Common Issues

**Issue**: Ruff and Black conflict on formatting
```bash
# Solution: Ensure line-length matches
[tool.ruff]
line-length = 120

[tool.black]
line-length = 120
```

**Issue**: Import order keeps failing
```bash
# Fix automatically with Ruff
ruff check --fix --select I src/
```

**Issue**: Line too long errors
```bash
# Option 1: Reformat with Black
black src/

# Option 2: Increase line-length (if justified)
[tool.ruff]
line-length = 120
```

**Issue**: Unused imports
```bash
# Auto-remove with Ruff
ruff check --fix --select F401 src/
```

---

## Key Learnings

- Understanding the difference between linting (Ruff) and formatting (Black)
- Configuring Python tools in `pyproject.toml`
- Using Ruff's rule selection system (E, F, W, I categories)
- Auto-fixing code quality issues with `--fix` flags
- Maintaining consistent line-length across tools
- Setting up automated code quality checks for ML projects
- Integrating linters and formatters into development workflow
- Best practices for team code quality standards