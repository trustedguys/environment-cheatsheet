# Common Windows routines

## Installing `chocolatey` package manager

You need to run commands from the PowerShell with **admin rights**.

```powershell
# For the latest installation command see https://chocolatey.org/install
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

## Installing system packages

Chocolatey will make you able to easily install, uninstall and upgrade version of some commonly used software, e.g. Git or Python interpreter. When using `choco` you always need to run from the PowerShell with **admin rights**

```powershell
# Installs latest Python (currently 3.13)
choco install python
# Installs specific version of Python (here 3.13)
choco install python313
# Installs Git source control system
choco install git
```

## Enable scripts running in the Windows

Scripts are disabled by default in Windows due to safety reasons. You can enable them by running the following command from the PowerShell with **admin rights**.

```powershell
Set-ExecutionPolicy RemoteSigned
```
