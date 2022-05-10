## Referring To [MAC-ONBOARD](https://github.com/rajasoun/mac-onboard)

## Prerequisites Checks 

**Step: [1.1] Windows Version**

Command Executed: 
### 1. Prerequisites Checks(without Downloading the Docker Desktop)
#### 1.1. Docker Decktop for MAC
In macOS Terminal Window, Run Prerequisites Checks for Docker Desktop Installation

`./assist.sh pre-checks`

* Output

<img width="561" alt="Screenshot 2022-05-09 at 7 03 55 PM" src="https://user-images.githubusercontent.com/102589729/167422394-f3aa30ab-6316-4e2a-9e86-993c4af6d35b.png">

#### 1.2. SpeedTest via Docker
In macOS Terminal Window, Run Prerequisites Checks for Docker

`./assist.sh speed-test`



* Output

<img width="561" alt="Screenshot 2022-05-09 at 7 04 31 PM" src="https://user-images.githubusercontent.com/102589729/167423685-d1f6f3bf-f5e4-4945-b6d0-a5fc1495e7a8.png">

#### 1. Prerequisites Checks(with the Docker Desktop)

#### * Downloading Docker 

<img width="561" alt="Screenshot 2022-05-09 at 7 19 18 PM" src="https://user-images.githubusercontent.com/102589729/167424736-0ff262f1-ffa3-447f-a754-b216df20bbef.png">

#### * Downloaded Docker

<img width="1297" alt="Screenshot 2022-05-09 at 8 14 07 PM" src="https://user-images.githubusercontent.com/102589729/167435346-739e4591-1803-4f3e-9baf-032f36a19e52.png">

###### * Changing the buildit == false

<img width="1297" alt="Screenshot 2022-05-09 at 8 37 38 PM" src="https://user-images.githubusercontent.com/102589729/167439944-094de445-ec00-4c07-9a7d-c93cbab42743.png">


#### *  Docker Decktop for MAC
In macOS Terminal Window, Run Prerequisites Checks for Docker Desktop Installation

`./assist.sh pre-checks`


<img width="609" alt="Screenshot 2022-05-09 at 8 43 52 PM" src="https://user-images.githubusercontent.com/102589729/167441556-722faf7f-0f99-4b39-a158-e07606d17797.png">


#### *  SpeedTest via Docker
In macOS Terminal Window, Run Prerequisites Checks for Docker

`./assist.sh speed-test`

<img width="609" alt="Screenshot 2022-05-09 at 8 49 15 PM" src="https://user-images.githubusercontent.com/102589729/167442226-26004ce3-0698-4e7b-b2cd-118f9f85aa4b.png">

### 2. Setup

#### 2.1 Workspace & Applications
In macOS Terminal Window, Run following commands for workspace setup

`mkdir workspace`
`cd workspace`


<img width="586" alt="Screenshot 2022-05-09 at 8 55 14 PM" src="https://user-images.githubusercontent.com/102589729/167443474-358f4092-e2a9-4b4d-876b-08393d7adcb8.png">

`git clone https://github.com/rajasoun/mac-onboard`

* ASKING TO INSTALL GIT

<img width="591" alt="Screenshot 2022-05-09 at 9 03 59 PM" src="https://user-images.githubusercontent.com/102589729/167445192-8b7bc009-12c2-48ea-8a37-043dbee6313e.png">


* Command run  

`git clone https://github.com/rajasoun/mac-onboard`

`cd workspace`

<img width="591" alt="Screenshot 2022-05-09 at 9 18 29 PM" src="https://user-images.githubusercontent.com/102589729/167451793-1f99ed88-2ae9-48ac-a126-94685797e46e.png">


#### 2.2 TEARDOWN 

* command 

`./assist.sh teardown`


<img width="591" alt="Screenshot 2022-05-09 at 10 48 28 PM" src="https://user-images.githubusercontent.com/102589729/167463257-c2b53d7d-5274-410b-814b-1995bdba9d51.png">


#### SETUP 2.3

* command 

`./assist.sh setup`


<img width="591" alt="Screenshot 2022-05-09 at 11 00 48 PM" src="https://user-images.githubusercontent.com/102589729/167465051-fecdd213-6b4c-4348-8b0e-4a7fff7e3d27.png">

* command 

`./assist.sh test` 

<img width="591" alt="Screenshot 2022-05-09 at 11 03 46 PM" src="https://user-images.githubusercontent.com/102589729/167465510-12e20a4b-9828-4df3-aa89-3a939b8930db.png">

* home brew path set command - **MANUAL STEPS**

`echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/air-mac/.zprofile`

`eval "$(/opt/homebrew/bin/brew shellenv)"`


<img width="591" alt="Screenshot 2022-05-09 at 11 05 09 PM" src="https://user-images.githubusercontent.com/102589729/167466026-51391f5e-f731-4c8c-822a-181c8c6a41f3.png">


* Again run  

`./assist.sh test `

<img width="591" alt="Screenshot 2022-05-09 at 11 08 45 PM" src="https://user-images.githubusercontent.com/102589729/167466215-08717eb1-7c3b-468c-89a3-ce480ffcd4d5.png">


* Installing wget  **manual steps**

`brew install wget` 

* Again run  **manual steps**

`./assist.sh test `

<img width="591" alt="Screenshot 2022-05-09 at 11 12 07 PM" src="https://user-images.githubusercontent.com/102589729/167468540-ed465c00-c074-4472-9bb1-6351034e9165.png">


`./assist.sh setup `

<img width="591" alt="Screenshot 2022-05-09 at 11 22 41 PM" src="https://user-images.githubusercontent.com/102589729/167468616-cbcde0b4-44f8-442a-929b-696b4e1b9d39.png">


### 3 .TEST FINAL 

* 3.1 End to end command 

`./assist.sh test` 

<img width="591" alt="Screenshot 2022-05-09 at 11 25 05 PM" src="https://user-images.githubusercontent.com/102589729/167468931-2fda78ff-54fa-4f40-b056-5229ff5b3b66.png">

* 3.2 Sharing  Test output 

* 3.2.1 `script log.txt ./assist.sh teardown`

<img width="591" alt="Screenshot 2022-05-09 at 11 52 46 PM" src="https://user-images.githubusercontent.com/102589729/167473648-ed15885a-ed7a-469c-88e0-c8fee370e180.png">

* 3.2.2 `script log.txt ./assist.sh setup`

<img width="591" alt="Screenshot 2022-05-09 at 11 51 32 PM" src="https://user-images.githubusercontent.com/102589729/167473905-698cb0b7-de52-4cff-a061-575e43cd1a67.png">

* 3.2.3 `script log.txt ./assist.sh test `

<img width="591" alt="Screenshot 2022-05-09 at 11 51 17 PM" src="https://user-images.githubusercontent.com/102589729/167474046-a96db6d4-1317-4ff1-bafa-e55d9f724a34.png">

* 3.2.3 `script log.txt ./assist.sh pre-checks`

<img width="591" alt="Screenshot 2022-05-09 at 11 51 02 PM" src="https://user-images.githubusercontent.com/102589729/167474150-3f4b73d7-6693-4d11-bac0-0806dbacf4e0.png">


* 3.2.4 `script log.txt ./assist.sh speed-test`

<img width="591" alt="Screenshot 2022-05-09 at 11 50 42 PM" src="https://user-images.githubusercontent.com/102589729/167474265-a5e72897-082a-45f5-b930-353686753df2.png">

* 3.2.4. ` script log.txt ./assist.sh check`

<img width="591" alt="Screenshot 2022-05-09 at 11 53 11 PM" src="https://user-images.githubusercontent.com/102589729/167474442-e027c451-dbdd-41cf-b425-f8431eba509b.png">


#  AWS - COST - HUB  Referring to  [AWS-COST-HUB README.md](https://github.com/rajasoun/aws-cost-hub/blob/main/README.md)

### 1. Pre-Requisites

` wget -O- -q https://raw.githubusercontent.com/rajasoun/aws-toolz/main/all-in-one/speed.sh | bash`



<img width="591" alt="Screenshot 2022-05-10 at 12 17 37 AM" src="https://user-images.githubusercontent.com/102589729/167477033-4225753e-2cea-4271-9be1-7834f8f22615.png">


### 2. DEVELOPNMENT SETUP  

* Open Terminal .
* Clone Repo 

 ``` git clone https://github.com/rajasoun/aws-cost-hub
 cd aws-cost-hub
 code .
```

<img width="591" alt="Screenshot 2022-05-10 at 12 27 18 AM" src="https://user-images.githubusercontent.com/102589729/167479122-3a4bb53b-7ee7-410e-9e7d-3eb4617e845a.png">

<img width="578" alt="Screenshot 2022-05-10 at 12 30 09 AM" src="https://user-images.githubusercontent.com/102589729/167479138-cc77b09e-64e7-43aa-8ef3-ca6eb066bf71.png">


* Command run `/workspaces/tests/system/e2e_tests.sh` in the VSCODE terminal .

<img width="868" alt="Screenshot 2022-05-10 at 12 44 05 AM" src="https://user-images.githubusercontent.com/102589729/167481403-33048561-6715-4b7c-bafe-f6e682cfaffe.png">

* command run ` ci-cd config-prerequisite  ` In vs code terminal

 
<img width="584" alt="Screenshot 2022-05-10 at 12 46 40 AM" src="https://user-images.githubusercontent.com/102589729/167481779-29b5825b-e15b-47d5-bd94-c4ca0f20fe84.png">

### 3 Configure gpg, pass and aws-vault

* 3.1 command Run ` generate_gpg_keys` 

<img width="584" alt="Screenshot 2022-05-10 at 12 54 18 AM" src="https://user-images.githubusercontent.com/102589729/167483549-cba41092-1de5-4710-9f3e-464f13de24ad.png">

* 3.2  command run  

 ```
$ gpg2 --list-keys
$ init_pass_store

```

<img width="584" alt="Screenshot 2022-05-10 at 12 55 04 AM" src="https://user-images.githubusercontent.com/102589729/167483728-f57f5ffa-570e-40cb-86b2-7cb21b1fa4f3.png">


* 3.3 Configure aws-vault through wrapper  command run - `$ aws-env`

<img width="584" alt="Screenshot 2022-05-10 at 1 09 47 AM" src="https://user-images.githubusercontent.com/102589729/167485261-18cb6e06-295f-4aa2-9737-8a3526019a91.png">








