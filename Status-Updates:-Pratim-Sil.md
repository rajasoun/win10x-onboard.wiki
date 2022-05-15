##  1. Prerequisites Checks 

**Step: [1.1] Windows Version**

command executed-

```
Get-ComputerInfo | select WindowsProductName, WindowsVersion
```
output - 

![Step 1 windows version](https://user-images.githubusercontent.com/98005780/168459799-e2fbf702-76e3-42f3-a11c-a74895ea52c2.PNG)


**Step 1.2  HyperV is Enabled**

command executed-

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



Step: [2.1.3] Applications Setup

command Executed:

    Invoke-Pester src\lib\Apps.Installer.Tests.ps1 -Output Detailed

Output:

![image](https://user-images.githubusercontent.com/98005780/168461992-2de5e7de-d232-4b34-a29b-405773ad37e4.PNG)



 
> Refer [uploading an image to GitHub Wiki](https://github.com/rajasoun/win10x-onboard/wiki/Help:-GitHub-Wiki#uploading-image-to-wiki)

