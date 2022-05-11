## Referring To [MAC-ONBOARD](https://github.com/rajasoun/mac-onboard)

## Prerequisites Checks 

**STEP: [1.1] Workspace**

Command Executed:

```
mkdir workspace
cd workspace
```

Output:

<img width="584" alt="Screenshot 2022-05-11 at 11 53 15 AM" src="https://user-images.githubusercontent.com/102589729/167796949-b93b03b4-2468-428c-8d4a-8e7ba51d91f5.png">


Command Executed:

```
git clone https://github.com/rajasoun/mac-onboard
```

ASKING TO INSTALL GIT:


<img width="591" alt="Screenshot 2022-05-09 at 9 03 59 PM" src="https://user-images.githubusercontent.com/102589729/167445192-8b7bc009-12c2-48ea-8a37-043dbee6313e.png">

Command Executed:  

```
git clone https://github.com/rajasoun/mac-onboard
cd workspace
```

Output:

<img width="591" alt="Screenshot 2022-05-09 at 9 18 29 PM" src="https://user-images.githubusercontent.com/102589729/167451793-1f99ed88-2ae9-48ac-a126-94685797e46e.png">


**Step: [1.2] Docker Desktop for MAC** 

**Downloading Docker** 

Output:

<img width="561" alt="Screenshot 2022-05-09 at 7 19 18 PM" src="https://user-images.githubusercontent.com/102589729/167424736-0ff262f1-ffa3-447f-a754-b216df20bbef.png">

**Downloaded Docker**

Output:

<img width="1297" alt="Screenshot 2022-05-09 at 8 14 07 PM" src="https://user-images.githubusercontent.com/102589729/167435346-739e4591-1803-4f3e-9baf-032f36a19e52.png">

**Changing the buildkit == false**

Output:

<img width="1297" alt="Screenshot 2022-05-09 at 8 37 38 PM" src="https://user-images.githubusercontent.com/102589729/167439944-094de445-ec00-4c07-9a7d-c93cbab42743.png">

Command Executed:

```
./assist.sh pre-checks
```
Output:

<img width="584" alt="Screenshot 2022-05-10 at 12 30 17 PM" src="https://user-images.githubusercontent.com/102589729/167567871-5e978380-4e26-47dd-9d9c-9675ca010702.png">

**STEP: [1.3] SpeedTest via Docker**

Command Executed:

```
./assist.sh speed-test
```

Output:

<img width="584" alt="Screenshot 2022-05-10 at 12 32 50 PM" src="https://user-images.githubusercontent.com/102589729/167568049-bd19f3d8-ab9c-48cc-9918-173158a63142.png">

**STEP: [2] Setup**

**STEP: [2.1] TEARDOWN** 

Command Executed:

```
./assist.sh teardown
```

Output:

<img width="584" alt="Screenshot 2022-05-10 at 12 39 03 PM" src="https://user-images.githubusercontent.com/102589729/167569640-4c855053-8523-42d5-9009-e17fb31b18f9.png">

**STEP: [2.2] SETUP** 

Command Executed:

```
./assist.sh setup
```

Output:

<img width="584" alt="Screenshot 2022-05-10 at 12 44 30 PM" src="https://user-images.githubusercontent.com/102589729/167570939-5f3f5d70-ec2e-41b5-bcbd-a7b3d41b1d88.png">


**STEP: [3] TEST**  

Command Executed:

```
./assist.sh test
```

Output:

<img width="584" alt="Screenshot 2022-05-10 at 12 49 40 PM" src="https://user-images.githubusercontent.com/102589729/167571720-48203ad5-f7bc-4975-be69-ce7156c9c2c7.png">


**STEP: [3.2] Sharing  Test output**

Command Executed:

```
script log.txt ./assist.sh teardown
```

Output:

<img width="584" alt="Screenshot 2022-05-10 at 12 57 22 PM" src="https://user-images.githubusercontent.com/102589729/167573108-2f8411a5-ca8e-4e35-948a-fd24858bfe56.png">

Command Executed:

```
script log.txt ./assist.sh setup
```

Output:

<img width="584" alt="Screenshot 2022-05-10 at 1 10 27 PM" src="https://user-images.githubusercontent.com/102589729/167575501-9687f333-4e39-421d-bc40-1ee70a5b7462.png">

Command Executed: 

```
script log.txt ./assist.sh test
```

Output:

<img width="584" alt="Screenshot 2022-05-10 at 1 12 17 PM" src="https://user-images.githubusercontent.com/102589729/167576074-b779686c-4167-4421-b2fa-12e8f3fdf3c2.png">

Command Executed:

```
script log.txt ./assist.sh pre-checks
```

Output:

<img width="584" alt="Screenshot 2022-05-10 at 1 14 39 PM" src="https://user-images.githubusercontent.com/102589729/167576524-5d6015e0-67ac-4d46-80c2-b586c29f7f52.png">

Command Executed:

```
script log.txt ./assist.sh speed-test
```

Output: 

<img width="584" alt="Screenshot 2022-05-10 at 1 17 19 PM" src="https://user-images.githubusercontent.com/102589729/167576807-f518cb72-be13-415a-ab7b-f0d1ac67e656.png">

Command Executed:

``` 
script log.txt ./assist.sh check
```

Output:

<img width="584" alt="Screenshot 2022-05-10 at 1 18 42 PM" src="https://user-images.githubusercontent.com/102589729/167576884-250c16d6-c2af-4c98-bdd6-42c9b6ed43ae.png">





