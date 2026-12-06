অবশ্যই\! তোমার `evidence.001` ফাইলটা ZIP ছিল না। এটা ছিল Forensic Disk Image (NTFS)। আমরা ZIP extract না করে Sleuth Kit দিয়ে এর ভেতরের ফাইলগুলো access ও recover করেছিলাম।

নিচে শুরু থেকে সব step note করে রাখার মতো করে দিলাম।

# Digital Forensics – evidence.001 Complete Notes

## Step 1: Working directory তৈরি

bash

```bash
mkdir -p ~/Downloads/CTF_prac_fiiles/Digital_Forensics
cd ~/Downloads/CTF_prac_fiiles/Digital_Forensics
```

## Step 2: Evidence file identify করা

bash

```bash
file evidence.001
ls -lh evidence.001
```

File-এর প্রথম 32 bytes দেখতে:

bash

```bash
xxd -l 32 evidence.001
```

## Step 3: SHA-1 hash calculate

bash

```bash
sha1sum evidence.001
```

তোমার পাওয়া hash:

text

```text
a9402c65daa9fc6c706e318b1d5cdffa790f263c
```

## Step 4: Disk partition identify

প্রথমে:

bash

```bash
mmls evidence.001
```

তোমার result:

text

```text
Start Sector: 8064
Sector Size: 512 bytes
Filesystem: NTFS / exFAT (0x07)
```

## Step 5: Filesystem-এর সব file list করা

bash

```bash
fls -o 8064 -r -p evidence.001 > all_files.txt
```

এখানে:

- `-o 8064` = partition offset
- `-r` = recursively সব directory search
- `-p` = full file path দেখাবে

ফাইলের সংখ্যা:

bash

```bash
wc -l all_files.txt
```

## Step 6: Deleted files খোঁজা

bash

```bash
fls -o 8064 -r -d -p evidence.001 > deleted_files.txt
```

## Step 7: Specific file recover করা

যেমন image file:

bash

```bash
mkdir -p images
icat -o 8064 evidence.001 47-128-1 > images/IMG-20171020-WA0034.jpg
```

এখানে `47-128-1` হলো inode/metadata address।

Image open:

bash

```bash
xdg-open images/IMG-20171020-WA0034.jpg
```

## Step 8: Evidence files extract করা

PST files:

bash

```bash
mkdir -p extracted

icat -o 8064 evidence.001 67-128-1 > extracted/target1.pst

icat -o 8064 evidence.001 68-128-1 > extracted/target2.pst
```

PST read করার জন্য:

bash

```bash
sudo apt install pst-utils
```

Output directory আগে তৈরি করতে হবে:

bash

```bash
mkdir -p extracted/pst1 extracted/pst2
```

তারপর:

bash

```bash
readpst -o extracted/pst1 extracted/target1.pst

readpst -o extracted/pst2 extracted/target2.pst
```

Email search:

bash

```bash
grep -RinEi 'Smith|@' extracted/
```

## Important commands – Quick Revision

| Command | কাজ |
| --- | --- |
| `file` | File type identify |
| `sha1sum` | SHA-1 calculate |
| `mmls` | Partition identify |
| `fls` | Filesystem listing |
| `icat` | Individual file recover |
| `tsk_recover` | Files recover |
| `exiftool` | Metadata examine |
| `md5sum` | MD5 calculate |
| `readpst` | Outlook PST extract |
| `xdg-open` | File open |

## Bonus: পুরো allocated filesystem একসঙ্গে extract

প্রতিটি file আলাদাভাবে `icat` না করে Sleuth Kit-এর `tsk_recover` ব্যবহার করতে পারো।

bash

```bash
mkdir -p recovered

tsk_recover -o 8064 evidence.001 recovered/
```

এটাই তোমার জন্য সবচেয়ে useful shortcut.

এতে allocated files recover হবে। Deleted files recover করার জন্য:

bash

```bash
tsk_recover -e -o 8064 evidence.001 recovered_all/
```

মনে রাখবে: Original `evidence.001` কখনো modify করবে না। সবসময় আলাদা working directory-তে recovered files নিয়ে analysis করবে।