## Doing again After reseting the Mac (including all files and setting removal )
# following https://github.com/rajasoun/aws-cost-hub  Readme.md 

## Pre-Requisites
### Refer to win10x-onboard
* I have configured it ,attached wiki [link](https://github.com/Ajithksin/Aws-cost-hub-wiki-onboard.wiki.git)
### In Git Bash Shell on Windows or in Mac Terminal Window
* pasted this wget -O- -q https://raw.githubusercontent.com/rajasoun/aws-toolz/main/all-in-one/speed.sh | bash  in the terminal .
##### output 
<img width="577" alt="Screenshot 2022-05-05 at 12 43 41 AM" src="https://user-images.githubusercontent.com/102589729/166809027-a1aabad2-d0e9-4853-9294-8bab8ae59637.png">

[Raja]
Pls. check if Docker is Installed and It is Running. 

### Update
* started the docker  image attached -
<img width="575" alt="Screenshot 2022-05-05 at 12 35 24 PM" src="https://user-images.githubusercontent.com/102589729/166877605-d244a47e-fb05-4d02-bf0a-6ea7b38d3f80.png">



## Development Setup
### Open Terminal Window
* open terminal 
#### Clone repo
* Pasted the command in the terminal  one by one 
### **update** 

* continue the process . [**image attached**] - 
<img width="577" alt="Screenshot 2022-05-05 at 12 50 15 AM" src="https://user-images.githubusercontent.com/102589729/166877772-0ff5c884-be23-4565-8a7f-62d1f8398dde.png">

* old Image Attached
 
<img width="577" alt="Screenshot 2022-05-05 at 12 50 15 AM" src="https://user-images.githubusercontent.com/102589729/166810150-566be9fd-5461-48f0-b6b2-cb91f6dfff5b.png">

#### Click on green button .
* clicked on it and started the reopen container (after running for few times )
* it throw the error 
### **Update**
##### same error repeats [image attached]
<img width="575" alt="Screenshot 2022-05-05 at 12 38 14 PM" src="https://user-images.githubusercontent.com/102589729/166878517-f3745823-0403-4f6e-8359-10b187282062.png">



##### Error old image Attached 

<img width="577" alt="Screenshot 2022-05-05 at 12 55 35 AM" src="https://user-images.githubusercontent.com/102589729/166810823-af70b245-e793-4b6b-a9b3-b37c9d2d9841.png">

##### error message---
 
 Command failed: /private/var/folders/ff/dvmhfksd0ylgj3bx1_6kl2g40000gn/T/AppTranslocation/08F358ED-4D8C-4764-A57D-748005795332/d/Visual Studio Code.app/Contents/MacOS/Electron /Users/ajitkumar/.vscode/extensions/ms-vscode-remote.remote-containers-0.231.6/dist/spec-node/devContainersSpecCLI.js up --container-data-folder .vscode-server/data/Machine --container-system-data-folder /var/vscode-server --workspace-folder /Users/ajitkumar/aws-cost-hub --workspace-mount-consistency cached --id-label vsch.local.folder=/Users/ajitkumar/aws-cost-hub --id-label vsch.quality=stable --log-level debug --config /Users/ajitkumar/aws-cost-hub/.devcontainer/devcontainer.json --mount type=volume,source=vscode,target=/vscode,external=true --skip-post-create --update-remote-user-uid-default on --mount-workspace-git-root true