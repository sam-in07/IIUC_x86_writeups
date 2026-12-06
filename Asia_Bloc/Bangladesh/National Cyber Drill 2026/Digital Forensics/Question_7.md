Question 7

Hash-Based File Identification Searching through thousands of files manually can be time-consuming. Cryptographic hashes provide a convenient way to identify files. By calculating a file's hash value and comparing it with a known hash, investigators can locate a specific file without relying on its filename.


Identify the filename of the file matching the following MD5 hash value. MD5: 36bf3bc401bd13278f18d4eafd876540


Flag format for this challenge is: NCD2026{filename.extension}


soln : 



 The matching file is animals.jpg, located as an email attachment inside the Outlook PST files (Outlook Files/Outlook .pst files/target 1.pst and target
  2.pst in evidence.001, also extracted as extracted/target1.pst and extracted/target2.pst).

  Verification Summary

  • Walking the NTFS filesystem of evidence.001 with fiwalk (5,358 entries) found no top-level filesystem file matching 36bf3bc401bd13278f18d4eafd876540.
  • Extracting attachments from extracted/target1.pst and extracted/target2.pst with readpst (both verified via MD5 against the PST files inside
  evidence.001) revealed the attachment animals.jpg in Inbox, [Gmail]/All Mail, and [Gmail]/Important.
  • Decoding the base64 MIME part (filename="animals.jpg") gave 94,198 bytes with MD5 36bf3bc401bd13278f18d4eafd876540.

  Flag: NCD2026{animals.jpg}
