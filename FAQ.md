### How can XSScope be used in Bug Hunting?
Simply copy and paste the generated XSS payloads into the vulnerable website. It couldn't be much easier. XSScope aims for all kinds of XSS (DOM, Stored, Reflected and Blind XSS).

### How good is the sustainability?
While sending the HTML payload to the victim, remember to keep ```xsscope.py``` running, otherwise the IP and Port (used for Portforwading) will be generated with a new one. If you want to rerun the script, be aware that you will lose the connections you currently/might have.