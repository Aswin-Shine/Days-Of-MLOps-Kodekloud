A teammate has configured a JupyterLab server for the xFusionCorp Industries data science team; however, the server is not functioning as expected. Inspect the configuration, diagnose any issues, and start the server.

JupyterLab is already installed in the virtual environment at /root/code/ml-env/. The team's configuration file is at /root/code/jupyter_lab_config.py and is visible in the file explorer. Start the server with the config (e.g. /root/code/ml-env/bin/jupyter lab --config /root/code/jupyter_lab_config.py --allow-root, as the lab runs as root) and observe how it comes up so you can see what is misconfigured.

The end state must satisfy the following:

the running server listens on port 8888;
it binds on 0.0.0.0;
the notebook root directory is /root/notebooks/ (create the directory if it does not exist);
the server is still running when you click Check (the check connects to it on port 8888).
With the configuration corrected and JupyterLab running, the Jupyter UI button at the top of the lab opens the notebook interface.

# Solution :

### 1. Activate the env from the terminal and update the jupyter config file.
```
source /root/code/ml-env/bin/activate

# Update with these values. 
-------------------------------------------
c.IdentityProvider.token = ''
c.ServerApp.disable_check_xsrf = True
c.ServerApp.open_browser = False
c.ServerApp.root_dir = '/root/notebooks/'
c.ServerApp.port = 8888
c.ServerApp.ip = '0.0.0.0'
```
![Screenshots](Screenshots/Screenshot-1.png)

### 2. Create the folder. 
```
mkdir -p root/notebooks
```
![Screenshots](Screenshots/Screenshot-2.png)

### 3. Run the jupyter lab server command.
```
nohup jupyter lab --config /root/code/jupyter_lab_config.py --allow-root >/tmp/jupyterlab.log 2>&1
```

### 4. Confirm the server is up. 
```
ss -tulpn | grep 8888
```
![Screenshots](Screenshots/Screenshot-3.png)