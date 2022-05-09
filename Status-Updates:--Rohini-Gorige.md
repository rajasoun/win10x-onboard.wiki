Environment: Windows 

Reference: [README](https://github.com/rajasoun/win10x-onboard/blob/main/README.md)

# Test Setup

## Docker Test: 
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


