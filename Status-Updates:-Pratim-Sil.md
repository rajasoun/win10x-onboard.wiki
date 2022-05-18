Environment: Windows 

Reference: [README](https://github.com/rajasoun/win10x-onboard/blob/main/README.md)

## 1. Prerequisites Checks 

**Step: [1.1] Windows Version**

Command:

```
Get-ComputerInfo | select WindowsProductName, WindowsVersion
```

Output:


![image](https://user-images.githubusercontent.com/98005780/169018700-f8999b8c-b0e9-4c7e-97a1-f7cad3f265b1.png)



**Step: [1.2] HyperV is Enabled**


Command:

```
systeminfo /fo csv | ConvertFrom-Csv | select OS*, System*, Hotfix*,Hyper-V* | Format-List

```

Output:

![image](https://user-images.githubusercontent.com/98005780/169021264-47ff4f04-2226-4265-80ca-e46384865607.png)



## 2. Setup

### 2.1 Workspace & Applications

**Step: [2.1.1] Workspace**

Command:

```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope currentuser
```

Output:

![image](https://user-images.githubusercontent.com/98005780/169021720-9daff6ad-1d3f-49c9-a1c8-eb08856a4941.png)



Command:

```
iwr -useb https://raw.githubusercontent.com/rajasoun/win10x-onboard/main/e2e.ps1 | iex
```

Output:

![image](https://user-images.githubusercontent.com/98005780/169022929-3b23f72a-0100-4d28-9403-694e0de5b91e.png)

![image](https://user-images.githubusercontent.com/98005780/169023050-078d403e-42f4-4c77-8cbf-b36d39bbe3ee.png)



Command:

```
cd ~\workspace
```

Output:

![image](https://user-images.githubusercontent.com/98005780/169023348-7dee9b45-ba3f-4144-9e7e-3df8b2ee7abd.png)


Command:

```
git clone https://github.com/rajasoun/win10x-onboard
```

Output:

![image](https://user-images.githubusercontent.com/98005780/169023581-ca565d33-17a3-4088-abc8-e9a3322747ed.png)


Command:

```
cd win10x-onboard
```

Output:

![image](https://user-images.githubusercontent.com/98005780/169023696-6139bdb3-a911-42f9-b8ba-e8d4d77f16d1.png)


Command:

```
Invoke-Pester src\lib\Workspace.Tests.ps1 -Output Detailed
```

Output:


![image](https://user-images.githubusercontent.com/98005780/169029572-c60cb43f-e896-4217-a6c2-1dbcbe392ca7.png)


**Step: [2.1.2] Applications Setup**

Command:

```
.\e2e.ps1 apps
```

Output:

![image](https://user-images.githubusercontent.com/98005780/169031362-be1d9ca1-825a-4681-a592-aa6114e33887.png)

![image](https://user-images.githubusercontent.com/98005780/169031523-6546187e-423e-48a2-9bcb-4f162579c92a.png)



**Step: [2.1.3] Check Applications Setup**

Command:

```
.\e2e.ps1 apps-setup-test
```

Output:

![image](https://user-images.githubusercontent.com/98005780/169031856-e94964fa-51eb-415e-97db-b4918ec3bee2.png)



### 2.2 HyperV

**Step: [2.2.1] Enable HyperV**


**1. In PowerShell window Run following commands following commands to setup HyperV.** 

First, Switch to Elevated Privilege, 

command:

```
.\e2e.ps1 elevate
```

Output:

![image](https://user-images.githubusercontent.com/98005780/169032540-daad672f-4173-46f4-b5a4-c93c6bfe9f4d.png)


Now, In the New Elevated PowerShell as Administrator Execute the command below


command:

```
.\e2e.ps1 hyperv
```

Output:

![image](https://user-images.githubusercontent.com/98005780/169032975-85cf4d3c-32d7-4d29-ba3c-f1ad682d350b.png)

Restart Your computer

--------------------------------------------------------------------------------------------------------------------------


**2. After Restarting Windows, search for Turn Windows features on or off in the Start Menu search bar and open it.**

![image](https://user-images.githubusercontent.com/94919578/168418822-e423d865-cc27-4ae9-9c27-2dd12d615d4d.png)


**3. In the Windows Features , Please check the check boxes before ```Hyper-V```, ```Virtual Machine Platform``` and ```Windows Hypervisor Platform```  . Then click OK. This will also take some time and then a Restart is necessary**

![image](https://user-images.githubusercontent.com/98005780/169035908-9aaedbf6-0993-447e-91c5-991e28ce2102.png)



### 2.3 WSL2 & Kernel Update

**Step: [2.3] WSL2 & Kernel Update**

**In PowerShell window Run following commands following commands to setup WSL, WSL2 Kernel Update**

Switch to Elevated Previlage

command:

```
.\e2e.ps1 elevate

```

Output:


![image](https://user-images.githubusercontent.com/98005780/169037637-20cbd09a-3c51-4d1f-9dad-b7519a2ffde3.png)


Now, In the New Elevated Powershell as Administrator Run the below command to setup WSL, WSL2 Kernel Update

```
.\e2e.ps1 wsl
```

Output:

![image](https://user-images.githubusercontent.com/98005780/169040141-23e2e9f5-e0cd-4071-bcf7-4a93f8c25360.png)




### 2.4  Install Docker Desktop

Install Docker Desktop & Launch It 

**Installed Docker**


Output:

![image](https://user-images.githubusercontent.com/98005780/169044348-d0f94207-78ac-43e5-a9e5-a3cb7558be23.png)



### 2.5  Test Docker Setup

**Step: [2.5.1] Bash Setup**


Command:

```
.\e2e.ps1 bash-it
nix/assist.sh bash-setup

```

Output:

![image](https://user-images.githubusercontent.com/98005780/169050594-efdebec1-e8ed-4e28-b143-fe1464107be2.png)




**Step: [2.5.2] Docker hello-world**

Now , Open Git Bash command prompt and Run the below command


Command:

```
docker run --rm hello-world
```

Output:

![image](https://user-images.githubusercontent.com/98005780/169051734-efb6bfac-17b5-4489-a55f-f25b2b92218b.png)


**Step: [2.5.3] Docker speed-test**

**Check the Speed of the Internet using docker**

Command:

```
MSYS_NO_PATHCONV=1  docker run --rm rajasoun/speedtest:0.1.0 "/go/bin/speedtest-go"
```

Output:

![image](https://user-images.githubusercontent.com/98005780/169052584-696ac87c-3070-4252-a766-4b6c1a9515cb.png)



**Step: [2.5.4] Switch to Powershell**

Command:

```
exit
```

Output:

![image](https://user-images.githubusercontent.com/98005780/169052912-bbddc995-702c-46f3-9166-2be331bec9e3.png)


## 3. Test 

### 3.1 TDD Scripts 

**Step: [3.1.1] Workspace Tests**

Command:

```
.\e2e.ps1 apps-setup-test
```

Output:

![image](https://user-images.githubusercontent.com/98005780/169054173-71fd58d6-483f-402d-b220-f8a5956fe7e5.png)

![image](https://user-images.githubusercontent.com/98005780/169054454-6f552e44-b819-44ac-acc7-bf904a65de01.png)


**Switch to Elevated Previlage**

Command:

.\e2e.ps1 elevate

Output:

![image](https://user-images.githubusercontent.com/98005780/169056229-4703e96f-7869-4d7b-ad3e-8f75f35b1dd7.png)


In the New Elevated PowerShell run the below command as Administrator,

Command:

```
.\e2e.ps1 system-setup-test

```

Output:

![image](https://user-images.githubusercontent.com/98005780/169056819-cc6622ec-9c89-4081-88b7-bad372a8179d.png)




### 3.2 ATDD Scripts 

**Step: [3.2.1] Prerequisite Tests**

Command:

```
Invoke-Pester e2e.Tests.ps1 -Tag "prerequisite"  -Output Detailed
```

Output:

![image](https://user-images.githubusercontent.com/98005780/169058247-bbe3402e-dac1-4b14-bfe2-33b9348d7f5e.png)


Command:

```
Invoke-Pester e2e.Tests.ps1 -Tag "apps"   -Output Detailed
```

Output:

![image](https://user-images.githubusercontent.com/98005780/169058799-00ef8b03-1f97-4224-9093-46095b13fac1.png)


