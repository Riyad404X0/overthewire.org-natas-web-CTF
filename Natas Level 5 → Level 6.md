# overthewire.org-natas-web-CTF
# CTF Name : overthewire.org | natas
# Category : web exploitation
# Challenge Name : Natas Level 5 → Level 6
# Description
Username: natas6

URL:      http://natas6.natas.labs.overthewire.org
# get flag
we have this website over her and they went us to submit secret and we see button for View sourcecode
<img width="1599" height="775" alt="1" src="https://github.com/user-attachments/assets/30894983-a44d-4942-8faf-a5bfbd86bfff" />
 <img width="1599" height="775" alt="2" src="https://github.com/user-attachments/assets/d023af20-502b-45f0-ab9f-82194b1df0ae" />

and when we look on code we see function include to call library and when we search for this to see what actually do all function in this "includes/secret.inc"
and when take look

 is text by default web server configurations unless configured otherwise. If placed inside a web-accessible directory (includes/secret.inc), visiting the URL directly can reveal raw PHP code, credentials, or secrets.

so we need to go /includes/secret.inc this end point , path of url 
<img width="1599" height="824" alt="3" src="https://github.com/user-attachments/assets/59e22493-1221-457a-96b8-96dc1f211608" />
and we get secret FOEIUWGHFEEUHOFUOIU , submit it 
<img width="1599" height="770" alt="4" src="https://github.com/user-attachments/assets/f698bd80-c331-48cf-988c-c4d00270a76b" />
Access granted. The password for natas7 is B1szg95UcTnrzwnF3i3TzYHlyYh8iBV0

get flag!







