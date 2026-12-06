Question 8

Browser History Analysis Web browsers maintain records of visited websites and related activities. Browser history databases may contain URLs, visit timestamps and other browsing information. These artifacts can help investigators reconstruct a user's online activities and establish timelines.


Determine the date and time when the following URL was visited: URL: http://www.passwordunlocker.com/images/how_to_use/sta-reset-button.jpg


Flag format for this challenge is: NCD2026{YYYY-MM-DD, HH:MM} (BDT, UTC+6)


soln : 




 The URL http://www.passwordunlocker.com/images/how_to_use/sta-reset-button.jpg appears in Internet Explorer's cache index (Web
  History/IE/Cache/Temporary Internet Files/Content.IE5/index.dat in evidence.001, inode 3560-128-1) as well as Chrome's binary cache (Web
  History/Chrome/Cache/Cache/data_0 & data_1, inodes 485-128-1 & 456-128-1).

  Findings

  1. Internet Explorer (Content.IE5/index.dat, record at 0x5c480) — standalone access to the image:
      • Last Accessed (0x10, FILETIME): 2011-08-10 11:56:01.209 UTC → 2011-08-10 17:56:01 (BDT, UTC+6)
      • Last Synced (0x50, DOS time): 2011-08-10 11:56:02 UTC → 2011-08-10 17:56:02 (BDT, UTC+6)
      • Server Last-Modified (0x08, FILETIME): 2011-06-04 03:10:11 UTC
      • Note: Web History/Chrome/History/History (SQLite) and Web History/Mozilla/History/places.sqlite do not list sta-reset-button.jpg directly; only
      IE's Content.IE5/index.dat (and NDE8L1UX/sta-reset-button[1].jpg, inode 4574-128-1) records this image URL explicitly.
  2. Google Chrome Cache (data_0 / data_1 / f_0000c6) — embedded resource loaded with reset-windows-password.html:
      • Entry creation_time: 2011-08-10 11:54:34.156935 UTC → 2011-08-10 17:54:34 (BDT, UTC+6)
      • Rankings last_used / last_modified: 2011-08-10 11:54:36.336935 UTC → 2011-08-10 17:54:36 (BDT, UTC+6)
      • HTTP Date header: Wed, 10 Aug 2011 11:54:28 GMT (17:54:28 BDT)


  Flag (from IE index.dat): NCD2026{2011-08-10, 17:56}
  (If the challenge evaluates Chrome's initial cache load of the parent page instead, that timestamp is NCD2026{2011-08-10, 17:54}.)


WRONG 