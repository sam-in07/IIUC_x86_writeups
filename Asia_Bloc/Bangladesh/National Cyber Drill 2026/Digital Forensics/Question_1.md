Question 1

Evidence Integrity Digital forensic investigations require maintaining the integrity of acquired evidence. Before analyzing a forensic image, an investigator should verify that the image has not been altered or corrupted. Cryptographic hash algorithms, such as SHA-1 and SHA-256 can be used to calculate and compare hash values to verify evidence integrity. Verify the integrity of the provided forensic image using its embedded acquisition hash.


What is the SHA-1 hash value of the image?


Flag format for this challenge is: NCD2026{Submit only the last 8 characters of the SHA-1 hash}




Soln : 


──(samin㉿kali)-[~/Downloads/CTF_prac_fiiles]
└─$ sha1sum evidence.001
a9402c65daa9fc6c706e318b1d5cdffa790f263c  evidence.001
  ┌──(samin㉿kali)-[~/Downloads/CTF_prac_fiiles]
└─$ ewfinfo evidence.001
ewfinfo 20140816

Unable to open EWF file(s).
libewf_glob: invalid filename - unsupported extension: .001.
info_handle_open_input: unable to resolve filename(s).
                                                                                                                                                            
┌──(samin㉿kali)-[~/Downloads/CTF_prac_fiiles]
└─$ sha1sum evidence.001
a9402c65daa9fc6c706e318b1d5cdffa790f263c  evidence.001
                                                                                                                                                            
┌──(samin㉿kali)-[~/Downloads/CTF_prac_fiiles]
└─$


NCD2026{790f263c}

























┌──(samin㉿kali)-[~/Downloads/CTF_prac_fiiles]
└─$ mmls evidence.001
DOS Partition Table
Offset Sector: 0
Units are in 512-byte sectors

      Slot      Start        End          Length       Description
000:  Meta      0000000000   0000000000   0000000001   Primary Table (#0)
001:  -------   0000000000   0000008063   0000008064   Unallocated
002:  000:000   0000008064   0003919871   0003911808   NTFS / exFAT (0x07)
                                                                                                                                                            
┌──(samin㉿kali)-[~/Downloads/CTF_prac_fiiles]
└─$ fls -o 8064 -r -p evidence.001 | head -n 100
r/r 4-128-4:    $AttrDef
r/r 8-128-2:    $BadClus
r/r 8-128-1:    $BadClus:$Bad
r/r 6-128-4:    $Bitmap
r/r 7-128-1:    $Boot
d/d 11-144-4:   $Extend
r/r 25-144-2:   $Extend/$ObjId:$O
r/r 24-144-3:   $Extend/$Quota:$O
r/r 24-144-2:   $Extend/$Quota:$Q
r/r 26-144-2:   $Extend/$Reparse:$R
d/d 27-144-2:   $Extend/$RmMetadata
r/r 28-128-4:   $Extend/$RmMetadata/$Repair
r/r 28-128-2:   $Extend/$RmMetadata/$Repair:$Config
d/d 30-144-2:   $Extend/$RmMetadata/$Txf
d/d 29-144-5:   $Extend/$RmMetadata/$TxfLog
r/r 31-128-2:   $Extend/$RmMetadata/$TxfLog/$Tops
r/r 31-128-4:   $Extend/$RmMetadata/$TxfLog/$Tops:$T
r/r 32-128-1:   $Extend/$RmMetadata/$TxfLog/$TxfLog.blf
r/r 33-128-1:   $Extend/$RmMetadata/$TxfLog/$TxfLogContainer00000000000000000001
r/r 34-128-1:   $Extend/$RmMetadata/$TxfLog/$TxfLogContainer00000000000000000002
r/r 40-128-3:   $Extend/$UsnJrnl:$J
r/r 40-128-4:   $Extend/$UsnJrnl:$Max
r/r 2-128-1:    $LogFile
r/r 0-128-1:    $MFT
r/r 1-128-1:    $MFTMirr
r/r 9-128-8:    $Secure:$SDS
r/r 9-144-11:   $Secure:$SDH
r/r 9-144-13:   $Secure:$SII
r/r 42-128-2:   $UGM
r/r 10-128-1:   $UpCase
r/r 3-128-3:    $Volume
d/d 41-144-5:   .fseventsd
r/r 44-128-2:   .fseventsd/000000000031755d
r/r 45-128-2:   .fseventsd/000000000031755e
r/r 43-128-2:   .fseventsd/fseventsd-uuid
r/r 47-128-1:   IMG-20171020-WA0034.jpg
d/d 39-144-1:   Log Files
d/d 46-144-1:   Log Files/Firewall Logs
r/r 48-128-1:   Log Files/Firewall Logs/pfirewall.log
r/r 49-128-1:   Log Files/Firewall Logs/pfirewall.log.old
d/d 50-144-6:   Metadata Investigation Folder
r/r 55-128-1:   Metadata Investigation Folder/DataValListLimit.xls
r/r 57-128-1:   Metadata Investigation Folder/DataValMinMax.xls
r/r 54-128-1:   Metadata Investigation Folder/DataValMinMax2.xls
r/r 52-128-1:   Metadata Investigation Folder/Globalization.doc
r/r 56-128-1:   Metadata Investigation Folder/sample word doc.doc
r/r 53-128-1:   Metadata Investigation Folder/SeatPlan.xls
r/r 51-128-1:   Metadata Investigation Folder/Word.doc
d/d 58-144-6:   Outlook Files
r/r 59-128-1:   Outlook Files/Email Headers.docx
d/d 66-144-1:   Outlook Files/Outlook .pst files
r/r 67-128-1:   Outlook Files/Outlook .pst files/target 1.pst
r/r 68-128-1:   Outlook Files/Outlook .pst files/target 2.pst
d/d 60-144-6:   Outlook Files/Outlook Express .dbx files
r/r 63-128-1:   Outlook Files/Outlook Express .dbx files/Folders.dbx
r/r 65-128-1:   Outlook Files/Outlook Express .dbx files/Inbox.dbx
r/r 64-128-1:   Outlook Files/Outlook Express .dbx files/Offline.dbx
r/r 61-128-1:   Outlook Files/Outlook Express .dbx files/Outbox.dbx
r/r 62-128-1:   Outlook Files/Outlook Express .dbx files/Pop3uidl.dbx
d/d 69-144-1:   Web History
d/d 260-144-1:  Web History/Chrome
d/d 776-144-1:  Web History/Chrome/Bookmarks
r/r 777-128-1:  Web History/Chrome/Bookmarks/Bookmarks
d/d 261-144-1:  Web History/Chrome/Cache
d/d 262-144-6:  Web History/Chrome/Cache/Cache
r/r 485-128-1:  Web History/Chrome/Cache/Cache/data_0
r/r 456-128-1:  Web History/Chrome/Cache/Cache/data_1
r/r 735-128-1:  Web History/Chrome/Cache/Cache/data_2
r/r 759-128-1:  Web History/Chrome/Cache/Cache/data_3
r/r 477-128-1:  Web History/Chrome/Cache/Cache/f_000001
r/r 717-128-1:  Web History/Chrome/Cache/Cache/f_000002
r/r 743-128-1:  Web History/Chrome/Cache/Cache/f_000003
r/r 745-128-1:  Web History/Chrome/Cache/Cache/f_000004
r/r 714-128-1:  Web History/Chrome/Cache/Cache/f_000005
r/r 479-128-1:  Web History/Chrome/Cache/Cache/f_000006
r/r 501-128-1:  Web History/Chrome/Cache/Cache/f_000007
r/r 473-128-1:  Web History/Chrome/Cache/Cache/f_000008
r/r 512-128-1:  Web History/Chrome/Cache/Cache/f_000009
r/r 463-128-1:  Web History/Chrome/Cache/Cache/f_00000a
r/r 734-128-1:  Web History/Chrome/Cache/Cache/f_00000b
r/r 764-128-1:  Web History/Chrome/Cache/Cache/f_00000c
r/r 762-128-1:  Web History/Chrome/Cache/Cache/f_00000d
r/r 737-128-1:  Web History/Chrome/Cache/Cache/f_00000e
r/r 459-128-1:  Web History/Chrome/Cache/Cache/f_00000f
r/r 540-128-1:  Web History/Chrome/Cache/Cache/f_000010
r/r 576-128-1:  Web History/Chrome/Cache/Cache/f_000011
r/r 309-128-1:  Web History/Chrome/Cache/Cache/f_000012
r/r 265-128-1:  Web History/Chrome/Cache/Cache/f_000013
r/r 543-128-1:  Web History/Chrome/Cache/Cache/f_000019
r/r 563-128-1:  Web History/Chrome/Cache/Cache/f_00001a
r/r 318-128-1:  Web History/Chrome/Cache/Cache/f_00001b
r/r 283-128-1:  Web History/Chrome/Cache/Cache/f_00001c
r/r 277-128-1:  Web History/Chrome/Cache/Cache/f_00001d
r/r 325-128-1:  Web History/Chrome/Cache/Cache/f_00001e
r/r 558-128-1:  Web History/Chrome/Cache/Cache/f_00001f
r/r 570-128-1:  Web History/Chrome/Cache/Cache/f_000020
r/r 547-128-1:  Web History/Chrome/Cache/Cache/f_000021
r/r 301-128-1:  Web History/Chrome/Cache/Cache/f_000023
r/r 298-128-1:  Web History/Chrome/Cache/Cache/f_000024
r/r 545-128-1:  Web History/Chrome/Cache/Cache/f_000026
                                                                                                                                                            
┌──(samin㉿kali)-[~/Downloads/CTF_prac_fiiles]
└─$






Excellent\! তুমি `.001` ফাইলটা successfully investigate করেছো। এখন নিশ্চিত হয়েছি এটা ZIP archive নয়, বরং NTFS disk image। এর ভেতরে অনেকগুলো forensic evidence আছে।

তোমার output অনুযায়ী এখানে ৫–৬ ধরনের investigation করা যাবে।

## 1. প্রথমে সব ফাইলের তালিকা বের করো

bash

```bash
fls -o 8064 -r -p evidence.001 > all_files.txt
```

তারপর:

bash

```bash
wc -l all_files.txt
```

## 2. Deleted files খুঁজে বের করো

এটা গুরুত্বপূর্ণ। অনেক সময় CTF-এর মূল evidence deleted অবস্থায় থাকে।

bash

```bash
fls -o 8064 -r -d -p evidence.001
```

## 3. Images extract করো

তোমার output-এ এই image পাওয়া গেছে:

`IMG-20171020-WA0034.jpg`

Extract করতে:

bash

```bash
mkdir images

icat -o 8064 evidence.001 47-128-1 > images/IMG-20171020-WA0034.jpg
```

দেখতে:

bash

```bash
xdg-open images/IMG-20171020-WA0034.jpg
```

## 4. পুরো disk image থেকে images খুঁজে বের করো

একটা image দিয়েই শেষ করবে না। আরও image থাকতে পারে।

bash

```bash
grep -Ei '\.(jpg|jpeg|png|gif|bmp|tif|webp)$' all_files.txt
```

এতে image-এর নাম ও inode বের হবে।

## 5. গুরুত্বপূর্ণ evidence folders

তোমার output-এ কয়েকটি গুরুত্বপূর্ণ folder পেয়েছি:

| Folder | কী তদন্ত করবে |
| --- | --- |
| Metadata Investigation Folder | Word/Excel metadata |
| Outlook Files | Email ও PST |
| Web History | Chrome browsing history |
| Log Files | Firewall activity |
| Chrome/Bookmarks | Saved websites |

## 6. আমার পরবর্তী পরামর্শ

প্রথমে এই command চালাও:

bash

```bash
grep -Ei 'jpg|jpeg|png|gif|bmp|deleted|\.pst|\.docx|\.xlsx|\.xls|\.doc' all_files.txt > important_files.txt
```

তারপর:

bash

```bash
cat important_files.txt
```

এই `important_files.txt`-এর output আমাকে পাঠাও।

আমি তোমাকে ধাপে ধাপে সাহায্য করব:

- Hidden/deleted images recover করতে।
- Image metadata থেকে তথ্য বের করতে।
- Outlook email investigate করতে।
- Browser history বিশ্লেষণ করতে।
- সব forensic প্রশ্নের উত্তর বের করতে।

একসঙ্গে সব ফাইল extract করার দরকার নেই। আগে evidence identify করি, তারপর প্রয়োজনীয় ফাইল recover করি।