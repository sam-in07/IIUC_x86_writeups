The Four Breadcrumbs

An old terminal has been recovered from an abandoned server room. Its creator apparently didn't trust passwords, encryption or even common sense. Somewhere inside its executable are three pieces of a message. Each piece has a number, but the numbers tell you where the pieces belong — not the order in which they were stored. The terminal insists that the complete message is the only thing that can wake it up. Find the three breadcrumbs. Put them in the right order.



Artifact Link:: https://drive.egovcloud.gov.bd/index.php/s/g3MUs9z9vR2sTnG



Flag format for this challenge is: DRILL{flag}


soln : 


The flag for A0_breadcrumbs is:

    DRILL{strings_leave_breadcrumbs}

  ### How it was found

  
Inspecting .rodata in A0_breadcrumbs (via strings -n 3 A0_breadcrumbs and readelf -p .rodata A0breadcrumbs) reveals the three indexed message
fragments stored out of order:
   • [02] breadcrumbs}
   • [00] DRILL{strings
   • [01] leave_
Ordering them by index ([00], [01], [02]) produces DRILL{strings_leave_breadcrumbs}.
Running a copied, executable instance of A0_breadcrumbs with DRILL{strings_leave_breadcrumbs} on stdin prints the prompt and responds with ARCHIVE
RESTORED.