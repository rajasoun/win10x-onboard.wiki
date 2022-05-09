## Prerequisites Checks 

**Step: [1.1] Windows Version**

Command Executed: 

```
Get-ComputerInfo | select WindowsProductName, WindowsVersion
```

Output:

<img width="445" alt="windows version" src="https://user-images.githubusercontent.com/102786626/167389714-3ba822b9-b110-40fe-9da7-19f8d7d1e5c8.PNG">

**Step: [1.2] HyperV is Enabled**

```
systeminfo
```

* If HyperV is Disable: 

Output:

<img width="577" alt="hyper v disable" src="https://user-images.githubusercontent.com/102786626/167389915-5613d485-f0ef-4c17-b098-d7edfcb45edb.PNG">

* If HyperV is Enable:

Output:

<img width="577" alt="HyperV enable" src="https://user-images.githubusercontent.com/102786626/167391129-786fd60a-94d8-4d40-a77e-286c18f2e277.PNG">

## Setup

**Step: [2.1] Workspace & Applications**

```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope currentuser
```

Output:

<img width="600" alt="workspace 1" src="https://user-images.githubusercontent.com/102786626/167391826-faaec586-2d48-42ec-bcff-dd8a76119ccd.PNG">

```
iwr -useb https://raw.githubusercontent.com/rajasoun/win10x-onboard/main/e2e.ps1 | iex
```

Output:

<img width="594" alt="123" src="https://user-images.githubusercontent.com/102786626/167414756-706c8840-a769-4151-b50a-6ad3a1ea1d1b.PNG">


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
Invoke-Pester e2e.Tests.ps1 -Tag "prerequisite"  -Output Detailed
```

Output: 

![image](https://user-images.githubusercontent.com/102786626/167415423-d6fa8618-aecc-4faa-8e05-af6371a4023b.png)


```
Invoke-Pester src\lib\Workspace.Tests.ps1 -Output Detailed
```

Output:

<img width="573" alt="21" src="https://user-images.githubusercontent.com/102786626/167415710-70609122-c19a-4494-b1ce-ee0460e0b642.PNG">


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

<img width="668" alt="111" src="https://user-images.githubusercontent.com/102786626/167418960-78181c3b-fdfc-4299-84dd-bd6e71ef35b0.PNG">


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

2. Bash Test: Check the Speed of the Internet using Bash Script

```
wget -O- -q https://raw.githubusercontent.com/rajasoun/aws-toolz/main/all-in-one/speed.sh | bash
```

## If we get an error as command not found :

Output:

<img width="474" alt="wget error" src="https://user-images.githubusercontent.com/102786626/167291490-e647867c-2568-40a0-97cd-bc6886b1a39b.PNG">

* Then download [wget.exe](https://eternallybored.org/misc/wget/) 

* Open file explorer - Program files - git - mingw64 - bin

* Open file explorer (open in new windows) - downloads - wget (right click on wget) ("cut" the file and paste it in the above opened window "bin"))

* Now open git bash command prompt and paste the below comment

```
wget --version
```

```
wget -O- -q https://raw.githubusercontent.com/rajasoun/aws-toolz/main/all-in-one/speed.sh | bash
```

Note: **This is based upon the internet speed of your broadband**

Output:

<img width="502" alt="wget resolution" src="https://user-images.githubusercontent.com/102786626/167293539-ee987588-3b91-47e1-9068-b9b02864407a.PNG">


## Test

**Step: [3.1] TDD Scripts**

```
Invoke-Pester src\lib\Workspace.Tests.ps1 -Output Detailed
```

Output:

<img width="746" alt="tdd1" src="https://user-images.githubusercontent.com/102786626/167422212-5db31246-4019-48e2-9035-4f44e6852e58.PNG">

```
Invoke-Pester src\lib\Apps.Installer.Tests.ps1 -Output Detailed
```

Output:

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

<img width="548" alt="attd11" src="https://user-images.githubusercontent.com/102786626/167426823-d6c6057e-f97a-45f8-b116-11af7ca4daa0.PNG">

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

