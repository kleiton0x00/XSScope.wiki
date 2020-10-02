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