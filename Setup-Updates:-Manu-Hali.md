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
systeminfo
```

output:

![image](https://user-images.githubusercontent.com/94919578/167999978-752aac04-b304-4821-b45a-fbef012cb461.png)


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

command Executed:

```
Start-Process powershell -Verb runas
```
output:

![image](https://user-images.githubusercontent.com/94919578/168002561-ab4a1748-30c6-47c2-943c-bc977a8a9758.png)

Above command will open the Powershell as Administrator, like in the below image.

![image](https://user-images.githubusercontent.com/94919578/168002620-f81a492b-374e-49a7-921f-f913f7b5f18a.png)

-----------------------------------------------------------------------------------------------------------------------------------
command Executed:

```
git pull --rebase
```

output:

![image](https://user-images.githubusercontent.com/94919578/168417361-338dbd8a-e9df-416b-ae6c-2adafe16cdba.png)

![image](https://user-images.githubusercontent.com/94919578/168418161-1fb3e1a9-7596-48b5-bd1b-67d3e3d2b098.png)


---------------------------------------------------------------------------------------------------------------------------------------

command Executed:

```
.\e2e.ps1 -type hyperv
```

output:

![image](https://user-images.githubusercontent.com/94919578/168418108-d7907ffd-a634-4d75-a82c-11812aa4e63d.png)

Restart Your computer

-----------------------------------------------------------------------------------------------------------------------------------------
**2. After Restarting Windows, search for Turn Windows features on or off in the Start Menu search bar and open it.**

![image](https://user-images.githubusercontent.com/94919578/168418822-e423d865-cc27-4ae9-9c27-2dd12d615d4d.png)


**3. In the Windows Features , Please check the check boxes before ```Hyper-V```, ```Virtual Machine Platform``` and ```Windows Hypervisor Platform``` (Highlighted in below image) . Then click OK. This will also take some time.**

![image](https://user-images.githubusercontent.com/94919578/168418499-667c2ad4-444e-4421-b8b7-bb34f932e28c.png)

 Now, Restart is necessary.

**Step: [2.3]  WSL2 & Kernel Update**

command Executed:

```
Start-Process powershell -Verb runas
```

The above command Opens Powershell as Administrator.
In Administrator powershell Execute the below command.

```
.\e2e.ps1 -type wsl
```

output: 

![image](https://user-images.githubusercontent.com/94919578/168419146-b3912a17-7fc8-433e-97c3-17d9ae10bba7.png)

Now, Restart your computer.

----------------------------------------------------------------------------------------------------------------------------------------
**Step: [2.4]  Install [ Docker Desktop For Windows](https://docs.docker.com/desktop/windows/install/)**
**Step: [2.2] Hyper-V**


**1. In Powershell window Run following commands following commands to setup HyperV.** 

command Executed:

```
Start-Process powershell -Verb runas
```
output:

![image](https://user-images.githubusercontent.com/94919578/168002561-ab4a1748-30c6-47c2-943c-bc977a8a9758.png)

Above command will open the Powershell as Administrator, like in the below image.

![image](https://user-images.githubusercontent.com/94919578/168002620-f81a492b-374e-49a7-921f-f913f7b5f18a.png)

-----------------------------------------------------------------------------------------------------------------------------------
command Executed:

```
git pull --rebase
```

output:

![image](https://user-images.githubusercontent.com/94919578/168417361-338dbd8a-e9df-416b-ae6c-2adafe16cdba.png)

![image](https://user-images.githubusercontent.com/94919578/168418161-1fb3e1a9-7596-48b5-bd1b-67d3e3d2b098.png)


---------------------------------------------------------------------------------------------------------------------------------------

command Executed:

```
.\e2e.ps1 -type hyperv
```

output:

![image](https://user-images.githubusercontent.com/94919578/168418108-d7907ffd-a634-4d75-a82c-11812aa4e63d.png)

Restart Your computer

-----------------------------------------------------------------------------------------------------------------------------------------
**2. After Restarting Windows, search for Turn Windows features on or off in the Start Menu search bar and open it.**

![image](https://user-images.githubusercontent.com/94919578/168418822-e423d865-cc27-4ae9-9c27-2dd12d615d4d.png)


**3. In the Windows Features , Please check the check boxes before ```Hyper-V```, ```Virtual Machine Platform``` and ```Windows Hypervisor Platform``` (Highlighted in below image) . Then click OK. This will also take some time.**

![image](https://user-images.githubusercontent.com/94919578/168418499-667c2ad4-444e-4421-b8b7-bb34f932e28c.png)

 Now, Restart is necessary.

**Step: [2.3]  WSL2 & Kernel Update**

command Executed:

```
Start-Process powershell -Verb runas
```

The above command Opens Powershell as Administrator.
In Administrator powershell Execute the below command.

```
.\e2e.ps1 -type wsl
```

output: 

![image](https://user-images.githubusercontent.com/94919578/168419146-b3912a17-7fc8-433e-97c3-17d9ae10bba7.png)

Now, Restart your computer.

----------------------------------------------------------------------------------------------------------------------------------------
**Step: [2.4]  Install [ Docker Desktop For Windows](https://docs.docker.com/desktop/windows/install/)**

 Installed  Docker Desktop

![image](https://user-images.githubusercontent.com/94919578/168420195-137f1d64-3d38-4ce8-8389-96acc0b1980a.png)
----------------------------------------------------------------------------------------------------------------------------------------
**Step: [2.5]  Test Docker Setup**

**1. Docker Test: Open Git Bash command prompt and Run the below command **

command Executed:

 Installed  Docker Desktop

![image](https://user-images.githubusercontent.com/94919578/168420195-137f1d64-3d38-4ce8-8389-96acc0b1980a.png)
----------------------------------------------------------------------------------------------------------------------------------------
**Step: [2.5]  Test Docker Setup**

**1. Docker Test: Open Git Bash command prompt and Run the below command **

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

Command Executed:

```
Invoke-Pester src\lib\HyperV.Tests.ps1 -Output Detailed
```

output:

![image](https://user-images.githubusercontent.com/94919578/168420923-239f05a8-2309-4ee1-bd35-e1303ad81c59.png)


--------------------------------------------------------------------------------------------------------------------------------------
Command Executed:

```
Invoke-Pester src\lib\Wsl.Tests.ps1 -Output Detailed
```

output:

![image](https://user-images.githubusercontent.com/94919578/168421027-2476a794-fcfd-4708-bdd6-eaed7f23f7ef.png)

---------------------------------------------------------------------------------------------------------------------------------------
**Step: [3.2]  ATDD Scripts**

Command Executed:

```
Invoke-Pester e2e.Tests.ps1 -Tag "prerequisite"  -Output Detailed
```

output:

![image](https://user-images.githubusercontent.com/94919578/168421108-6a376d2e-aa25-40e4-b354-9a59c8d17cc3.png)

--------------------------------------------------------------------------------------------------------------------------------------
Command Executed:

```
Invoke-Pester e2e.Tests.ps1 -Tag "apps"   -Output Detailed
```

output:

![image](https://user-images.githubusercontent.com/94919578/168421183-1add29d0-60c7-4181-b497-66bc7ec097a9.png)

--------------------------------------------------------------------------------------------------------------------------------------
Command Executed:

```
Invoke-Pester e2e.Tests.ps1 -Tag "hyperv" -Output Detailed
```

output:

![image](https://user-images.githubusercontent.com/94919578/168421270-b613901d-6954-43cc-8f05-c9f7136baa41.png)

--------------------------------------------------------------------------------------------------------------------------------------

Command Executed:

```
Invoke-Pester e2e.Tests.ps1 -Tag "wsl2"   -Output Detailed
```

output:

![image](https://user-images.githubusercontent.com/94919578/168421309-a40f0d81-bb05-42bd-b8f6-69b93cb44f9e.png)

----------------------------------------------------------------------------------------------------------------------------------------
