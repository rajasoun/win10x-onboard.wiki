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

```
cd ~\workspace
```

Output:

<img width="423" alt="workspace 2" src="https://user-images.githubusercontent.com/102786626/167403771-911f3158-46d7-41be-b1ad-627426d424b4.PNG">

```
git clone https://github.com/rajasoun/win10x-onboard
```

Output:

![image](https://user-images.githubusercontent.com/102786626/167404036-335a01db-2ece-4c38-96f1-a2a87140167d.png)

```
cd win10x-onboard
```\
Output:

![image](https://user-images.githubusercontent.com/102786626/167404210-0b3189b1-1939-4a4c-8099-47fb662ba11c.png)


Invoke-Pester e2e.Tests.ps1 -Tag "prerequisite"  -Output Detailed
Invoke-Pester src\lib\Workspace.Tests.ps1 -Output Detailed
Invoke-Pester src\lib\Apps.Installer.Tests.ps1 -Output Detailed


## Test Setup

**Step: [1.2] Docker Test**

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



