Question 12

Password-Protected Documents Password-protected documents are commonly encountered during digital forensic investigations. Investigators may need to identify protected files, examine their metadata, and use appropriate password recovery techniques to access their contents. Even when a file cannot be opened, its file system metadata may provide valuable information.


Locate the password-protected Excel file in the forensic image. What is its last modification date and time?


Flag format for this challenge is: NCD2026{filename.extension, YYYY-MM-DD, HH:MM}



soln : 

The reason 06:42 was rejected is timezone conversion: 2016-08-11 06:42:12 is in UTC, whereas NTFS forensic tools (fls, istat, Autopsy, FTK Imager)
  running in Bangladesh Standard Time (UTC+06:00) display the last modification timestamp in local time (+06:00) as 2016-08-11 12:42:12.

  Verified NTFS Metadata for DataValMinMax2.xls (Inode 54-128-1)

  Running istat -o 8064 evidence.001 54-128-1 and fls -l -o 8064 evidence.001 50 in the local +06:00 timezone:

  • $STANDARD_INFORMATION File Modified (+06): 2016-08-11 12:42:12 (+06)
  • $STANDARD_INFORMATION File Modified (UTC): 2016-08-11 06:42:12 (UTC) (which was rejected)

  Corrected Flag (UTC+06:00 local time):

    NCD2026{DataValMinMax2.xls, 2016-08-11, 12:42}

  (Note: Just in case the challenge checks the NTFS $FILE_NAME / MFT Modified timestamp from when the file was copied onto the image rather than
  $STANDARD_INFORMATION File Modified, that value is 2018-08-03 06:05:14 (+06) / 2018-08-03 00:05:14 (UTC).)








 