Question 2

File System Identification A file system organizes and manages data stored on a storage device. Different file systems use different structures to manage files, directories and storage allocation. Identifying the file system is an important step in forensic examination.


Identify the file system type used in the allocated space of the forensic image.


Flag format for this challenge: NCD2026{File system name}


Soln : 



তোমার আগের `mmls` output থেকেই উত্তর পাওয়া যাচ্ছে।

তুমি পেয়েছিলে:

text

```text
Slot      Start       End          Length       Description
002       8064        3919871      3911808      NTFS / exFAT (0x07)
```

এরপর `fls` command চালানোর সময় NTFS filesystem-এর directory structure-ও successfully read হয়েছে।

সুতরাং filesystem হলো NTFS।

Answertext

```text
NCD2026{NTFS}
```

এটাই Question 2-এর flag।