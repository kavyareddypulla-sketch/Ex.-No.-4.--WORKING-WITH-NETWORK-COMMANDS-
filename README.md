## DATE: 04/12/2026
## NAME:- PULLA KAVYA
## REG NO:- 212225240110
# Ex.-No.-4.--WORKING-WITH-NETWORK-COMMANDS-
## AIM:

To write the python program for simulating ping command. 

## ALGORITHM: 

Step 1: start the program. 

Step 2: Include necessary package in java. 

Step 3: To create a process object p to implement the ping command. 

Step 4: declare one Buffered Reader stream class object. 

Step 5: Get the details of the server 

  5:1: length of the IP address. 

  5:2: time required to get the details. 

  5:3: send packets, receive packets and lost packets. 

  5.4: minimum, maximum and average times. 

Step 6: print the results. 

Step 7: Stop the program. 

## PROGRAM:
## SERVER
```

import socket

s = socket.socket()
s.connect(('localhost', 8000))

while True:
    ip = input("Enter the website you want to ping: ")

    if ip.lower() == 'exit':
        break

    s.send(ip.encode())

    print(s.recv(4096).decode())

s.close()

```

## CLIENT
```

import socket
import subprocess

s = socket.socket()
s.bind(('localhost', 8000))
s.listen(5)

print("Waiting for connection...")

c, addr = s.accept()
print("Connected:", addr)

while True:
    hostname = c.recv(1024).decode()

    if not hostname:
        break

    result = subprocess.run(
        ['ping', '-n', '4', hostname],
        capture_output=True,
        text=True
    )

    if result.returncode == 0:
        c.send(result.stdout.encode())
    else:
        c.send("Not Found".encode())

c.close()
s.close()

```

## OUTPUT
## SERVER

<img width="723" height="320" alt="image" src="https://github.com/user-attachments/assets/ff3ff15a-8b11-4b35-933b-cb8f007abe93" />

## CLIENT

<img width="771" height="187" alt="image" src="https://github.com/user-attachments/assets/e5849e6c-371f-4f8a-b594-a04ebff72397" />

## RESULT

Thus Execution of Network commands Performed
