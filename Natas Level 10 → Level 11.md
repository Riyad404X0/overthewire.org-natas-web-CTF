# overthewire.org-natas-web-CTF
# CTF Name : overthewire.org | natas
# Category : web exploitation
# Challenge Name : Natas Level 10 → Level 11
# Description
Username: natas11

URL:      http://natas11.natas.labs.overthewire.org
# get flag
we see this webpage over her and said Cookies are protected with XOR encryption and we can change background color
<img width="1599" height="781" alt="1" src="https://github.com/user-attachments/assets/19efcb8a-8745-4a24-a766-dd9ea2c9f106" />
and also there View sourcecode button and when we click on it we get this
<img width="1599" height="781" alt="2" src="https://github.com/user-attachments/assets/21d08802-ab51-4785-9d2b-d88e1a139437" />
let's break the code Quickly 

    setcookie("data", base64_encode(xor_encrypt(json_encode($d))));
the cookie is encrypt by base64 and xor_encrypt 

    $defaultdata = array( "showpassword"=>"no", "bgcolor"=>"#ffffff");
and is showpassword is no 

so we need to dcrypt cookie and to get key value and change show password to yes and create cookie and submit it and get flag

let's reverse engineer the PHP code

    <?
    function xor_encrypt($in) {
    $key = json_encode(array( "showpassword"=>"no", "bgcolor"=>"#ffffff"));
    $text = $in;
    $outText = '';

    // Iterate through each character
    for($i=0;$i<strlen($text);$i++) {
    $outText .= $text[$i] ^ $key[$i % strlen($key)];
    }

    return $outText;
    }
    $cookie = "HmYkBwozJw4WNyAAFyB1VUcqOE1JZjUIBis7ABdmbU1GIjEJAyIxTRg%3D";
    echo xor_encrypt(base64_decode($cookie));
    ?>

and this will show us value for the key

that is : eDWo | and will output repeat eDWo Because xor encrypt it has ended and he must fill in the rest 

let's create cookie with key value that we get from privse script

    <?
    function xor_encrypt($in) {
    $key = "eDWo";
    $text = $in;
    $outText = '';

    // Iterate through each character
    for($i=0;$i<strlen($text);$i++) {
    $outText .= $text[$i] ^ $key[$i % strlen($key)];
    }

    return $outText;
    }
    echo base64_encode(xor_encrypt(json_encode(array( "showpassword"=>"yes", "bgcolor"=>"#ffffff"))))
    ?>
and we get cookes 
