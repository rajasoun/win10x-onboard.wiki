## Environment: Windows 

Reference: [README](https://github.com/rajasoun/win10x-onboard/blob/main/README.md)

## 1. Prerequisites Checks 

**Step: [1.1] Windows Version**

Command:
```
Get-ComputerInfo | select WindowsProductName, WindowsVersion
```
Output:

![image](https://user-images.githubusercontent.com/98005780/168585880-fb46a496-b2ee-46bf-a644-b7b7ae9ed091.png)



**Step: [1.2] Hyper-V is Enabled**

Command:

```
systeminfo /fo csv | ConvertFrom-Csv | select OS*, System*, Hotfix*,Hyper-V* | Format-List

```
Output:

![image](https://user-images.githubusercontent.com/98005780/168586155-447a64ed-f190-421b-89ef-a4061f3ebe80.png)


## 2. Setup

### 2.1 Workspace & Applications

**Step: [2.1.1] Workspace**

Command:

```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope currentuser
```

Output:

![image](https://user-images.githubusercontent.com/98005780/168586541-e82c40de-2a48-4971-9733-5a7aeac05596.png)


Command:

```
iwr -useb https://raw.githubusercontent.com/rajasoun/win10x-onboard/main/e2e.ps1 | iex
```

Output:

![image](https://user-images.githubusercontent.com/98005780/168586927-4545c2ce-78e8-4f62-bb9a-360bd0fb8558.png)


Command:

```
cd ~\workspace
```

Output:

![image](https://user-images.githubusercontent.com/98005780/168587410-764bda1d-061e-4e3a-a359-5b089f1c9f9c.png)



Command:

```
git clone https://github.com/rajasoun/win10x-onboard
```

Output:

![image](https://user-images.githubusercontent.com/98005780/168588109-08870b8b-ab7e-4c1a-b6fd-4c2f9fbeb6f4.PNG)


Command:

```
cd win10x-onboard
```

Output:

![image](https://user-images.githubusercontent.com/98005780/168588491-ebd61015-0175-4775-beb2-9b7d846193a5.png)


Command:

```
Invoke-Pester src\lib\Workspace.Tests.ps1 -Output Detailed
```

Output:

![image](https://user-images.githubusercontent.com/98005780/168589072-4855b627-92a1-4296-9688-5cefe32330e8.png)

![image](https://user-images.githubusercontent.com/98005780/168589306-a932f0a2-3fc3-4f6f-944d-6e87eafd4d5f.png)



**Step: [2.1.2] Applications Setup**

Command:

```
.\e2e.ps1 apps
```

Output:

![image](https://user-images.githubusercontent.com/98005780/168591031-509a3803-3525-4293-9331-fbb56d6f52af.png)

![image](https://user-images.githubusercontent.com/98005780/168591230-0cf24999-4695-48ed-8622-42097d843122.png)




**Step: [2.1.3] Check Applications Setup**

Command:

```
.\e2e.ps1 apps-setup-test
```

Output:

![image](https://user-images.githubusercontent.com/98005780/168593294-a84629ff-9f7e-4fa5-9ea2-c6cb3c44e6d5.png)


### 2.2 HyperV

**Step: [2.2.1] Enable HyperV**


**1. In PowerShell window Run following commands following commands to setup HyperV.** 

First, Switch to Elevated Privilege, 

command:

```
.\e2e.ps1 elevate
```

output:

![image](https://user-images.githubusercontent.com/98005780/168749947-abcd8e07-40b1-4c00-9195-ee0c04da85d0.png)


Now, In the New Elevated PowerShell as Administrator Execute the command below


command:


```
.\e2e.ps1 hyperv
```

output:

![image](https://user-images.githubusercontent.com/98005780/168750330-257bee91-9be9-4285-ae25-1844ec70a6d1.png)

Restart Your computer

--------------------------------------------------------------------------------------------------------------------

**2. After Restarting Windows, search for Turn Windows features on or off in the Start Menu search bar and open it.**

![image](https://user-images.githubusercontent.com/94919578/168418822-e423d865-cc27-4ae9-9c27-2dd12d615d4d.png)



**3. In the Windows Features , Please check the check boxes before ```Hyper-V```, ```Virtual Machine Platform``` and ```Windows Hypervisor Platform``` (Highlighted in below image) . Then click OK. This will also take some time.**


![image](https://user-images.githubusercontent.com/98005780/168799046-81f467c2-9a70-41b3-ac37-eeffcb4c32b5.png)

Now, Restart is necessary.


### 2.3 WSL2 & Kernel Update

**Step: [2.3] WSL2 & Kernel Update**

**In PowerShell window Run following commands following commands to setup WSL, WSL2 Kernel Update**

Switch to Elevated Previlage

command:

```
.\e2e.ps1 elevate

```

Output:

![image](https://user-images.githubusercontent.com/98005780/168800794-befa6e21-948c-4c26-b0c4-8d7f6c2e3f1c.png)


Now, In the New Elevated Powershell as Administrator Run the below command to setup WSL, WSL2 Kernel Update

```
.\e2e.ps1 wsl
```

output:

![image](https://user-images.githubusercontent.com/98005780/168801957-bf70c43c-da6e-4dc0-84c7-908d53ec95fa.png)



### 2.4  Install Docker Desktop

Install Docker Desktop & Launch It 

**Installed Docker**


Output:

![image](https://user-images.githubusercontent.com/98005780/168803277-abe5919b-e5d9-4462-822a-bae9c3112450.png)



### 2.5  Test Docker Setup

**Step: [2.5.1] Bash Setup**

Command:

```
.\e2e.ps1 bash-it
nix/assist.sh bash-setup
```


**Step: [2.5.2] Docker hello-world**

Now , Open Git Bash command prompt and Run the below command


Command:

```
docker run --rm hello-world
```

Output:

![image](https://user-images.githubusercontent.com/98005780/168805603-a47aed32-2ead-4a17-9675-daa5bb644127.png)


**Step: [2.5.3] Docker speed-test**

**Check the Speed of the Internet using docker**

Command:

```
MSYS_NO_PATHCONV=1  docker run --rm rajasoun/speedtest:0.1.0 "/go/bin/speedtest-go"
```

Output:

![image](https://user-images.githubusercontent.com/98005780/168806312-a86df61d-6c96-4ea0-b3ba-3213e0bfbae4.png)



**Step: [2.5.4] Switch to Powershell**

Command:

```
exit
```

Output:



## 3. Test 

### 3.1 TDD Scripts 

**Step: [3.1.1] Workspace Tests**

Command:

```
.\e2e.ps1 apps-setup-test
```

Output:

![image](https://user-images.githubusercontent.com/98005780/168807162-e79c0b75-5dba-4644-8365-c3f14f682308.png)



**Step: [3.1.2] Application Tests**

After executing the below command it will Switch to Elevated Previlage

Command:

```
.\e2e.ps1 elevate
```


In the New Elevated PowerShell run the below command as Administrator


```
.\e2e.ps1 system-setup-test

```

Output:


![image](https://user-images.githubusercontent.com/98005780/168808428-f6d964bf-8058-4de3-a8d7-0c887802ca13.png)




### 3.2 ATDD Scripts 

**Step: [3.2.1] Prerequisite Tests**

Command:

```
Invoke-Pester e2e.Tests.ps1 -Tag "prerequisite"  -Output Detailed
```

Output:

![image](https://user-images.githubusercontent.com/98005780/168808812-b4ad2122-4dfc-4566-920e-025a97257d20.png)


Command:

```
Invoke-Pester e2e.Tests.ps1 -Tag "apps"   -Output Detailed
```

Output:

![image](https://user-images.githubusercontent.com/98005780/168809097-bd58d6b2-4919-4e49-be7c-d00c7e3627f7.png)


