Environment: Windows 

Reference: [README](https://github.com/rajasoun/win10x-onboard/blob/main/README.md)


##  1. Prerequisites Checks 

**Step: [1.1] Windows Version**

Command Executed: 

```
Get-ComputerInfo | select WindowsProductName, WindowsVersion
```

Output:

![image](https://user-images.githubusercontent.com/94919578/167999870-16e507dc-8661-44dd-9597-81a2ce88ea34.png)


> Refer [uploading an image to GitHub Wiki](https://github.com/rajasoun/win10x-onboard/wiki/Help:-GitHub-Wiki#uploading-image-to-wiki)

---------------------------------------------------------------------------------------------------------------------------------------
**Step: [1.2] Hyper-V is Enabled**

command Executed:

```
systeminfo /fo csv | ConvertFrom-Csv | select OS*, System*, Hotfix*,Hyper-V* | Format-List
```

output:

![image](https://user-images.githubusercontent.com/94919578/168490976-a619e4d7-1e38-411a-afc3-9e63ec83a7d8.png)


----------------------------------------------------------------------------------------------------------------------------------------
##  2. Setup

**Step: [2.1] Workspace & Applications**

**Step: [2.1.1] Workspace**

command Executed:

```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope currentuser
```

output:

![image](https://user-images.githubusercontent.com/94919578/167998868-a3b6040d-3531-476c-95bb-a3c88fcecab9.png)

----------------------------------------------------------------------------------------------------------------------------------------
command Executed:

```
iwr -useb https://raw.githubusercontent.com/rajasoun/win10x-onboard/main/e2e.ps1 | iex
```

output: 

![image](https://user-images.githubusercontent.com/94919578/167998978-22085d97-0d25-4fbe-af54-864b258dbf65.png)

-----------------------------------------------------------------------------------------------------------------------------------------
command Executed:

```
cd ~\workspace
```

output:

![image](https://user-images.githubusercontent.com/94919578/167999182-f2d58d0c-0030-4463-aa0c-d5007dd07bb7.png)

------------------------------------------------------------------------------------------------------------------------------------------
command Executed:

```
git clone https://github.com/rajasoun/win10x-onboard
```

output:

![image](https://user-images.githubusercontent.com/94919578/167999426-f8a4a704-3013-4e75-ab91-7bd04841c0f2.png)

------------------------------------------------------------------------------------------------------------------------------------------
command Executed:

```
cd win10x-onboard
```

output:

![image](https://user-images.githubusercontent.com/94919578/167999523-c351a9f5-e969-48a2-ad50-2f13e1b97bf0.png)

------------------------------------------------------------------------------------------------------------------------------------------
command Executed:

```
Invoke-Pester src\lib\Workspace.Tests.ps1 -Output Detailed
```

Output:

![image](https://user-images.githubusercontent.com/94919578/168416461-2bc1ee06-c53d-42de-b396-bdc0f6cebb85.png)


------------------------------------------------------------------------------------------------------------------------------------------

**Step: [2.1.2] Prerequisite Checks**

command Executed:

```
Invoke-Pester e2e.Tests.ps1 -Tag "prerequisite"  -Output Detailed

```

output: 

![image](https://user-images.githubusercontent.com/94919578/168416718-2603609e-3515-4cfa-834b-36960fcda06c.png)


-----------------------------------------------------------------------------------------------------------------------------------------

**Step: [2.1.3] Applications Setup**

command Executed:

```
Invoke-Pester src\lib\Apps.Installer.Tests.ps1 -Output Detailed
```


Output: 

![image](https://user-images.githubusercontent.com/94919578/168417119-96065f19-5de9-49d3-9788-57997b87f44a.png)


----------------------------------------------------------------------------------------------------------------------------------------

**Step: [2.2] Hyper-V**


**1. In Powershell window Run following commands following commands to setup HyperV.** 

First, Switch to Elevated Privilege, 

command Executed:

```
.\e2e.ps1 elevate
```

output:

![image](https://user-images.githubusercontent.com/94919578/168489919-f4b4d83f-c04a-472e-ac60-d689e836d414.png)


-----------------------------------------------------------------------------------------------------------------------------------

Now, In the New Elevated PowerShell as Administrator Execute the command below

command Executed:

```
.\e2e.ps1 hyperv
```

output:

![image](https://user-images.githubusercontent.com/94919578/168490043-e3608530-b93d-4953-a2a7-43177d7d86af.png)

Restart Your computer

-----------------------------------------------------------------------------------------------------------------------------------------
**2. After Restarting Windows, search for Turn Windows features on or off in the Start Menu search bar and open it.**

![image](https://user-images.githubusercontent.com/94919578/168418822-e423d865-cc27-4ae9-9c27-2dd12d615d4d.png)


**3. In the Windows Features , Please check the check boxes before ```Hyper-V```, ```Virtual Machine Platform``` and ```Windows Hypervisor Platform``` (Highlighted in below image) . Then click OK. This will also take some time.**

![image](https://user-images.githubusercontent.com/94919578/168418499-667c2ad4-444e-4421-b8b7-bb34f932e28c.png)

 Now, Restart is necessary.

**Step: [2.3]  WSL2 & Kernel Update**

Switch to Elevated Previlage

command Executed:

```
.\e2e.ps1 elevate
```
Output:

![image](https://user-images.githubusercontent.com/94919578/168490190-b9ef80a5-aaef-4473-9506-6cc2a7456d7a.png)

Now, In the New Elevated Powershell as Administrator Run the below command to setup WSL, WSL2 Kernel Update

```
.\e2e.ps1 wsl
```

output: 

![image](https://user-images.githubusercontent.com/94919578/168490277-0f2d7786-5138-4a1a-80a8-2f7b260b3c05.png)

Now, Restart your computer.

----------------------------------------------------------------------------------------------------------------------------------------

**Step: [2.4]  Install [ Docker Desktop For Windows](https://docs.docker.com/desktop/windows/install/)**

 Installed  Docker Desktop

![image](https://user-images.githubusercontent.com/94919578/168420195-137f1d64-3d38-4ce8-8389-96acc0b1980a.png)

----------------------------------------------------------------------------------------------------------------------------------------

**Step: [2.5]  Test Docker Setup**

**1. Docker Test: Open Git Bash command prompt and Run the below command**

command Executed:

```
docker run --rm hello-world
```

output:

![image](https://user-images.githubusercontent.com/94919578/168420401-2db780e7-70d2-48f5-abd8-5c4cb67b8249.png)

--------------------------------------------------------------------------------------------------------------------------------------

**2. Check the Speed of the Internet using docker**

command Executed:

```
MSYS_NO_PATHCONV=1  docker run --rm rajasoun/speedtest:0.1.0 "/go/bin/speedtest-go"
```

output:

![image](https://user-images.githubusercontent.com/94919578/168420547-14cb3198-4fd8-4173-a869-5baa192d26eb.png)


-------------------------------------------------------------------------------------------------------------------------------------
##  3. Test

**Step: [3.1]  TDD Scripts**

Command Executed:

```
Invoke-Pester src\lib\Workspace.Tests.ps1 -Output Detailed
```

Output:

![image](https://user-images.githubusercontent.com/94919578/168420730-b841b9e0-3ab4-4a6a-a562-6bfea94cfff0.png)


-------------------------------------------------------------------------------------------------------------------------------------
Command Executed:

```
Invoke-Pester src\lib\Apps.Installer.Tests.ps1 -Output Detailed
```

Output:

![image](https://user-images.githubusercontent.com/94919578/168420799-f0396248-5099-4c50-86c0-3ea0f8deefcc.png)


-------------------------------------------------------------------------------------------------------------------------------------

Switch to Elevated Privilege

Command Executed:

```
.\e2e.ps1 elevate
```

output:

![image](https://user-images.githubusercontent.com/94919578/168490512-afa0b4fb-7348-4ca6-bb95-77ec77a6e224.png)


In the New Elevated Powershell as Administrator

Command Executed:

```
Invoke-Pester src\lib\HyperV.Tests.ps1 -Output Detailed
```

output:

![image](https://user-images.githubusercontent.com/94919578/168490558-6e70b8e8-3e0b-43bc-89bf-25957c37a324.png)


Command Executed:

```
Invoke-Pester src\lib\Wsl.Tests.ps1 -Output Detailed
```

Output:

![image](https://user-images.githubusercontent.com/94919578/168490626-87f743c4-6f28-4df3-ba76-c779566e6f3b.png)


---------------------------------------------------------------------------------------------------------------------------------------
**Step: [3.2]  ATDD Scripts**

Command Executed:

```
Invoke-Pester e2e.Tests.ps1 -Tag "prerequisite"  -Output Detailed
```

output:

![image](https://user-images.githubusercontent.com/94919578/168490685-16b2f47e-c735-4170-ae79-9598adfe28f9.png)

--------------------------------------------------------------------------------------------------------------------------------------
Command Executed:

```
Invoke-Pester e2e.Tests.ps1 -Tag "apps"   -Output Detailed
```

output:

![image](https://user-images.githubusercontent.com/94919578/168490726-cb0f8fb0-d6cf-422c-8c9d-60611798585a.png)

--------------------------------------------------------------------------------------------------------------------------------------
