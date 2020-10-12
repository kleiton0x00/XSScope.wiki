## Usage 1 - Hijack other's webcam and keyboard
- Run xsscope.py by executing:  
```python3 xsscope.py```
- Send the generated ```.html``` file to the victim and wait for him/her to open the HTML file.  
- The logs are stored into Xsscope Folder.

## Usage 2 - Hunting for XSS in Bug Bounty
- Run xsscope.py by executing:  
```python3 xsscope.py```
- Go to "XSS Build"
- Copy the payloads and use them in websites and hopefully get a XSS.
- (Optional) If you want to save all payloads as an intruder file, click Main -> Save as intruder

## Usage 3 - Attack end-users from a vulnerable Website
- Run xsscope.py by executing:  
```python3 xsscope.py```
- Go to "Add HTML code"
- Choose a pregenerated HTML codes from software, or add your own HTML code.
- Click "Apply Code" when you finish.
- Go to XSS Payloads (inside "Add HTML code" window)
- Try 1 of our 10 payloads, or make your own, and paste it on the website.

## Usage 4 - Execute Remote Javascript Code into the victim's browser  
- Run xsscope.py by executing:  
```python3 xsscope.py```
- Go to Reverse Shell
- On the terminal, copy the generated Payload and use it as a XSS payload
- If payload successfully triggers, a new session will open.
### Command examples:
```alert(1)```  
```prompt('js code execution by xsscope')```  
```open('https://website.com')```  
```document.querySelector('.title').textContent = 'Injected by XSScope'```  //This changes the title of the website  
```document.getElementsByTagName("img")[0].src = "https://website.com/image.png";```  //This changes an image in the website  
- and so on... you can use any javascript code you want to be executed