# Day 08 - Fix Broken Pre-Commit Configuration

## Problem Statement

The xFusionCorp Industries ML team promotes code quality for every commit by utilizing **pre-commit**. A draft `.pre-commit-config.yaml` file is located in the git repository at `/root/code/fraud-detection/`. However, this configuration does not align with the team's standards, resulting in a failure when executing `pre-commit run --all-files`. The task is to revise the configuration to ensure compliance with the team's requirements.

### Environment Details

- **Repository Path**: `/root/code/fraud-detection/`
- **Configuration File**: `.pre-commit-config.yaml`
- **Tracked Files**: `process.py` already in version control
- **Tool**: `pre-commit` (installed system-wide)

### Requirements

The end state must satisfy the following criteria:

#### Hook Configuration
- ✅ Configuration declares **five hooks** that execute with `pre-commit run --all-files`:
  
  **From `pre-commit/pre-commit-hooks`** (pinned to current release):
  - `trailing-whitespace` - Removes trailing whitespace
  - `end-of-file-fixer` - Ensures files end with newline
  - `check-yaml` - Validates YAML syntax
  
  **From `astral-sh/ruff-pre-commit`** (pinned to current release):
  - `ruff` (or `ruff-check`) - Fast Python linter
  
  **From `psf/black-pre-commit-mirror`** (pinned to current release):
  - `black` - Code formatter

- ✅ Every repository entry includes a `rev:` field with version pin
- ✅ Hooks are registered with Git
- ✅ Hooks run cleanly against tracked files

> **Tip**: `pre-commit autoupdate` queries each referenced repository and rewrites the `rev:` pins to the latest released tag. This is the standard way to discover current versions without manual lookup.

---

## Solution

### Step 1: Install Git Hook and Identify Issues

Navigate to the repository, install the pre-commit Git hook, and run all hooks to see current failures.

```bash
cd /root/code/fraud-detection
pre-commit install
pre-commit run --all-files
```

![Identify Issues](Screenshots/Screenshot-1.png)

**What `pre-commit install` does**:
- Creates `.git/hooks/pre-commit` script
- Automatically runs configured hooks before each commit
- Can be bypassed with `git commit --no-verify` (not recommended)

**Common Issues to Check**:
- Missing or outdated `rev:` fields
- Incorrect repository URLs
- Missing hook IDs
- Syntax errors in YAML

---

### Step 2: Create Proper Configuration File

Replace the broken configuration with a properly structured `.pre-commit-config.yaml`.

```bash
cat > .pre-commit-config.yaml << 'YMLEOF'
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v2.3.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml

  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.1.0
    hooks:
      - id: ruff

  - repo: https://github.com/psf/black-pre-commit-mirror
    rev: v0.1.0
    hooks:
      - id: black
YMLEOF
```

![Fix Configuration](Screenshots/Screenshot-2.png)

**Configuration Breakdown**:

**Repository 1: `pre-commit/pre-commit-hooks`**
- General-purpose hooks for common issues
- `trailing-whitespace`: Removes trailing spaces (improves diff cleanliness)
- `end-of-file-fixer`: Ensures newline at EOF (POSIX standard)
- `check-yaml`: Validates YAML syntax before commit

**Repository 2: `astral-sh/ruff-pre-commit`**
- Fast Python linter (10-100x faster than alternatives)
- Checks for code quality issues
- Can auto-fix many problems

**Repository 3: `psf/black-pre-commit-mirror`**
- Opinionated code formatter
- Ensures consistent style across team
- Mirror repo optimized for pre-commit

---

### Step 3: Update to Latest Versions

Use `pre-commit autoupdate` to automatically fetch and pin the latest stable versions.

```bash
pre-commit autoupdate
```

![Update Versions](Screenshots/Screenshot-3.png)

**What This Command Does**:
- Queries each repository for latest release tag
- Updates `rev:` fields in `.pre-commit-config.yaml`
- Ensures you're using stable, tested versions
- Recommended to run periodically (monthly or quarterly)

**Example Update**:
```yaml
# Before
rev: v0.1.0

# After autoupdate
rev: v0.6.9
```

---

### Step 4: Run Hooks Against All Files

Execute the hooks against all tracked files. The first run may fail and auto-fix issues.

```bash
# First run - may fail but will auto-fix issues
pre-commit run --all-files

# Second run - should pass cleanly
pre-commit run --all-files
```

![First Run](Screenshots/Screenshot-4.png)
![Second Run](Screenshots/Screenshot-5.png)

**Why Two Runs?**

**First Run**:
- Detects issues in existing files
- Auto-fixes what it can (trailing whitespace, formatting)
- May fail because changes were made
- Files are modified but not committed

**Second Run**:
- Verifies the auto-fixes resolved all issues
- Should pass cleanly if configuration is correct
- Confirms hooks are working properly

**What Gets Fixed Automatically**:
- Trailing whitespace removed
- Missing newlines added at end of files
- Code formatted by Black
- Import order corrected by Ruff

---

### Step 5: Verify Configuration and Installation

Validate the configuration syntax and confirm hooks are properly installed in Git.

```bash
pre-commit validate-config
ls -l .git/hooks/pre-commit
```

![Verify Configuration](Screenshots/Screenshot-6.png)

**Verification Steps**:

**`pre-commit validate-config`**:
- Checks YAML syntax
- Validates repository URLs
- Ensures hook IDs exist
- Confirms `rev:` fields are present

**`ls -l .git/hooks/pre-commit`**:
- Confirms hook script exists
- Shows it's executable
- Proves Git integration is active

---

## Understanding Pre-Commit Hooks

### What Are Pre-Commit Hooks?

Pre-commit hooks are automated checks that run **before** a Git commit is finalized:

```
Developer runs: git commit
        ↓
Pre-commit hooks execute
        ↓
   All checks pass?
    ↙         ↘
  Yes          No
   ↓            ↓
Commit    Commit blocked
succeeds   (fix issues)
```

### Benefits for ML Teams

| Benefit | Description |
|---------|-------------|
| **Consistency** | Enforces team standards automatically |
| **Early Detection** | Catches issues before code review |
| **Time Savings** | Automated fixes reduce manual work |
| **Quality Gates** | Prevents low-quality code from entering repo |
| **Learning Tool** | Teaches best practices through feedback |

### Hook Execution Order

Pre-commit runs hooks in the order declared in the config:

1. **trailing-whitespace**: Clean up formatting
2. **end-of-file-fixer**: POSIX compliance
3. **check-yaml**: Validate configs
4. **ruff**: Lint for code quality
5. **black**: Format code style

---

## Common Pre-Commit Hooks for ML Projects

### Extended Configuration Example

```yaml
repos:
  # Basic checks
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files
        args: ['--maxkb=1000']
      - id: check-json
      - id: check-merge-conflict
      - id: detect-private-key

  # Python linting
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.1.9
    hooks:
      - id: ruff
        args: [--fix, --exit-non-zero-on-fix]

  # Python formatting
  - repo: https://github.com/psf/black-pre-commit-mirror
    rev: 24.1.0
    hooks:
      - id: black
        language_version: python3.11

  # Type checking
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.8.0
    hooks:
      - id: mypy
        additional_dependencies: [types-all]

  # Security checks
  - repo: https://github.com/PyCQA/bandit
    rev: 1.7.6
    hooks:
      - id: bandit
        args: [-c, pyproject.toml]

  # Notebook checks
  - repo: https://github.com/nbQA-dev/nbQA
    rev: 1.7.1
    hooks:
      - id: nbqa-black
      - id: nbqa-ruff
```

---

## Best Practices

### Pre-Commit Configuration

- ✅ **Keep hooks fast**: Slow hooks frustrate developers
- ✅ **Update regularly**: Run `pre-commit autoupdate` monthly
- ✅ **Pin versions**: Use `rev:` for reproducibility
- ✅ **Order matters**: Put quick checks first
- ✅ **Document exceptions**: Explain why hooks are skipped
- ✅ **Test on CI**: Run `pre-commit run --all-files` in CI pipeline

### Team Adoption

- ✅ **Install in onboarding**: Add to setup documentation
- ✅ **Share config**: Keep `.pre-commit-config.yaml` in repo
- ✅ **Allow bypass**: For emergencies, use `--no-verify`
- ✅ **Fix failures fast**: Don't let broken hooks linger
- ✅ **Educate team**: Explain why each hook exists

### ML-Specific Considerations

```yaml
# Don't check large files
- id: check-added-large-files
  args: ['--maxkb=1000']
  exclude: ^data/

# Skip notebooks in some checks
- id: black
  exclude: ^notebooks/experimental/

# Validate data schemas
- repo: local
  hooks:
    - id: validate-schema
      name: Validate data schemas
      entry: python scripts/validate_schema.py
      language: system
      pass_filenames: false
```

---

## Troubleshooting

### Common Issues and Solutions

**Issue**: Hook fails with "command not found"
```bash
# Solution: Ensure pre-commit is installed
pip install pre-commit
pre-commit install
```

**Issue**: Hooks take too long
```bash
# Solution: Run only on changed files (default behavior)
git commit  # Only checks staged files

# Or skip for emergency commits
git commit --no-verify
```

**Issue**: Version conflicts
```bash
# Solution: Update to latest compatible versions
pre-commit autoupdate
pre-commit clean  # Clear cached environments
```

**Issue**: Hook passes locally but fails in CI
```bash
# Solution: Ensure same Python version
# .pre-commit-config.yaml
default_language_version:
  python: python3.11
```

**Issue**: Want to run specific hook only
```bash
# Run only black
pre-commit run black --all-files

# Run only on specific file
pre-commit run --files src/model.py
```

---

## CI/CD Integration

### GitHub Actions Example

```yaml
name: Pre-commit

on: [push, pull_request]

jobs:
  pre-commit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      
      - name: Install pre-commit
        run: pip install pre-commit
      
      - name: Cache pre-commit environments
        uses: actions/cache@v3
        with:
          path: ~/.cache/pre-commit
          key: pre-commit-${{ hashFiles('.pre-commit-config.yaml') }}
      
      - name: Run pre-commit
        run: pre-commit run --all-files --show-diff-on-failure
```

---

## Key Learnings

- Understanding pre-commit hooks and their role in code quality
- Configuring `.pre-commit-config.yaml` with multiple repositories
- Using `pre-commit autoupdate` to maintain current versions
- Installing and registering hooks with Git
- Understanding why hooks may need multiple runs (auto-fixing)
- Validating configuration syntax and Git integration
- Selecting appropriate hooks for ML projects
- Best practices for team adoption and CI/CD integration
- Troubleshooting common pre-commit issues
- Balancing automation with developer experience