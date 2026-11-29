# overthewire.org-natas-web-CTF
# CTF Name : overthewire.org | natas
# Category : web exploitation
# Challenge Name : Natas Level 6 → Level 7
# Description
Username: natas7

URL:      http://natas7.natas.labs.overthewire.org
# get flag
we see this website and has two button Home and about and when we see URl we see query string in this URL

http://natas7.natas.labs.overthewire.org/index.php?page=home
<img width="1599" height="824" alt="1" src="https://github.com/user-attachments/assets/257ad983-ad5d-41ca-a0c2-1441873b4f06" />

and when we see source page we get hint -> hint: password for webuser natas8 is in /etc/natas_webpass/natas8
<img width="1599" height="770" alt="2" src="https://github.com/user-attachments/assets/0c5ddf0e-f225-435c-82d1-6fece052c805" />

open burpsuite and we need to change our query string to /etc/natas_webpass/natas8 this page as we see her 
<img width="1599" height="861" alt="3" src="https://github.com/user-attachments/assets/09cd9d8e-6989-4a5f-9e0b-d7334630b4a2" />
and send our page to repeater and change query string
<img width="1599" height="861" alt="4" src="https://github.com/user-attachments/assets/a0180fd8-f12a-4a06-88d8-b33afe21d81e" />
ugXL95KQmUAJJj6bMezOlBNDyI9Imwkc

get flag!




