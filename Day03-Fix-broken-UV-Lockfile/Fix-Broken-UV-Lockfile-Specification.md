# Day 03 - Fix Broken UV Lockfile Specification

## Problem Statement

The xFusionCorp Industries ML team utilizes `uv` and lockfiles to maintain consistent Python dependencies across different machines. A teammate has submitted a `requirements.in` specification that does not adhere to the team's standards. The task is to correct the specification and compile it into a pinned lockfile.

### Environment Details

- **Dependency Specification**: `/root/code/fraud-detection/requirements.in`
- **Tool**: `uv` (already installed)
- **Project**: Fraud Detection ML application

### Requirements

The end state must satisfy the following criteria:

- ✅ The corrected `requirements.in` lists exactly **four top-level packages**:
  - `scikit-learn`
  - `mlflow`
  - `pandas`
  - `numpy`
- ✅ Version constraints must be satisfiable against PyPI (bare package names are acceptable)
- ✅ A pinned lockfile `requirements.txt` is compiled from the corrected specification
- ✅ Each of the four top-level packages is pinned to an exact version using `==`
- ✅ Transitive dependencies resolved by `uv` are included in the lockfile

---

## Solution

### Step 1: Inspect the Existing Requirements File

First, examine the current `requirements.in` file to understand what needs to be corrected.

```bash
cat /root/code/fraud-detection/requirements.in
```

![Current Requirements](Screenshots/Screenshot-1.png)

---

### Step 2: Update Requirements to Team Standards

Replace the non-standard specification with the correct format listing only the four required top-level packages.

```bash
cat << 'EOF' > /root/code/fraud-detection/requirements.in
scikit-learn
mlflow
pandas
numpy
EOF
```

![Updated Requirements](Screenshots/Screenshot-2.png)

**Why this format?**
- Bare package names allow `uv` to resolve the latest compatible versions
- Simple, clean specification following team standards
- `uv` will pin exact versions during compilation

---

### Step 3: Compile Lockfile with UV

Use `uv` to compile the high-level specification into a pinned lockfile with exact versions and all transitive dependencies.

```bash
uv pip compile /root/code/fraud-detection/requirements.in \
  -o /root/code/fraud-detection/requirements.txt
```

![Lockfile Compilation](Screenshots/Screenshot-3.png)

**Command Breakdown**:
- `uv pip compile`: Resolves and pins all dependencies
- `-o`: Specifies the output file path for the lockfile
- Generates exact version pins (`==`) for reproducible installations

---

### Step 4: Verify Exact Version Pins

Confirm that all four top-level packages are pinned with exact versions in the generated lockfile.

```bash
grep -E '^(scikit-learn|mlflow|pandas|numpy)==' /root/code/fraud-detection/requirements.txt
```

![Verification](Screenshots/Screenshot-4.png)

**Expected Output**: Each package should appear with an exact version constraint (e.g., `numpy==1.26.4`)

---

## Understanding UV and Lockfiles

### What is UV?

`uv` is an extremely fast Python package installer and resolver written in Rust. It provides:
- Lightning-fast dependency resolution
- Reproducible builds through lockfiles
- Drop-in replacement for `pip` and `pip-tools`

### Lockfile Benefits

- **Consistency**: Same dependencies across development, staging, and production
- **Reproducibility**: Exact versions ensure predictable behavior
- **Security**: Easier to audit and track dependencies
- **Collaboration**: Team members work with identical environments

---

## Key Learnings

- Understanding the difference between high-level specifications (`requirements.in`) and pinned lockfiles (`requirements.txt`)
- Using `uv` for fast and reliable dependency resolution
- Maintaining team standards for dependency management
- Verifying lockfile integrity with grep patterns
- Best practices for reproducible Python environments