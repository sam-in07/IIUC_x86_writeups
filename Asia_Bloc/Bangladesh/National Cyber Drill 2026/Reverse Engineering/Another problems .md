Custom Encryption

During a security assessment, your team discovers two files left behind by an unknown developer:

1) CustomEncryptionAlgorithm.exe & 2) key.txt

The executable accepts plaintext as input and produces an encrypted hexadecimal output. The accompanying text file contains 500 hexadecimal strings, each believed to be the result of encrypting a different message.



Artifact Link: https://drive.egovcloud.gov.bd/index.php/s/NGV6REsTALOHOil



Your task is to find how the file can be used.



The format for this flag is NCD2026{flag}






Suspicious artifact

A suspicious artifact was identified during an investigation. Initial examination suggests that it contains more than just executable instructions.

Your mission is to investigate the executable and construct the file.



Artifact Link: https://drive.egovcloud.gov.bd/index.php/s/AdRCNgGhza07T1z



The format for this flag is NCD2026{flag}





Scattered Image

Someone scrambled an image file (scrambled.jpg). There is executable exe (Scattered Image.exe) that can fix it. But it is not running properly. Can you un-scramble the image? Your objective is to reverse-engineer the executable, identify how to un-scramble the image.



Artifact Link: https://drive.egovcloud.gov.bd/index.php/s/kqwjFPYa2xoqNco



Flag format for this challenge is: NCD2026{flag}




Log Analysis

We used to analyse our log file to find malicious request. The log analyser created long ago. Recently we found some strange behaviour from the analyser. The analyser and access.log is given to analyse . Your objective is to identify the secret salt and malicious request from provided log analyser.



Artifact link: https://drive.egovcloud.gov.bd/index.php/s/pPZBjtIEJUJhjZm



Flag format for this challenge is : NCD2026{SHA1(secret_salt+malicious_request)}




The One-Eyed Mask

A message was found inside a machine that never learned to keep secrets properly. Someone covered every character with the same invisible mask. The mask never changes. It doesn't rotate, evolve or remember anything. But the machine's creator made one mistake: the message begins with a familiar signature. Recover the mask, remove it from every byte, and reveal what the machine was hiding. One mask. Thirty-two bytes. One secret.



Artifact Link: https://drive.egovcloud.gov.bd/index.php/s/ZcUaCNpaoqwQSC3



Flag format for this challenge is: DRILL{flag}