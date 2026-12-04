---
created: 2026-12-04
tags:
  - note
  - journal
  - cyberStuff
title: HackSmarter - Hunter
date: 2026-12-04T13:50:40.321Z
lastmod: 2026-12-04T14:14:21.027Z
---
link : https://www.hacksmarter.org/courses/19723a54-6e4b-410e-b9e3-371f702e0f5c/take\
Desc :

```
You are an operator for the **Hack Smarter Red Team**, currently conducting a black-box assessment on a client's external login portal. As part of the initial reconnaissance phase, our OSINT analysts have compiled a list of potential usernames.

You need to identify which one is a valid username for the web application.
```

a username.txt file is provided.

download the .ovpn file and connect to the network.\
We will have to use burp suite for this one so start it already.\
We know that it is a web challenge so we will access directly in our browser.

Go on burpsuite and press open browser . Access the site.\
![](/images/blog-ul-meu/static/Pasted%20image%2020261204155833.png)\
A basic login site is displayed.\
Press forget password.\
![](/images/blog-ul-meu/static/Pasted%20image%2020261204160042.png)\
enable the interceptor.\
![](/images/blog-ul-meu/static/Pasted%20image%2020261204160108.png)\
enter a random username and press send reset link\
![](/images/blog-ul-meu/static/Pasted%20image%2020261204160147.png)\
the request is intercepted , click it and press `ctrl + i` , this will send the request directly to the intruder\
![](/images/blog-ul-meu/static/Pasted%20image%2020261204160302.png)\
highlight your username and press the highlighted button, to add a payload.\
![](/images/blog-ul-meu/static/Pasted%20image%2020261204161025.png)\
in the left side panel, copy paste the wordlist we are given in the payload configuration section.and start the attack.\
![](/images/blog-ul-meu/static/Pasted%20image%2020261204160507.png)\
after that , in the new tab created press the three points to modify the seeting , and press `Response Recieved`\
![](/images/blog-ul-meu/static/Pasted%20image%2020261204160439.png)\
one request stands out being longer than the other , that one includes the username we are searching for.\
cool room.
