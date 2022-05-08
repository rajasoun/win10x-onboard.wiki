# Prerequisites Checks

Environment: macOS

macOS Automated using [mac-onboard](https://github.com/rajasoun/mac-onboard) Repository

## Steps Executed

**Step: [2.1] Setup - Workspace**

Command Executed: 

<img width="577" alt="Screenshot 2022-05-08 at 8 32 13 AM" src="https://user-images.githubusercontent.com/102589729/167280084-b4450286-cfeb-4d12-a2d2-e41846f3759a.png">

Output:

<img width="722" alt="Screenshot 2022-05-08 at 8 40 18 AM" src="https://user-images.githubusercontent.com/102589729/167280105-aed26eaa-3ecf-4b43-997d-81c6012c4c8d.png">

# Docker Desktop 

Configuration:

<img width="722" alt="Screenshot 2022-05-08 at 8 32 43 AM" src="https://user-images.githubusercontent.com/102589729/167279982-9469e1e9-5fc6-494a-b596-92a3815a8490.png">

###  UPDATE - sun 8 may. 11.03
*Afert trying  at buildkit ==0 (False)--it worked. 

#### Again trying Buildkit ==1 (True ) It fails-
* Run command -`wget -O- -q https://raw.githubusercontent.com/rajasoun/common-lib/main/docker/clean.sh | bash `


<img width="570" alt="Screenshot 2022-05-08 at 10 56 49 AM" src="https://user-images.githubusercontent.com/102589729/167283553-58811b5d-3ea5-4b13-8a31-46d1bb8aec80.png">



* Change buildkit==true 

<img width="845" alt="Screenshot 2022-05-08 at 10 57 39 AM" src="https://user-images.githubusercontent.com/102589729/167283502-a3d758fa-55c2-44d6-9c6d-c8106ac8f762.png">

* Run Command - `docker run --rm  hello-world  `

<img width="845" alt="Screenshot 2022-05-08 at 10 59 37 AM" src="https://user-images.githubusercontent.com/102589729/167283468-885bacd0-19a0-4e21-99e3-b6fb2494a880.png">

* 
<img width="845" alt="Screenshot 2022-05-08 at 11 00 19 AM" src="https://user-images.githubusercontent.com/102589729/167283596-b9017d99-2d29-4522-9d98-68ce26e332ad.png">
* 
<img width="845" alt="Screenshot 2022-05-08 at 11 01 42 AM" src="https://user-images.githubusercontent.com/102589729/167283597-86c163b5-4e62-4c7e-8b39-d425a11c5e6b.png">




