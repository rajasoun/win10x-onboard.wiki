## Referring To [MAC-ONBOARD](https://github.com/rajasoun/mac-onboard)

## Prerequisites Checks 

**STEP 1.1 Workspace**

```
mkdir workspace
cd workspace
```


<img width="586" alt="Screenshot 2022-05-09 at 8 55 14 PM" src="https://user-images.githubusercontent.com/102589729/167443474-358f4092-e2a9-4b4d-876b-08393d7adcb8.png">


```
git clone https://github.com/rajasoun/mac-onboard
```

* ASKING TO INSTALL GIT

<img width="591" alt="Screenshot 2022-05-09 at 9 03 59 PM" src="https://user-images.githubusercontent.com/102589729/167445192-8b7bc009-12c2-48ea-8a37-043dbee6313e.png">


* Command run  

```
git clone https://github.com/rajasoun/mac-onboard
cd workspace
```

<img width="591" alt="Screenshot 2022-05-09 at 9 18 29 PM" src="https://user-images.githubusercontent.com/102589729/167451793-1f99ed88-2ae9-48ac-a126-94685797e46e.png">

**Step 2.1 Docker Decktop for MAC ( without docker )** 
In macOS Terminal Window, Run Prerequisites Checks for Docker Desktop Installation

`./assist.sh pre-checks`

* Output

<img width="561" alt="Screenshot 2022-05-09 at 7 03 55 PM" src="https://user-images.githubusercontent.com/102589729/167422394-f3aa30ab-6316-4e2a-9e86-993c4af6d35b.png">

**command** 

```
./assist.sh speed-test
```

* Output

<img width="561" alt="Screenshot 2022-05-09 at 7 04 31 PM" src="https://user-images.githubusercontent.com/102589729/167423685-d1f6f3bf-f5e4-4945-b6d0-a5fc1495e7a8.png">

**Step 1.2.2 Docker Desktop for MAC ( with docker )** 

**Downloading Docker** 

<img width="561" alt="Screenshot 2022-05-09 at 7 19 18 PM" src="https://user-images.githubusercontent.com/102589729/167424736-0ff262f1-ffa3-447f-a754-b216df20bbef.png">

**Downloaded Docker**

<img width="1297" alt="Screenshot 2022-05-09 at 8 14 07 PM" src="https://user-images.githubusercontent.com/102589729/167435346-739e4591-1803-4f3e-9baf-032f36a19e52.png">

**Changing the buildit == false**

* output

<img width="1297" alt="Screenshot 2022-05-09 at 8 37 38 PM" src="https://user-images.githubusercontent.com/102589729/167439944-094de445-ec00-4c07-9a7d-c93cbab42743.png">


**command**

```
./assist.sh pre-checks
```

<img width="584" alt="Screenshot 2022-05-10 at 12 30 17 PM" src="https://user-images.githubusercontent.com/102589729/167567871-5e978380-4e26-47dd-9d9c-9675ca010702.png">



**SpeedTest via Docker**

```
./assist.sh speed-test
```

<img width="584" alt="Screenshot 2022-05-10 at 12 32 50 PM" src="https://user-images.githubusercontent.com/102589729/167568049-bd19f3d8-ab9c-48cc-9918-173158a63142.png">

**STEP 2. Setup**

**2.1 TEARDOWN** 

* command 

`./assist.sh teardown`


<img width="584" alt="Screenshot 2022-05-10 at 12 39 03 PM" src="https://user-images.githubusercontent.com/102589729/167569640-4c855053-8523-42d5-9009-e17fb31b18f9.png">



**2.2 SETUP** 

* command 

`./assist.sh setup`

<img width="584" alt="Screenshot 2022-05-10 at 12 44 30 PM" src="https://user-images.githubusercontent.com/102589729/167570939-5f3f5d70-ec2e-41b5-bcbd-a7b3d41b1d88.png">


* home brew path set command - **MANUAL STEPS**

```
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/air-mac/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

<img width="584" alt="Screenshot 2022-05-10 at 12 46 59 PM" src="https://user-images.githubusercontent.com/102589729/167571455-940a04c1-b23b-440d-8e05-9d106d11474e.png">


**STEP 3 TEST**  

`./assist.sh test `

<img width="584" alt="Screenshot 2022-05-10 at 12 49 40 PM" src="https://user-images.githubusercontent.com/102589729/167571720-48203ad5-f7bc-4975-be69-ce7156c9c2c7.png">


**3.2 Sharing  Test output**

* 3.2.1 
```
script log.txt ./assist.sh teardown
```

<img width="584" alt="Screenshot 2022-05-10 at 12 57 22 PM" src="https://user-images.githubusercontent.com/102589729/167573108-2f8411a5-ca8e-4e35-948a-fd24858bfe56.png">


* 3.2.2 
```script log.txt ./assist.sh setup
```
<img width="584" alt="Screenshot 2022-05-10 at 1 10 27 PM" src="https://user-images.githubusercontent.com/102589729/167575501-9687f333-4e39-421d-bc40-1ee70a5b7462.png">


* 3.2.3 `script log.txt ./assist.sh test `
<img width="584" alt="Screenshot 2022-05-10 at 1 12 17 PM" src="https://user-images.githubusercontent.com/102589729/167576074-b779686c-4167-4421-b2fa-12e8f3fdf3c2.png">

* 3.2.3 `script log.txt ./assist.sh pre-checks`

<img width="584" alt="Screenshot 2022-05-10 at 1 14 39 PM" src="https://user-images.githubusercontent.com/102589729/167576524-5d6015e0-67ac-4d46-80c2-b586c29f7f52.png">



* 3.2.4 `script log.txt ./assist.sh speed-test`

<img width="584" alt="Screenshot 2022-05-10 at 1 17 19 PM" src="https://user-images.githubusercontent.com/102589729/167576807-f518cb72-be13-415a-ab7b-f0d1ac67e656.png">


* 3.2.4. ` script log.txt ./assist.sh check`

<img width="584" alt="Screenshot 2022-05-10 at 1 18 42 PM" src="https://user-images.githubusercontent.com/102589729/167576884-250c16d6-c2af-4c98-bdd6-42c9b6ed43ae.png">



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








