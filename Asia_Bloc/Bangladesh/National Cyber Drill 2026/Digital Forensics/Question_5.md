Question 5

User Account Attribution Digital forensic investigators often examine user account information to identify individuals associated with a device. User profiles, account configuration files and application artifacts may contain information such as usernames, full names and email addresses.


Identify the full name and email address associated with the user account named "Smith".


Flag format for this challenge is: NCD2026{Full Name, Email Address}


soln : 


Based on the forensic artifacts in evidence.001 (NTFS partition starting at sector 8064), the details associated with the account are:

  • Full Name: Martin Smith
  • Email Address: martinsmith61725@gmail.com

  Supporting Evidence

  1. Outlook Files/Email Headers.docx (inode 59-128-1 in all_files.txt):
      • Header 4: From: "Martin Smith" <martinsmith61725@gmail.com> and To: <martinsmith61725@gmail.com>
      • Header 2: To: martin smith <martinsmith61725@gmail.com>
      • Headers 1 & 3: To: =?utf-8?B?bWFydGluc21pdGg=?= <martinsmith61725@gmail.com> (Base64 bWFydGluc21pdGg= decodes to martinsmith)
  2. Outlook Files/Outlook Express .dbx files/Inbox.dbx (inode 65-128-1):
      • Contains emails addressed to martin smith <martinsmith61725@gmail.com> and Microsoft Outlook test messages from martinsmith61725@gmail.com.
  3. Outlook Files/Outlook .pst files/target 1.pst & target 2.pst (inodes 67-128-1 and 68-128-1):
      • Decoded via MS-PST permutative encoding (bCryptMethod = 1), both PST mailboxes correspond to martinsmith61725@gmail.com (martin smith).
  4. Web History/IE/Cache/Temporary Internet Files/Content.Word/~WRS{3373680A-C1F3-4AA1-A71F-5F2537180DF8}.tmp (inode 810-128-1):
      • Contains a SAM hash listing entry for Smith:1008:624AAC413795CDC14E835F1CD90F4C76:6F585FF8FF6280B59CCE252FDB500EB8:::.


  Flag

    NCD2026{Martin Smith, martinsmith61725@gmail.com}
