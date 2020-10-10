# Installation

- Clone the github repository:  
```git clone https://github.com/kleiton0x00/XSScope.git```

- Change directory to XSScope folder:  
```cd XSScope```

- Make files executable:  
```chmod +x *```

- Run **setup.sh** script:
```./setup.sh```

- While running **setup.sh** you will face this:
```
[+] Ngrok installed.
[*] Setting up Ngrok Authtoken...
[?] Paste Ngrok Authtoken here:
```
### Where to get Ngrok Authtoken?
1. Go to [Ngrok website](https://ngrok.com)
2. Create a new account
3. Now Log In with the new account
4. Go to [Ngrok Dashboard](https://dashboard.ngrok.com/get-started/setup)
![ngrok_dashboard](https://i.imgur.com/pouH85X.png)
5. The selected text is your Ngrok Authtoken, copy it and paste into the terminal (setup.sh)  

- After Ngrok is successfully installed and configured, you will face this:  
```
[!] Setup status: [1/3]

[*] Setting up a TCP tunnel...
[?] From another Terminal, run this: ssh -R 80:localhost:1338 ssh.localhost.run
[?] Paste the URL domain here [e.x format: server-325234.localhost.run]:
```  
### Where to get the URL domain?
1. Open a new terminal and execute ```ssh -R 80:localhost:1338 ssh.localhost.run```
![localhost.run output](https://i.imgur.com/UiBGS0s.png)
2. The selected part is your URL domain (**Note:** remove the *http://* part on the URL, the rest of the URL is what we need)
3. In this case my URL domain is: ```nade-9a6fd9c4.localhost.run```
4. Paste the URL into **setup.sh**

- The third part of the setup requires only the Sudo password to download libraries and packages.
- Good, now you are ready to go.