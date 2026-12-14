# Python Virtual Environment Setup

## Overview

The xFusionCorp Industries data science team requires a standardized Python environment for their new machine learning project. This document outlines the setup of a virtual environment on the controlplane host that includes all necessary ML libraries.

## Project Information

- **Host**: controlplane
- **Working Directory**: `/root/code/`
- **Environment Name**: `ml-env`

## Requirements

The final environment must satisfy the following criteria:

1. A Python virtual environment named `ml-env` exists under `/root/code/` (directory path: `/root/code/ml-env`, created with `python3`)
2. The environment includes the following packages:
   - numpy
   - pandas
   - scikit-learn
   - matplotlib
3. A `requirements.txt` file capturing all installed packages with pinned versions (format: `name==version`) is saved at `/root/code/requirements.txt`

---

## Solution

### Step 1: Update System and Install Python Virtual Environment

Update the package manager and install the Python virtual environment module, then verify the Python installation.

```bash
apt-get update && apt-get install python3-venv -y 
python3 --version
```

![System Update and Python Installation](Screenshots/Screenshot-1.png)

### Step 2: Create Virtual Environment and Install Libraries

Create the virtual environment named `ml-env`, activate it, and install the required machine learning libraries.

```bash
python3 -m venv ml-env
source ml-env/bin/activate

pip install --upgrade pip
pip install numpy pandas scikit-learn matplotlib
pip freeze > /root/code/requirements.txt
```

![Virtual Environment Creation and Package Installation](Screenshots/Screenshot-2.png)

---

## Verification

To verify the setup is complete:

1. Check that `/root/code/ml-env/` directory exists
2. Confirm all required packages are installed: `pip list`
3. Verify `requirements.txt` contains pinned package versions: `cat /root/code/requirements.txt`

## Notes

- The virtual environment must be activated before installing packages
- The `pip freeze` command captures all installed packages with exact version numbers
- Always upgrade pip before installing packages to avoid compatibility issues