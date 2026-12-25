# Day 09 - Fix Broken Cookiecutter Template

## Problem Statement

The xFusionCorp Industries Machine Learning platform team maintains a **Cookiecutter** template from which new ML projects are generated. A draft template is available at `/root/code/mlops-template/`, but it currently does not render properly. The task is to correct the template and use it to generate a new project.

### Environment Details

- **Template Path**: `/root/code/mlops-template/`
- **Tool**: `cookiecutter` (installed system-wide)
- **Test Generation**: Create project at `/root/code/churn-model/`

### Requirements

The end state must satisfy every one of the following criteria:

#### Cookiecutter Configuration
- ✅ `cookiecutter.json` declares **four variables**:
  - `project_name` (default: `my-ml-project`)
  - `author` (default: `xFusionCorp`)
  - `python_version` (default: `3.11`)
  - `ml_framework` with choices: `sklearn`, `pytorch`, `tensorflow`

#### Generated requirements.txt Logic
- ✅ Contains **`scikit-learn`** when `ml_framework` is `sklearn`
- ✅ Contains **`torch`** when `ml_framework` is `pytorch`
- ✅ Contains **`tensorflow`** when `ml_framework` is `tensorflow`
- ✅ Lists **only the package** that matches the selected framework (not all three)

#### Generated README.md Content
- ✅ Must reference both **`project_name`** and **`author`** from cookiecutter variables

#### Template Directory Structure
- ✅ `{{cookiecutter.project_name}}/` must contain:
  - **Files**: `README.md` and `requirements.txt`
  - **Directories**: `data/`, `models/`, `src/`, and `tests/`

#### Verification Test
- ✅ Project generated at `/root/code/churn-model/` with:
  - `project_name=churn-model`
  - `ml_framework=sklearn`
  - Contains `requirements.txt` listing `scikit-learn`
  - Contains `README.md` mentioning `xFusionCorp`

---

## Solution

### Step 1: Test Current Template to Identify Issues

Run the cookiecutter template with test parameters to see how it currently fails.

```bash
cookiecutter /root/code/mlops-template/ -o /root/code/ --no-input project_name=churn-model ml_framework=sklearn
```

![Identify Issues](Screenshots/Screenshot-1.png)

**Command Breakdown**:
- `/root/code/mlops-template/`: Path to template
- `-o /root/code/`: Output directory for generated project
- `--no-input`: Use defaults and provided values without prompting
- `project_name=churn-model`: Override default project name
- `ml_framework=sklearn`: Select sklearn framework

**Common Issues to Check**:
- Missing or malformed `cookiecutter.json`
- Syntax errors in Jinja2 templates
- Missing template variables
- Incorrect conditional logic

---

### Step 2: Fix cookiecutter.json Configuration

Create a properly structured configuration file with all required variables and choices.

```bash
cat > /root/code/mlops-template/cookiecutter.json << 'EOF'
{
    "project_name": "my-ml-project",
    "author": "xFusionCorp",
    "python_version": "3.11",
    "ml_framework": ["sklearn", "pytorch", "tensorflow"]
}
EOF
```

![Fix Configuration](Screenshots/Screenshot-2.png)

**Configuration Breakdown**:

**String Variables**:
- `project_name`: Default project name (can be overridden)
- `author`: Default author name
- `python_version`: Target Python version

**Choice Variable**:
- `ml_framework`: Array of choices (first is default)
  - User can select one of: `sklearn`, `pytorch`, or `tensorflow`
  - First item (`sklearn`) becomes the default

**JSON Format**:
- Simple key-value pairs for strings
- Array for multiple-choice variables
- First array element is the default choice

---

### Step 3: Create Dynamic README.md Template

Build a README template that uses Jinja2 variables to personalize generated projects.

```bash
cat > /root/code/mlops-template/\{\{cookiecutter.project_name\}\}/README.md << 'EOF'
# {{cookiecutter.project_name}}

Created by {{cookiecutter.author}}.
EOF
```

![Fix README Template](Screenshots/Screenshot-3.png)

**Template Syntax**:
- `{{cookiecutter.project_name}}`: Replaced with actual project name
- `{{cookiecutter.author}}`: Replaced with author name
- Jinja2 double curly braces for variable substitution

**Directory Name**:
- `{{cookiecutter.project_name}}/`: Template directory
- Becomes actual project name when rendered (e.g., `churn-model/`)
- Escaped in shell as `\{\{cookiecutter.project_name\}\}/`

---

### Step 4: Create Conditional requirements.txt Template

Build a requirements file with conditional logic to include only the selected ML framework.

```bash
cat > /root/code/mlops-template/\{\{cookiecutter.project_name\}\}/requirements.txt << 'EOF'
{% if cookiecutter.ml_framework == 'sklearn' %}
scikit-learn
{% elif cookiecutter.ml_framework == 'pytorch' %}
torch
{% elif cookiecutter.ml_framework == 'tensorflow' %}
tensorflow
{% endif %}
EOF
```

![Fix Requirements Template](Screenshots/Screenshot-4.png)

**Jinja2 Conditional Logic**:

**`{% if ... %}`**: Control structure (not output)
- Tests the value of `ml_framework`
- Only one branch executes

**Three Conditions**:
1. If `sklearn` → Include `scikit-learn` package
2. If `pytorch` → Include `torch` package  
3. If `tensorflow` → Include `tensorflow` package

**Why This Matters**:
- Keeps generated projects lean
- Only installs needed dependencies
- Reduces virtual environment size
- Faster installation times

---

### Step 5: Generate and Verify Project

Run the corrected template to generate a test project and verify all requirements are met.

```bash
cookiecutter /root/code/mlops-template/ -o /root/code/ --no-input project_name=churn-model ml_framework=sklearn

find /root/code/churn-model -type f
cat /root/code/churn-model/README.md
cat /root/code/churn-model/requirements.txt
```

![Verify Generation](Screenshots/Screenshot-5.png)

**Verification Checklist**:

✅ **Directory Structure**: Confirm all required directories exist
```
churn-model/
├── README.md
├── requirements.txt
├── data/
├── models/
├── src/
└── tests/
```

✅ **README.md Content**: Check variable substitution
```markdown
# churn-model

Created by xFusionCorp.
```

✅ **requirements.txt Content**: Verify conditional logic
```
scikit-learn
```

---

## Understanding Cookiecutter

### What is Cookiecutter?

**Cookiecutter** is a command-line utility that creates projects from templates, enabling:
- Standardized project structures across teams
- Rapid project scaffolding
- Best practice enforcement
- Consistent tooling and configuration

### How Cookiecutter Works

```
Template Directory          Generated Project
─────────────────          ─────────────────
cookiecutter.json    →     (Variables defined)
     ↓
{{cookiecutter.var}}/  →   actual-name/
├── README.md         →    ├── README.md (rendered)
├── requirements.txt  →    ├── requirements.txt (rendered)
└── src/              →    └── src/
```

**Process Flow**:
1. Read `cookiecutter.json` for variables
2. Prompt user or use `--no-input` with defaults
3. Render Jinja2 templates with provided values
4. Create directory structure with rendered content

---

## Jinja2 Template Syntax

### Variable Substitution

```jinja2
{{ cookiecutter.variable_name }}
```
**Output**: The value of the variable

### Conditional Logic

```jinja2
{% if cookiecutter.choice == 'option1' %}
Content for option1
{% elif cookiecutter.choice == 'option2' %}
Content for option2
{% else %}
Default content
{% endif %}
```

### Loops

```jinja2
{% for item in cookiecutter.items %}
- {{ item }}
{% endfor %}
```

### Filters

```jinja2
{{ cookiecutter.project_name|lower|replace(' ', '-') }}
```
**Example**: `My Project` → `my-project`

---

## Advanced Cookiecutter Features

### Extended Template Example

```json
{
    "project_name": "ml-project",
    "author": "Data Science Team",
    "python_version": ["3.11", "3.10", "3.9"],
    "ml_framework": ["sklearn", "pytorch", "tensorflow"],
    "use_docker": ["yes", "no"],
    "use_mlflow": ["yes", "no"],
    "license": ["MIT", "Apache-2.0", "BSD-3-Clause"]
}
```

### Post-Generation Hooks

Create `hooks/post_gen_project.py`:

```python
#!/usr/bin/env python
import os
import subprocess

# Initialize git repository
subprocess.run(["git", "init"])
subprocess.run(["git", "add", "."])
subprocess.run(["git", "commit", "-m", "Initial commit from template"])

# Create virtual environment
subprocess.run(["python3", "-m", "venv", "venv"])

# Install dependencies
subprocess.run(["venv/bin/pip", "install", "-r", "requirements.txt"])

print("✅ Project initialized successfully!")
```

### Conditional Files

Use `{% if %}` to create entire files conditionally:

```jinja2
{# docker-compose.yml #}
{% if cookiecutter.use_docker == 'yes' %}
version: '3.8'
services:
  app:
    build: .
    volumes:
      - ./src:/app/src
{% endif %}
```

---

## ML Project Template Best Practices

### Standard MLOps Structure

```
{{cookiecutter.project_name}}/
├── README.md                   # Project overview
├── requirements.txt            # Python dependencies
├── pyproject.toml             # Build configuration
├── Makefile                    # Task automation
├── .pre-commit-config.yaml    # Code quality hooks
├── .gitignore                 # Git exclusions
├── data/
│   ├── raw/                   # Original data
│   ├── processed/             # Cleaned data
│   └── external/              # Third-party data
├── models/                     # Trained models
├── notebooks/                  # Jupyter notebooks
│   ├── exploratory/           # EDA
│   └── reports/               # Analysis reports
├── src/
│   └── {{cookiecutter.project_name|replace('-','_')}}/
│       ├── __init__.py
│       ├── data/              # Data processing
│       ├── features/          # Feature engineering
│       ├── models/            # Model training
│       └── visualization/     # Plotting
├── tests/                      # Unit tests
│   └── test_*.py
└── docs/                       # Documentation
```

### Template Variables for ML Projects

```json
{
    "project_name": "ml-project",
    "project_slug": "{{ cookiecutter.project_name.lower().replace(' ', '_').replace('-', '_') }}",
    "author": "Data Science Team",
    "description": "Machine Learning project",
    "python_version": "3.11",
    
    "ml_framework": ["sklearn", "pytorch", "tensorflow", "xgboost"],
    "experiment_tracking": ["mlflow", "wandb", "tensorboard", "none"],
    "data_validation": ["great_expectations", "pandera", "none"],
    
    "use_docker": "yes",
    "use_dvc": "yes",
    "use_pre_commit": "yes",
    
    "license": ["MIT", "Apache-2.0", "BSD-3-Clause", "Proprietary"]
}
```

---

## Common Use Cases

### Interactive Mode

```bash
# User is prompted for each variable
cookiecutter /path/to/template/
```

### Non-Interactive Mode (CI/CD)

```bash
# Use defaults and overrides
cookiecutter template/ --no-input \
  project_name=fraud-detection \
  ml_framework=pytorch \
  use_docker=yes
```

### From Git Repository

```bash
# Use template from GitHub
cookiecutter gh:company/ml-template

# Specific branch or tag
cookiecutter gh:company/ml-template --checkout v2.0
```

### Replay Last Generation

```bash
# Regenerate with same answers
cookiecutter --replay /path/to/template/
```

---

## Troubleshooting

### Common Issues

**Issue**: Template rendering fails
```bash
# Check for syntax errors
cookiecutter /path/to/template/ --verbose
```

**Issue**: Variables not substituting
```bash
# Verify cookiecutter.json syntax
cat template/cookiecutter.json | python -m json.tool
```

**Issue**: Directory name contains literal `{{`
```bash
# Ensure proper escaping in shell
cat > mlops-template/\{\{cookiecutter.project_name\}\}/file.txt
```

**Issue**: Conditional logic not working
```bash
# Check Jinja2 syntax with explicit whitespace
{% if cookiecutter.choice == 'value' %}
content
{% endif %}
```

---

## Key Learnings

- Understanding Cookiecutter for project templating
- Creating `cookiecutter.json` with variables and choices
- Using Jinja2 syntax for variable substitution (`{{ }}`)
- Implementing conditional logic in templates (`{% if %}`)
- Escaping special characters in template directory names
- Structuring standardized ML project layouts
- Using `--no-input` for automated project generation
- Best practices for ML project templates
- Post-generation hooks for automation
- Team-wide standardization through templates