##  1. Prerequisites Checks 

**Step: [1.1] Windows Version**

command executed:

```
Get-ComputerInfo | select WindowsProductName, WindowsVersion
```
output - 

![Step 1 windows version](https://user-images.githubusercontent.com/98005780/168459799-e2fbf702-76e3-42f3-a11c-a74895ea52c2.PNG)


**Step 1.2  HyperV is Enabled**

command executed:

```
systeminfo

```
output 

 ![Step 1 2 hyper v enbaled](https://user-images.githubusercontent.com/98005780/168459932-b9442c8a-2261-4d12-939f-cd844f7a1b12.PNG)


**Step: [2.1] Workspace & Applications**

**Step: [2.1.1] Workspace**

command Executed:

```
 Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope currentuser

```

output:

![image](https://user-images.githubusercontent.com/98005780/168460413-e9a8cfa0-2c57-4544-b069-501bd3282dd1.PNG)

command Executed:

```
iwr -useb https://raw.githubusercontent.com/rajasoun/win10x-onboard/main/e2e.ps1 | iex

```
output: 

![image](https://user-images.githubusercontent.com/98005780/168460574-3e39fa10-4c2b-46c6-9b26-f1eaafd55888.PNG)

command Executed:

```
cd ~\workspace

```
output:

![image](https://user-images.githubusercontent.com/98005780/168460715-e7ed17ae-c997-4ee0-9cb9-1bb085b89e02.PNG)


command Executed:

```
git clone https://github.com/rajasoun/win10x-onboard
```

output:

![image](https://user-images.githubusercontent.com/98005780/168460905-eb8325b8-a05e-45eb-b76d-da21638cff70.PNG)


command Executed:

```
cd win10x-onboard

```

output:

![image](https://user-images.githubusercontent.com/98005780/168460997-9f8ed437-2db5-4b9c-a007-e97a614a1e39.PNG)

```
command Executed:

```
Invoke-Pester src\lib\Workspace.Tests.ps1 -Output Detailed

Output:

![image](https://user-images.githubusercontent.com/98005780/168461670-0000b285-e624-47ee-9ee1-8ff0c757f62b.PNG)

![image](https://user-images.githubusercontent.com/98005780/168461682-2a68550d-6181-40c4-a4ca-531ad036717a.PNG)


**Step: [2.1.2] Prerequisite Checks**

command Executed:

```
  Invoke-Pester e2e.Tests.ps1 -Tag "prerequisite"  -Output Detailed
```

output:

![image](https://user-images.githubusercontent.com/98005780/168462136-058833ce-e85e-4923-bd89-112fe5640a54.PNG)



**Step: [2.1.3] Applications Setup**

command Executed:

    Invoke-Pester src\lib\Apps.Installer.Tests.ps1 -Output Detailed

Output:

![image](https://user-images.githubusercontent.com/98005780/168461992-2de5e7de-d232-4b34-a29b-405773ad37e4.PNG)


**Step: [2.2] Hyper-V**


**1. In Powershell window Run following commands following commands to setup HyperV.** 

command Executed:

```
Start-Process powershell.exe -verb runAs -ArgumentList '-NoExit','-Command','cd ~\workspace\win10x-onboard'

```
output: Above command will open PowerShell as administrator


-----------------------------------------------------------------------------------------------------------------------------------
command Executed:

```
git pull --rebase

```

output:

![image](https://user-images.githubusercontent.com/98005780/168482661-580773f8-eeda-42d6-b0c6-efedd6c5455c.png)


---------------------------------------------------------------------------------------------------------------------------------------

command Executed:

```
.\e2e.ps1 -type hyperv
```

output:

![image](https://user-images.githubusercontent.com/98005780/168482773-8ff2cc82-22d5-4f33-8435-4938e2ce4e2e.png)


Restart Your computer

-----------------------------------------------------------------------------------------------------------------------------------------
**2. After Restarting Windows, search for Turn Windows features on or off in the Start Menu search bar and open it.**

![image](https://user-images.githubusercontent.com/94919578/168418822-e423d865-cc27-4ae9-9c27-2dd12d615d4d.png)


**3. In the Windows Features , Please check the check boxes before ```Hyper-V```, ```Virtual Machine Platform``` and ```Windows Hypervisor Platform``` . Then click OK. This will also take some time.**


![image](https://user-images.githubusercontent.com/98005780/168483883-fd6fd36f-07d8-4bf2-81e5-16e3d30914f3.png)


 Now, Restart is necessary.



**Step: [2.3]  WSL2 & Kernel Update**

command Executed:

```
Start-Process powershell.exe -verb runAs -ArgumentList '-NoExit','-Command','cd ~\workspace\win10x-onboard'


```

Output : The above command Opens PowerShell as Administrator.
Administrator PowerShell Execute the below command.

```
.\e2e.ps1 -type wsl
```

output: 

![image](https://user-images.githubusercontent.com/98005780/168484005-516ad05e-8db3-4592-9e73-3f3fd3d9bd4e.png)

Now, Restart your computer.


**Step: [2.4]  Install [ Docker Desktop For Windows](https://docs.docker.com/desktop/windows/install/)**

 Installed  Docker Desktop

![image](https://user-images.githubusercontent.com/98005780/168485510-9424cd5d-2199-4d08-913d-cc20c6f24e4c.png)


**Step: [2.5]  Test Docker Setup**

1. Docker Test: Open Git Bash command prompt and Run the below command


command Executed:

```
docker run --rm hello-world
```

output:

![image](https://user-images.githubusercontent.com/98005780/168485817-4ea7f338-f04f-4f35-b3ff-31a407f2d2e1.png)

--------------------------------------------------------------------------------------------------------------------------------------

**2. Check the Speed of the Internet using docker**

command Executed:

```
MSYS_NO_PATHCONV=1  docker run --rm rajasoun/speedtest:0.1.0 "/go/bin/speedtest-go"
```

output:

![image](https://user-images.githubusercontent.com/98005780/168485942-1816af82-27e1-4588-a44d-8c40988190e2.png)


##  3. Test

**Step: [3.1]  TDD Scripts**

Command Executed:

```
Invoke-Pester src\lib\Workspace.Tests.ps1 -Output Detailed
```

Output:

![image](https://user-images.githubusercontent.com/98005780/168486393-515f28ab-dc2f-4cf7-9562-4448d1961c01.png)

![image](https://user-images.githubusercontent.com/98005780/168486442-e9108419-7282-4238-9afc-76faef11c8b6.png)


Command Executed:

```
Invoke-Pester src\lib\Apps.Installer.Tests.ps1 -Output Detailed
```

Output:

![image](https://user-images.githubusercontent.com/98005780/168486546-5f3c05a6-1cfb-4fa8-9179-a66535443d12.png)


Command Executed:

```
Invoke-Pester src\lib\HyperV.Tests.ps1 -Output Detailed
```

output:

![image](https://user-images.githubusercontent.com/98005780/168486633-449a6258-2aff-4923-9467-01676a383fb7.png)


Command Executed:

```
Invoke-Pester src\lib\Wsl.Tests.ps1 -Output Detailed
```

output:

![image](https://user-images.githubusercontent.com/98005780/168486707-f0060bfa-6634-4559-bae2-7f84ad2b9100.png)



**Step: [3.2]  ATDD Scripts**

Command Executed:

```
Invoke-Pester e2e.Tests.ps1 -Tag "prerequisite"  -Output Detailed
```

output:

![image](https://user-images.githubusercontent.com/98005780/168486919-04a46cba-8ef2-49cd-9bdb-bdb814ec0ab9.png)


Command Executed:

```
Invoke-Pester e2e.Tests.ps1 -Tag "apps"   -Output Detailed
```

output:

![image](https://user-images.githubusercontent.com/98005780/168486955-6502c32e-1760-4aad-9778-43d2abb582f6.png)










 
> Refer [uploading an image to GitHub Wiki](https://github.com/rajasoun/win10x-onboard/wiki/Help:-GitHub-Wiki#uploading-image-to-wiki)

