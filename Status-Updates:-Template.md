Environment: Windows 

Reference: [README](https://github.com/rajasoun/win10x-onboard/blob/main/README.md)

## 1. Prerequisites Checks 

**Step: [1.1] Windows Version**

<u>Command</u>
```
Get-ComputerInfo | select WindowsProductName, WindowsVersion
```
<u>Output</u>


**Step: [1.2] HyperV is Enabled**

<u>Command</u>
```
systeminfo
```
<u>Output</u>


## 2. Setup

### 2.1 Workspace & Applications

**Step: [2.1.1] Workspace**

<u>Command</u>
```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope currentuser
iwr -useb https://raw.githubusercontent.com/rajasoun/win10x-onboard/main/e2e.ps1 | iex
cd ~\workspace
git clone https://github.com/rajasoun/win10x-onboard
cd win10x-onboard
Invoke-Pester src\lib\Workspace.Tests.ps1 -Output Detailed
```

<u>Output</u>

**Step: [2.1.2] Applications Setup**

<u>Command</u>

```
.\e2e.ps1 apps
```

<u>Output</u>

**Step: [2.1.3] Check Applications Setup**

<u>Command</u>

```
.\e2e.ps1 apps-setup-test
```

<u>Output</u>

### 2.2 HyperV

**Step: [2.2.1] Enable HyperV**

<u>Command</u> 

```
.\e2e.ps1 elevate
```

In New Elevated Shell as Administrator
```
.\e2e.ps1 -type hyperv
```

<u>Output</u>

### 2.3 WSL2 & Kernel Update

**Step: [2.3] WSL2 & Kernel Update**

<u>Command</u>

```
.\e2e.ps1 elevate
```

In New Elevated Shell as Administrator
```
.\e2e.ps1 -type wsl
```

<u>Output</u>

### 2.4  Install Docker Desktop

Install Docker Desktop & Launch It 

<u>Output</u>


### 2.5  Test Docker Setup

**Step: [2.5.1] Bash Setup**

<u>Command</u>

```
.\e2e.ps1 bash-it
nix/assist.sh bash-setup
```

<u>Output</u>

**Step: [2.5.2] Docker hello-world**
<u>Command</u>

```
docker run --rm hello-world
```

<u>Output</u>

**Step: [2.5.3] Docker speed-test**

<u>Command</u>

```
MSYS_NO_PATHCONV=1  docker run --rm rajasoun/speedtest:0.1.0 "/go/bin/speedtest-go"
```

<u>Output</u>

**Step: [2.5.4] Switch to Powershell**

<u>Command</u>

```
exit
```

<u>Output</u>

## 3. Test 

### 3.1 TDD Scripts 

**Step: [3.1.1] Workspace Tests**

<u>Command</u>

```
Invoke-Pester src\lib\Workspace.Tests.ps1 -Output Detailed
```

<u>Output</u>


**Step: [3.1.2] Application Tests**

<u>Command</u>

```
Invoke-Pester src\lib\Apps.Installer.Tests.ps1 -Output Detailed
```

<u>Output</u>


**Step: [3.1.3] HyperV Tests**

<u>Command</u>

```

Invoke-Pester src\lib\HyperV.Tests.ps1 -Output Detailed
```

<u>Output</u>


**Step: [3.1.4] WSL2 Tests**

<u>Command</u>

```

Invoke-Pester src\lib\Wsl.Tests.ps1 -Output Detailed
```

<u>Output</u>


### 3.2 ATDD Scripts 

**Step: [3.2.1] Prerequisite Tests**

<u>Command</u>

```
Invoke-Pester e2e.Tests.ps1 -Tag "prerequisite"  -Output Detailed
```

<u>Output</u>

**Step: [3.2.2] Application Tests**

<u>Command</u> 

```
Invoke-Pester e2e.Tests.ps1 -Tag "apps"   -Output Detailed
```

<u>Output</u>

**Step: [3.2.3] HyperV Tests**

<u>Command</u>

```
Invoke-Pester e2e.Tests.ps1 -Tag "hyperv" -Output Detailed
```

<u>Output</u>

**Step: [3.2.3] WSL2 Tests**

<u>Command</u> 

```
Invoke-Pester e2e.Tests.ps1 -Tag "wsl2"   -Output Detailed
```

<u>Output</u>
