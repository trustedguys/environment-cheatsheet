# Python CLI cheatsheet

## Python packages

```powershell

# Install package (e.g. requests)
pip install requests
# PIP is a Python package which means you can also run it through Python interpreter
python -m pip install requests # Same as above

# Install specific version of a package
pip install requests==2.28.2
# Install package with version range
pip install 'requests>=2.28.0,<3.0.0'

# Uninstall package
pip uninstall requests
# Update package to the latest version
pip install --upgrade requests

# Install your local package
pip install ./<path-to-your-package>
# Install your local package in editable mode (i.e. changes in the source code will be immediately reflected
# in the installed package. Source code will not be copied to the Python's site-packages folder)
pip install -e ./<path-to-your-package>
```

## Virtual environments

```powershell

# Install virtualenv package (if not already installed)
pip install virtualenv
# Create new virtual environment in the specified folder (e.g. .venv)
python -m venv .venv

# Activate the virtual environment
.venv/Scripts/Activate.ps1 # PowerShell (Windows)
.venv/bin/activate # bash (Linux/Mac)

# Deactivate the virtual environment
deactivate
```

## Running Python scripts

```powershell

# Run Python script
python <script-name>.py

# Run interactive Python interpreter
python
# Exit the interpreter
exit()
```
