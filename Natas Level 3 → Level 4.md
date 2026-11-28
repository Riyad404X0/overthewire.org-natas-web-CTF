# overthewire.org-natas-web-CTF
# CTF Name : overthewire.org | natas
# Category : web exploitation
# Challenge Name : Natas Level 2 → Level 3
# Description
Username: natas4
URL:      http://natas4.natas.labs.overthewire.org
# get flag
when we open this webpage they said Access disallowed. You are visiting from "http://natas4.natas.labs.overthewire.org/index.php" while authorized users should come only from "http://natas5.natas.labs.overthewire.org/" and we need to Change our form http://natas5.natas.labs.overthewire.org/ to get access 
<img width="1599" height="775" alt="1" src="https://github.com/user-attachments/assets/3aaa7b2f-4f1e-4ace-b7f2-1911b74dec8d" />
open burp suite and goes to our http request and send it to repeater 
<img width="1599" height="863" alt="2" src="https://github.com/user-attachments/assets/c1fe9532-9cef-4d6f-acc3-7ee6209ad3d2" />
and we need to change Referer 
Referer is Reference header in requests to create an HTTP address for the page (URL) from which the request came, whether from the current tab or from new sections opened via the link
and change from http://natas4.natas.labs.overthewire.org/ to http://natas5.natas.labs.overthewire.org/ to get flag 
and send request 
<img width="1599" height="863" alt="4" src="https://github.com/user-attachments/assets/ccfde9d2-5d71-421d-b74f-de1baf619245" />
The password for natas5 is e4z2Noy3oqwPJUWzJH0dseN67Cn1sy2M

get flag!





