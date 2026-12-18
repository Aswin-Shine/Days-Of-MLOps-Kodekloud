# Day 04 - Add .gitignore and Clean Up Repository

## Problem Statement

The xFusionCorp Industries fraud-detection repository was committed without a `.gitignore` file. As a result, Python caches, a trained model file, a virtual environment, notebook checkpoints, and a local secrets file have all been included in version control. The task is to create a proper `.gitignore` file and appropriately stop tracking the artifacts that should not be included in Git.

### Environment Details

- **Repository Path**: `/root/code/fraud-detection/`
- **Issue**: Standard Python/ML artifacts were committed before any `.gitignore` existed
- **Challenge**: A `.gitignore` never untracks files Git already tracks—manual cleanup is required

### Requirements

The end state must satisfy the following criteria:

- ✅ A `.gitignore` at the repository root excludes standard Python/ML artifacts:
  - Python bytecode caches: `__pycache__/` and `*.pyc`
  - Virtual environments: `venv/`
  - Jupyter checkpoints: `.ipynb_checkpoints/`
  - Trained model files: `*.pkl`
  - Local environment files: `.env`
- ✅ Artifacts are removed from Git's index (while remaining on disk)
- ✅ The cleanup is committed
- ✅ Project sources remain tracked:
  - Everything under `src/fraud_detection/`
  - `README.md`
  - `requirements.txt`

---

## Solution

### Step 1: Navigate to Repository and Create .gitignore

Navigate to the repository directory and create a comprehensive `.gitignore` file that follows Python and ML best practices.

```bash
cd /root/code/fraud-detection

cat << 'EOF' > .gitignore
# Python bytecode caches
__pycache__/
*.pyc

# Virtual environments
venv/

# Jupyter checkpoints
.ipynb_checkpoints/

# Trained model files
*.pkl

# Local environment files
.env
EOF
```

![Create .gitignore](Screenshots/Screenshot-1.png)

**Why these patterns?**
- **`__pycache__/` & `*.pyc`**: Compiled Python bytecode (automatically regenerated)
- **`venv/`**: Virtual environment dependencies (should be recreated from requirements)
- **`.ipynb_checkpoints/`**: Jupyter auto-save files (not needed in version control)
- **`*.pkl`**: Trained models (large binary files, should be stored separately)
- **`.env`**: Local secrets and configuration (security risk if committed)

---

### Step 2: Inspect Currently Tracked Files

Check the Git status and identify which ignored files are currently being tracked.

```bash
git status
git ls-files | grep -E '(__pycache__|\.pyc$|(^|/)venv/|\.ipynb_checkpoints/|\.pkl$|(^|/)\.env$)' || true
```

![Check Git Status](Screenshots/Screenshot-2.png)

**Command Breakdown**:
- `git ls-files`: Lists all files currently tracked by Git
- `grep -E`: Uses extended regex to filter for unwanted artifacts
- `|| true`: Ensures the command doesn't fail if no matches are found

---

### Step 3: Untrack Artifacts and Commit Changes

Remove the unwanted artifacts from Git's index while keeping them on disk, then stage and commit the cleanup.

```bash
git rm -r --cached --ignore-unmatch __pycache__/ '*.pyc' venv/ .ipynb_checkpoints/ '*.pkl' .env
git add .gitignore
git commit -m "Add .gitignore and untrack Python/ML artifacts"
```

![Untrack and Commit](Screenshots/Screenshot-3.png)

**Command Breakdown**:
- `git rm -r --cached`: Removes files from Git index but keeps them on disk
- `--ignore-unmatch`: Prevents errors if some patterns don't match any files
- `git add .gitignore`: Stages the new `.gitignore` file
- Quotes around wildcards prevent shell expansion

---

### Step 4: Verify Repository Cleanup

Confirm that no unwanted artifacts remain in Git's tracking index.

```bash
git ls-files -z | grep -zE '(__pycache__|\.pyc$|\.ipynb_checkpoints/|\.pkl$|(^|/)\.env$)' | xargs -0 -r git rm --cached -r
```

![Verify Cleanup](Screenshots/Screenshot-4.png)

**Expected Result**: No output means all unwanted artifacts have been successfully untracked.

**Command Breakdown**:
- `-z` flag: Uses null-terminated strings for safe handling of special characters
- `xargs -0 -r`: Processes null-terminated input, only runs if input exists

---

## Understanding Git Ignore Behavior

### Important Concepts

1. **`.gitignore` only affects untracked files**
   - Files already committed remain tracked even after adding them to `.gitignore`
   - You must explicitly untrack them with `git rm --cached`

2. **`--cached` flag preserves local files**
   - Removes files from Git's tracking without deleting them from disk
   - Essential for keeping working files like `venv/` or trained models

3. **Why these files don't belong in Git**
   - **Bytecode**: Automatically generated, platform-specific
   - **Virtual environments**: Large, machine-specific, recreatable from requirements
   - **Checkpoints**: Temporary Jupyter files
   - **Models**: Large binary files better suited for model registries or artifact stores
   - **`.env` files**: May contain secrets, API keys, or passwords

---

## Best Practices

### Git Hygiene for ML Projects

- ✅ **Always create `.gitignore` before first commit**
- ✅ **Use standard templates** for Python/ML projects
- ✅ **Never commit secrets** or credentials
- ✅ **Store large models** in dedicated artifact storage (MLflow, DVC, S3)
- ✅ **Document environment setup** in README with requirements files
- ✅ **Use `.env.example`** to show required environment variables without exposing values

### Additional Patterns to Consider

```gitignore
# Data files
*.csv
*.h5
data/

# IDE settings
.vscode/
.idea/
*.swp

# OS files
.DS_Store
Thumbs.db

# MLflow
mlruns/
```

---

## Key Learnings

- Understanding the difference between ignoring and untracking files in Git
- Creating comprehensive `.gitignore` patterns for Python/ML projects
- Using `git rm --cached` to clean up repositories without losing work
- Security implications of committing environment files and secrets
- Best practices for ML artifact management
- Git hygiene patterns for data science teams