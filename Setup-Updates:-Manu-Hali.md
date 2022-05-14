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
**Step: [2.4]  Install Docker Desktop For Windows**

 Installed  Docker Desktop

![image](https://user-images.githubusercontent.com/94919578/167824789-5e1cadcc-7d56-4d1d-8673-5008a70333f8.png)

----------------------------------------------------------------------------------------------------------------------------------------
**Step: [2.5]  Test Docker Setup**

**Step: [2.5.1]**

command Executed:

```
docker run --rm hello-world
```

output:

![image](https://user-images.githubusercontent.com/94919578/167834042-f4380332-15e6-490d-a9d4-909a8223e027.png)

--------------------------------------------------------------------------------------------------------------------------------------

**Step: [2.5.2]**

command Executed:

```
MSYS_NO_PATHCONV=1  docker run --rm rajasoun/speedtest:0.1.0 "/go/bin/speedtest-go"
```

output:

![image](https://user-images.githubusercontent.com/94919578/167834736-393dc8ce-46ca-4b1c-9a0a-f499a4fa9ab5.png)

-------------------------------------------------------------------------------------------------------------------------------------
##  3. Test

**Step: [3.1]  TDD Scripts**

Command Executed:

```
Invoke-Pester src\lib\Workspace.Tests.ps1 -Output Detailed
```

Output:

![image](https://user-images.githubusercontent.com/94919578/167851283-b4bd0659-cde7-4721-91c7-0c4c3696189c.png)

-------------------------------------------------------------------------------------------------------------------------------------
Command Executed:

```
Invoke-Pester src\lib\Apps.Installer.Tests.ps1 -Output Detailed
```

Output:

![image](https://user-images.githubusercontent.com/94919578/167852218-f3b16fa5-03fe-4743-8970-c22cd0855b29.png)

-------------------------------------------------------------------------------------------------------------------------------------

Command Executed:

```
Invoke-Pester src\lib\HyperV.Tests.ps1 -Output Detailed
```

output:

![image](https://user-images.githubusercontent.com/94919578/167851815-3c8110a6-a744-4dfb-b093-53a1ae1f7eb3.png)

--------------------------------------------------------------------------------------------------------------------------------------
Command Executed:

```
Invoke-Pester src\lib\Wsl.Tests.ps1 -Output Detailed
```

output:

![image](https://user-images.githubusercontent.com/94919578/167852010-fd7a385b-6c6f-4f81-aad0-35d0062b9634.png)

---------------------------------------------------------------------------------------------------------------------------------------
**Step: [3.2]  ATDD Scripts**

Command Executed:

```
Invoke-Pester e2e.Tests.ps1 -Tag "prerequisite"  -Output Detailed
```

output:

![image](https://user-images.githubusercontent.com/94919578/167857445-0841f175-5e1d-4b03-823d-dc26c1660602.png)

--------------------------------------------------------------------------------------------------------------------------------------
Command Executed:

```
Invoke-Pester e2e.Tests.ps1 -Tag "apps"   -Output Detailed
```

output:

![image](https://user-images.githubusercontent.com/94919578/167857590-8753e07b-857c-494e-8a38-ea434cd7a3b8.png)

--------------------------------------------------------------------------------------------------------------------------------------
Command Executed:

```
Invoke-Pester e2e.Tests.ps1 -Tag "hyperv" -Output Detailed
```

output:

![image](https://user-images.githubusercontent.com/94919578/167858181-5222491d-647d-4ed0-801e-526be6518113.png)

--------------------------------------------------------------------------------------------------------------------------------------

Command Executed:

```
Invoke-Pester e2e.Tests.ps1 -Tag "wsl2"   -Output Detailed
```

output:

![image](https://user-images.githubusercontent.com/94919578/167858371-1fcb8476-f1fa-4227-88e7-4d929c68d71e.png)

----------------------------------------------------------------------------------------------------------------------------------------
