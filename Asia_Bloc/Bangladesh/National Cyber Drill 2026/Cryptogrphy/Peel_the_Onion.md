Forensics pulled this string off a seized device. It looks like encoded text. Decode the attached file (evidence.txt) to reveal the flag.



Artifact Link: https://drive.egovcloud.gov.bd/index.php/s/xXNkLND2lhSbvpi




Flag format: NCD2026{flag}


Soln : 

"52585a705a475675593255676247396a61325679494852685a79412b5069424f513051794d444932653239755a56397359586c6c636c3968644639685833527062575639
"

[Hexadecimal decoding](https://cryptii.com/pipes/hex-decoder/)    → converts the hex string into Base64 text.

got this :   RXZpZGVuY2UgbG9ja2VyIHRhZyA+PiBOQ0QyMDI2e29uZV9sYXllcl9hdF9hX3RpbWV9

[Base64 decoding](https://www.base64decode.org/) → reveals the original message.  

got this : Evidence locker tag >> #### NCD2026{one_layer_at_a_time}

