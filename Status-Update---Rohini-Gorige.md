# Reset Windows:-
## win10x-onboard:
## Prerequisites
* Open PowerShell as current user.
* TIP: Search for ****Powershell ****in Windows Start Menu and open it.
## Check Windows Version
Check Windows 10 and Above

Get-ComputerInfo | select WindowsProductName, WindowsVersion
The output should contain one of the following

Windoes 10 Pro,
Windows 10 Enterprise and Education Edition
Windows 11
HyperV allows running Virtual Machine on Windows and its pre-requisites to run Docker

HyperV is supported only in above versions of Windows by default.

