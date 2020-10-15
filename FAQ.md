### How can XSScope be used in Bug Hunting?
Simply copy and paste the generated XSS payloads into the vulnerable website. It couldn't be much easier. XSScope aims for all kinds of XSS (DOM, Stored, Reflected and Blind XSS).

### How good is the sustainability?
While sending the HTML payload to the victim, remember to keep ```xsscope.py``` running, otherwise the IP and Port (used for Portforwading) will be generated with a new one. If you want to rerun the script, be aware that you will lose the connections you currently/might have.

### Remote shell isn't working 
The SSH Service that XSScope uses, dynamically changes. Because of this reason, you have to manually change the URL Domain in **/config/tcpserver_domain.txt** with the new domain (please refer to [Wiki](https://github.com/kleiton0x00/XSScope/wiki/Installation#where-to-get-the-url-domain) to find the new URL domain), or you can rerun ```./setup.sh```

### Do I have to rerun XSScope if I want to apply changes in Agent Module Payload?
No, you don't need to. If you want to apply new changes to Agent Module Payload (xsscope.js), simply reopen Agent Module Tab, click the desired features and Build the payload again. This can be done without the need of closing the software and reopening it.