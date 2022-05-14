## 1. Prerequisites Checks 

**Step: [1.1] Windows Version**

Command Executed: 

```
Get-ComputerInfo | select WindowsProductName, WindowsVersion
```

Output:

<img width="445" alt="windows version" src="https://user-images.githubusercontent.com/102786626/167389714-3ba822b9-b110-40fe-9da7-19f8d7d1e5c8.PNG">

**Step: [1.2] HyperV is Enabled**

Command Executed:

```
systeminfo
```

Output:

<img width="577" alt="HyperV enable" src="https://user-images.githubusercontent.com/102786626/167391129-786fd60a-94d8-4d40-a77e-286c18f2e277.PNG">

## 2. Setup

**Step: [2.1] Workspace & Applications**

Command Executed:

```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope currentuser
```

Output:

<img width="600" alt="workspace 1" src="https://user-images.githubusercontent.com/102786626/167391826-faaec586-2d48-42ec-bcff-dd8a76119ccd.PNG">


Command Executed:

```
iwr -useb https://raw.githubusercontent.com/rajasoun/win10x-onboard/main/e2e.ps1 | iex
```

Output:

<img width="594" alt="123" src="https://user-images.githubusercontent.com/102786626/167414756-706c8840-a769-4151-b50a-6ad3a1ea1d1b.PNG">

Command Executed:

```
cd ~\workspace
```

Output:

<img width="423" alt="workspace 2" src="https://user-images.githubusercontent.com/102786626/167403771-911f3158-46d7-41be-b1ad-627426d424b4.PNG">

```
git clone https://github.com/rajasoun/win10x-onboard
```

Output:

<img width="564" alt="gitclone" src="https://user-images.githubusercontent.com/102786626/167414085-12fecf0c-1fa1-4da3-ad90-cca24844f110.PNG">

```
cd win10x-onboard
```

Output:

![image](https://user-images.githubusercontent.com/102786626/167404210-0b3189b1-1939-4a4c-8099-47fb662ba11c.png)


```
Invoke-Pester src\lib\Workspace.Tests.ps1 -Output Detailed
```

Output:

<img width="474" alt="error 1" src="https://user-images.githubusercontent.com/102786626/168427001-fb6d6e19-76df-4818-ad6f-f881cac0b8b2.PNG">


```
Invoke-Pester e2e.Tests.ps1 -Tag "prerequisite"  -Output Detailed
```

Output: 

<img width="425" alt="error 2" src="https://user-images.githubusercontent.com/102786626/168427044-ef4aa1dc-b129-4e74-941e-8bda8dc8c52d.PNG">


```
Invoke-Pester src\lib\Apps.Installer.Tests.ps1 -Output Detailed
```

Output:

<img width="555" alt="22" src="https://user-images.githubusercontent.com/102786626/167415877-67c61b21-46aa-4872-977d-78efd9d951ec.PNG">


**Step: [2.2] HyperV**

```
Start-Process powershell -Verb runas
```

Output:

This Command will take us to PowerShell Administrator

```
git pull --rebase
```

Output:

<img width="607" alt="git pull" src="https://user-images.githubusercontent.com/102786626/168429265-33544189-a7d3-4b70-96d1-142b16f856e7.PNG">


```
.\e2e.ps1 -type hyperv
```

Output:

<img width="463" alt="11" src="https://user-images.githubusercontent.com/102786626/167419204-0af66571-e3ac-40c5-96ee-aa2f2fb5c17a.PNG">


**Step: [2.3] WSL2 & Kernel Update**

```
Start-Process powershell -Verb runas
```

Output:

This Command will take us to PowerShell Administrator

```
.\e2e.ps1 -type wsl
```

Output:

<img width="644" alt="122" src="https://user-images.githubusercontent.com/102786626/167420197-7831c61b-1adf-4f2e-8980-04c6ffb09597.PNG">

**Step: [2.4] Docker Desktop**

Output:

<img width="951" alt="docke" src="https://user-images.githubusercontent.com/102786626/167420645-81c70d5b-1e27-4852-92e4-cd4da3b63a07.PNG">


**Step: [2.5] Test Docker Setup**


**Step: [2.5.1] Docker Test**


1. Open Git Bash command prompt and output should contain Hello from Docker

```
docker run --rm hello-world
```

Output: 

<img width="456" alt="dock1" src="https://user-images.githubusercontent.com/102786626/167545728-1f38b091-5f4a-45e4-b18c-f4b536f6812b.PNG">


2. Bash Test: Check the Speed of the Internet using Bash Script

```
MSYS_NO_PATHCONV=1  docker run --rm rajasoun/speedtest:0.1.0 "/go/bin/speedtest-go"
```

Output:

<img width="474" alt="new 1" src="https://user-images.githubusercontent.com/102786626/167545344-5e1d80fd-562d-432a-9ede-7ed30661d1cd.PNG">


## 3. Test

**Step: [3.1] TDD Scripts**

```
Invoke-Pester src\lib\Workspace.Tests.ps1 -Output Detailed
```

Output:

<img width="479" alt="tdd error 1" src="https://user-images.githubusercontent.com/102786626/168428947-2f437549-d69a-4231-9790-a6c1b3a97694.PNG">


```
Invoke-Pester src\lib\Apps.Installer.Tests.ps1 -Output Detailed
```

Output:

<img width="560" alt="new e2e" src="https://user-images.githubusercontent.com/102786626/168428902-c2d7ea16-9cd2-402b-b97b-d7bce3c431c4.PNG">


```
Invoke-Pester src\lib\HyperV.Tests.ps1 -Output Detailed
```

Output:

<img width="701" alt="tdd3" src="https://user-images.githubusercontent.com/102786626/167424843-dc80022f-93af-40bc-8044-7a578bfdb9c4.PNG">

```
Invoke-Pester src\lib\Wsl.Tests.ps1 -Output Detailed
```

Output:

<img width="673" alt="tdd4" src="https://user-images.githubusercontent.com/102786626/167425187-968f9fb1-19fe-49df-8ae9-192e232829cf.PNG">


**Step: [3.1] ATDD Scripts**

```
Invoke-Pester e2e.Tests.ps1 -Tag "prerequisite"  -Output Detailed
```

Output:

<img width="550" alt="3 2 1 attd 1" src="https://user-images.githubusercontent.com/102786626/168429022-c2169611-e4b0-4342-b554-f7eab6dc78fc.PNG">


```
Invoke-Pester e2e.Tests.ps1 -Tag "apps"   -Output Detailed
```

Output:

<img width="522" alt="atdd22" src="https://user-images.githubusercontent.com/102786626/167429047-648f1628-8415-40e1-99dd-232c8150793a.PNG">

```
Invoke-Pester e2e.Tests.ps1 -Tag "hyperv" -Output Detailed
```

Output:

<img width="532" alt="atdd33" src="https://user-images.githubusercontent.com/102786626/167428815-b62ea697-40f9-45ba-9f51-c8c770d9d541.PNG">

```
Invoke-Pester e2e.Tests.ps1 -Tag "wsl2"   -Output Detailed
```

Output:

<img width="548" alt="attd4" src="https://user-images.githubusercontent.com/102786626/167428573-03d38a7d-9095-4bfa-ab5c-4bc0879b7dbb.PNG">




**Review Comments**

1. Step Numbers are missing. It should contain all
1.1, 1.2, 2.1, 2.2,2.3, 2.4, 2.5, 3.1, 3.2 

1. Run `git pull --rebase``. Re Execute Steps 
```
Invoke-Pester e2e.Tests.ps1 -Tag "prerequisite"  -Output Detailed] . 
```
Powershell version check should pass.

1. Execute steps Step: [3.1] ATDD Scripts with elevated privileges 

```
Start-Process PowerShell -Verb runas
Invoke-Pester e2e.Tests.ps1 -Tag "prerequisite"  -Output Detailed
```

> FYI: Output should not contain any RED

tdd error 1 , 2
git pull 1 ,2
hyperv enable new


