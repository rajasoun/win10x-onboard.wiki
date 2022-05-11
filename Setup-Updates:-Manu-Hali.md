Environment: Windows 

Reference: [README](https://github.com/rajasoun/win10x-onboard/blob/main/README.md)


##  1. Prerequisites Checks 

**Step: [1.1] Windows Version**

Command Executed: 

```
Get-ComputerInfo | select WindowsProductName, WindowsVersion
```

Output:

![image](https://user-images.githubusercontent.com/94919578/167344239-0ff01712-6b84-4aaa-a662-a15ea6485ff7.png)


> Refer [uploading an image to GitHub Wiki](https://github.com/rajasoun/win10x-onboard/wiki/Help:-GitHub-Wiki#uploading-image-to-wiki)

**Step: [1.2] Hyper-V is Enabled**

command Executed:

```
systeminfo
```

output:

![image](https://user-images.githubusercontent.com/94919578/167387898-6b874cbe-9e7f-4fd0-8bf7-4f4e9b8ee6ec.png)


##  2. Setup

**Step: [2.1] Workspace & Applications**

command Executed:


```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope currentuser
iwr -useb https://raw.githubusercontent.com/rajasoun/win10x-onboard/main/e2e.ps1 | iex
cd ~\workspace
git clone https://github.com/rajasoun/win10x-onboard
cd win10x-onboard
```

output:


![image](https://user-images.githubusercontent.com/94919578/167784281-a1a6897d-45df-438d-9511-0f30b2b0baa9.png)



