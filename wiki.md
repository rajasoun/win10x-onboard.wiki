## Prerequisites Checks 

**Step: [1.1] Windows Version**

Command Executed: 

```
Get-ComputerInfo | select WindowsProductName, WindowsVersion
```

Output:

<img width="445" alt="windows version" src="https://user-images.githubusercontent.com/102786626/167389714-3ba822b9-b110-40fe-9da7-19f8d7d1e5c8.PNG">

**Step: [1.2] HyperV is Enabled**

'''
systeminfo
'''

* If HyperV is Disable: 

<img width="577" alt="hyper v disable" src="https://user-images.githubusercontent.com/102786626/167389915-5613d485-f0ef-4c17-b098-d7edfcb45edb.PNG">

* If HyperV is Enable:

<img width="577" alt="HyperV enable" src="https://user-images.githubusercontent.com/102786626/167391129-786fd60a-94d8-4d40-a77e-286c18f2e277.PNG">

**Step: [2.1] Workspace & Applications**

Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope currentuser

<img width="600" alt="workspace 1" src="https://user-images.githubusercontent.com/102786626/167391826-faaec586-2d48-42ec-bcff-dd8a76119ccd.PNG">

iwr -useb https://raw.githubusercontent.com/rajasoun/win10x-onboard/main/e2e.ps1 | iex

cd ~\workspace

git clone https://github.com/rajasoun/win10x-onboard

cd win10x-onboard

Invoke-Pester e2e.Tests.ps1 -Tag "prerequisite"  -Output Detailed
Invoke-Pester src\lib\Workspace.Tests.ps1 -Output Detailed
Invoke-Pester src\lib\Apps.Installer.Tests.ps1 -Output Detailed