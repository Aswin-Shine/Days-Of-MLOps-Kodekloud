The xFusionCorp Industries ML team is implementing DVC to ensure that datasets and model files are versioned independently from the codebase. Initialize DVC within the existing Git repository located at /root/code/fraud-detection/ and record this initialization in Git.

A Git repository already exists at /root/code/fraud-detection/ with an initial commit.

Acceptance criteria:

DVC is initialised inside that repository, so the standard .dvc/ control directory and .dvcignore file exist alongside the existing Git working tree.
Every file DVC produces during initialisation is recorded in a new Git commit with the message Initialize DVC.
Once initialisation is complete, the DVC extension will detect the new .dvc/ directory and surface the DVC TRACKED section in the EXPLORER panel together with a DVC indicator in the bottom status bar.

# Solution : 

### 1. Get into the directory and check the git. 
```bash

cd fraud-detection
git status
```
![Screenshots](Screenshots/Screenshot-1.png)

### 2. Initialize the DVC
```bash

dvc init
```
![Screenshots](Screenshots/Screenshot-2.png)

### 3. Add the new files to git. 
```bash

git status
git add . 
git commit -m "Initialize DVC"
```
![Screenshots](Screenshots/Screenshot-3.png)

### 4. Verify the task.
```bash

ls -la .dvc/
git log --oneline | head -3
dvc version
```
![Screenshots](Screenshots/Screenshot-4.png)

