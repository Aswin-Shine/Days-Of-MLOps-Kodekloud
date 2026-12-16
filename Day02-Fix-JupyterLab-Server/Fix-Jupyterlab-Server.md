# Day 02 - Fix JupyterLab Server

## Problem Statement

A teammate has configured a JupyterLab server for the xFusionCorp Industries data science team; however, the server is not functioning as expected. The task is to inspect the configuration, diagnose any issues, and start the server successfully.

### Environment Details

- **Virtual Environment**: `/root/code/ml-env/`
- **Configuration File**: `/root/code/jupyter_lab_config.py`
- **Start Command**: `/root/code/ml-env/bin/jupyter lab --config /root/code/jupyter_lab_config.py --allow-root`

### Requirements

The end state must satisfy the following criteria:

- ✅ The running server listens on **port 8888**
- ✅ The server binds on **0.0.0.0**
- ✅ The notebook root directory is `/root/notebooks/` (create if it doesn't exist)
- ✅ The server remains running and accessible on port 8888

---

## Solution

### Step 1: Activate Virtual Environment and Update Configuration

Activate the Python virtual environment and update the JupyterLab configuration file with the correct settings.

```bash
source /root/code/ml-env/bin/activate
```

**Configuration Updates** (`/root/code/jupyter_lab_config.py`):

```python
c.IdentityProvider.token = ''
c.ServerApp.disable_check_xsrf = True
c.ServerApp.open_browser = False
c.ServerApp.root_dir = '/root/notebooks/'
c.ServerApp.port = 8888
c.ServerApp.ip = '0.0.0.0'
```

![Configuration Update](Screenshots/Screenshot-1.png)

---

### Step 2: Create Notebook Directory

Create the required root directory for Jupyter notebooks.

```bash
mkdir -p /root/notebooks
```

![Directory Creation](Screenshots/Screenshot-2.png)

---

### Step 3: Start JupyterLab Server

Launch the JupyterLab server in the background using `nohup` to ensure it continues running.

```bash
nohup jupyter lab --config /root/code/jupyter_lab_config.py --allow-root >/tmp/jupyterlab.log 2>&1 &
```

**Command Breakdown**:
- `nohup`: Allows the process to continue running after the terminal closes
- `--config`: Specifies the configuration file path
- `--allow-root`: Permits JupyterLab to run as root user
- `>/tmp/jupyterlab.log 2>&1`: Redirects output and errors to a log file
- `&`: Runs the process in the background

---

### Step 4: Verify Server Status

Confirm that the JupyterLab server is running and listening on the correct port.

```bash
ss -tulpn | grep 8888
```

![Server Verification](Screenshots/Screenshot-3.png)

---

## Verification

Once the configuration is corrected and JupyterLab is running, the Jupyter UI button at the top of the lab should successfully open the notebook interface.

## Key Learnings

- Understanding JupyterLab server configuration parameters
- Troubleshooting server binding and port issues
- Running background processes with `nohup`
- Verifying network services with `ss` command