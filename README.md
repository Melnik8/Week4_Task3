# Week4_Task3
Task3

## Subtask 1: Intercepting.

Listing of the last POST and GET request including timestamps and port 
<img width="1709" height="265" alt="image" src="https://github.com/user-attachments/assets/02f88ecd-a131-4052-807f-fdcbad95f28d" />

Entire Edited POST request in Raw format
<img width="675" height="516" alt="image" src="https://github.com/user-attachments/assets/781839dd-2da0-44b5-9cc8-ec0e9c773d46" />

## Subtask 2: Repeater.

Looks like the cookie is generated based on how many seconds have passed since the beginning of the counting time. Simple calculation suggested that the counting should have started around 1970th and googling confirmed it. The number dvwaSession=1797904687 corresponds well with expected 1.7 billion of seconds that have passed since 1.01.1970. 
<img width="1349" height="814" alt="image" src="https://github.com/user-attachments/assets/c9b378ea-8150-446b-9220-e8183439091a" />

## Subtask 3: Intruder.

<img width="1850" height="599" alt="image" src="https://github.com/user-attachments/assets/6b216433-9001-4521-b910-effed6399bec" />

In Burp Suite in the **Logger** tab in Response tab for successful attacks on line 87 we can see a phrase "Welcome to the password protected area". For unsuccessful attempt the phrase is "Username and/or password incorrect."

Incorrect username/password example:
<img width="1517" height="432" alt="image" src="https://github.com/user-attachments/assets/cbbbce69-f0b7-4777-bfd0-77b235b0ba13" />

Correct login pairs:  
admin password
<img width="1517" height="432" alt="image" src="https://github.com/user-attachments/assets/bd3fcd43-60e5-426e-b572-4c1c27545d22" />
gordonb abc123
<img width="1493" height="345" alt="image" src="https://github.com/user-attachments/assets/9fc32143-1e1e-4bff-84b6-11fabe956a0a" />

## Subtask 4: Decoder.
URL Encoding
<img width="1766" height="625" alt="image" src="https://github.com/user-attachments/assets/d172f2e0-b7af-4588-b847-e272a2371dc0" />

HTML Encoding 
<img width="1766" height="625" alt="image" src="https://github.com/user-attachments/assets/328d1ded-fc62-46b9-9c8b-c487234e053e" />

Decoding using Smart Decoder
<img width="1766" height="625" alt="image" src="https://github.com/user-attachments/assets/7c9a2546-ed2e-433e-9ea2-3c8d48f1c70c" />


## Subtask 5: thc-hydra.

Start of brute forcing process: 21:30 (GMT UTC+0).  
<img width="1568" height="638" alt="image" src="https://github.com/user-attachments/assets/70fe8ed2-8a72-4523-b786-61d8d7f73004" />

Finished at 21:41 (GMT UTC+0).  
<img width="1322" height="314" alt="image" src="https://github.com/user-attachments/assets/3cb9c55c-07f0-4d5a-a63e-7aa1eb160103" />

Therefore the brute forcing process took 11 minutes. 

The full hydra command: 
```
docker run --network="host" vanhauser/hydra -V -f -I -l admin -x 1:4:a "http-get-form://localhost/vulnerabilities/brute/:username=^USER^&Ypassword=^PASS^&Login=Login:H=Cookie:PHPSESSID=ts272ljnubfca52qvedh77vvp2; security=low:F=Username and/or password incorrect." 
```


