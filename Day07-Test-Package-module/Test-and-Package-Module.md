The xFusionCorp Industries deployment team requires the fraud-detection module to be validated through unit tests and to be packaged as an installable Python distribution. The module's source code and a draft pyproject.toml file can be found at /root/code/fraud-detection/. Your task is to create unit tests for the module, rectify the packaging configuration, and build a compliant wheel.

The project at /root/code/fraud-detection/ contains the module source under src/fraud_detection/ — a predict() function that flags a transaction as fraud when its amount (the first feature value) exceeds 100. The source is complete; you do not need to modify it. pytest and build are already installed. Use python3 rather than python.

The end state must satisfy the following:

Unit tests: tests/test_predict.py contains at least two tests that import predict from fraud_detection and assert on its output — one fraudulent row (amount > 100, expect 1) and one legitimate row (amount <= 100, expect 0); pytest run from the project directory passes.
Packaging configuration: the corrected pyproject.toml satisfies every one of the following:
a [build-system] section with requires = ["setuptools>=61.0", "wheel"] and build-backend = "setuptools.build_meta";
name is fraud_detection;
version is 0.1.0;
requires-python is >=3.10;
dependencies is ["scikit-learn", "pandas", "numpy"];
pytest can import the package from src/ — declare [tool.pytest.ini_options] with pythonpath = ["src"].
Built artifact: building the package produces a wheel named fraud_detection-0.1.0-*.whl under dist/.

# Solution : 

### 1. Cd into the folder and check the python file pyproject.toml file differences.
```bash

cd fraud-detection/
cat src/fraud_detection/predict.py
cat src/pyproject.toml
```
![Screenshots](Screenshots/Screenshot-1.png)

### 2. Update the pyproject.toml file.
```bash

cat > pyproject.toml << 'TOMLEOF'
[build-system]
requires = ["setuptools>=61.0", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "fraud_detection"
version = "0.1.0"
description = "Fraud detection model for xFusionCorp Industries"
requires-python = ">=3.10"
dependencies = [
    "scikit-learn",
    "pandas",
    "numpy",
]

[tool.setuptools.packages.find]
where = ["src"]

[tool.pytest.ini_options]
pythonpath = ["src"]
TOMLEOF
```
![Screenshots](Screenshots/Screenshot-2.png)

### 3. Create test_predicy.py file for the tests and test. 
```bash

cat > tests/test_predict.py << 'PYEOF'
from fraud_detection import predict


def test_flags_high_amount():
    assert predict([[150.0]]) == [1]


def test_passes_low_amount():
    assert predict([[50.0]]) == [0]
PYEOF

python3 -m pytest tests/ -q
```
![Screenshots](Screenshots/Screenshot-3.png)
![Screenshots](Screenshots/Screenshot-4.png)

### 4. Build the packages. 
```bash

python3 -m build
```

### 5. Verify the build.
```bash

ls dist/
```
![Screenshots](Screenshots/Screenshot-5.png)