# overthewire.org-natas-web-CTF
# CTF Name : overthewire.org | natas
# Category : web exploitation
# Challenge Name : Natas Level 7 → Level 8
# Description
Username: natas8

URL:      http://natas8.natas.labs.overthewire.org
# get flag

we have Input field and they want us to input secret but we don't have any secret
<img width="1599" height="777" alt="1" src="https://github.com/user-attachments/assets/50356a10-ff0c-44dc-859b-29e30c4b5a53" />

but we have button View sourcecode and will take look and understand this php code
<img width="1599" height="777" alt="2" src="https://github.com/user-attachments/assets/0c6dd715-9b1e-4985-bbfe-3799c1c1822a" />
let's breck down the code 

    $encodedSecret = "3d3d516343746d4d6d6c315669563362";

    function encodeSecret($secret) {
      return bin2hex(strrev(base64_encode($secret)));
    }

    if(array_key_exists("submit", $_POST)) {
       if(encodeSecret($_POST['secret']) == $encodedSecret) {
        print "Access granted. The password for natas9 is <censored>";

$encodedSecret = "3d3d516343746d4d6d6c315669563362"; we have this variable
function encodeSecret($secret) is create function
and function return this 
bin2hex(strrev(base64_encode($secret)))

that is the important code

(bin2hex) is is convert from text to hex but we need to
(hex2bin) convert from hex to text

    3d3d516343746d4d6d6c315669563362  ->  ==QcCtmMml1ViV3b

(strrev) is Reverse String

    ==QcCtmMml1ViV3b  ->  b3ViV1lmMmtCcQ==

(base64_encode) is encode to base64 fromat
but we need to decode it 

    b3ViV1lmMmtCcQ==  -->  oubWYf2kBq

and the secret is oubWYf2kBq

<img width="1599" height="777" alt="3" src="https://github.com/user-attachments/assets/a37d3216-a238-4592-b25f-32733fe16493" />
UdxmI27dTaXmnd1rxKQTfws6jihTdcQ9

get flag!






