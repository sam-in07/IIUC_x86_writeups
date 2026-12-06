Select certain words from a List

The executable prompts file location and uses specific words from provided file to construct a sentence.



Artifact link: https://drive.egovcloud.gov.bd/index.php/s/et5yHj6gEZ9MknW


Your objective is to analyse the executable, identify the words it selects, determine their correct order and reconstruct the original sentence.



Flag format for this challenge is: NCD2026{SHA1(line numbers in correct sequence of the sentence + the sentence)}



Example: NCD2026{SHA1(1999,500,325+So many books)}



  Analysis Summary
  Disassembling Certain Words.exe with x86_64-w64-mingw32-objdump shows the full pipeline in main (0x401e4f), join_specific_lines (0x401611),
  transformLineNumbers (0x4015b8), and rearrange_words (0x4019fc):
  1. Line Selection (join_specific_lines + transformLineNumbers)
      • join_specific_lines initializes 15 raw 1-based line numbers:
      [0x5c5, 0x1d6, 0x69a, 0x50a, 0x35c, 0x626, 0x7c2, 0x3f7, 0x695, 0x2d7, 0x436, 0x575, 0x307, 0x643, 0x3b5]
      (1477, 470, 1690, 1290, 860, 1574, 1986, 1015, 1685, 727, 1078, 1397, 775, 1603, 949).
      • transformLineNumbers subtracts index i (0..14) from each element (lines[i] -= i), producing:
      [1477, 469, 1688, 1287, 856, 1569, 1980, 1008, 1677, 718, 1068, 1386, 763, 1590, 935].
      • Reading words.txt sequentially from line 1 to EOF, it strips \r/\n (trim_newline) and joins matching lines in ascending line-number order:
      traveled and lot cost enjoyable as was it a She the more therapy because same.
  2. Reordering (rearrange_words)
      • main passes the permutation array [1, 9, 12, 4, 14, 7, 10, 3, 11, 0, 5, 13, 8, 2, 6] to rearrange_words, which places word i at out[order[i]] =
      words[i].
      • This restores the words to the exact sequence of the transformed line numbers:


   Position                                         │ Line Number                                      │ Word
  ──────────────────────────────────────────────────┼──────────────────────────────────────────────────┼─────────────────────────────────────────────────
   0                                                │ 1477                                             │ She
   1                                                │ 469                                              │ traveled
   2                                                │ 1688                                             │ because
   3                                                │ 1287                                             │ it
   4                                                │ 856                                              │ cost
   5                                                │ 1569                                             │ the
   6                                                │ 1980                                             │ same
   7                                                │ 1008                                             │ as
   8                                                │ 1677                                             │ therapy
   9                                                │ 718                                              │ and
   10                                               │ 1068                                             │ was
   11                                               │ 1386                                             │ a
   12                                               │ 763                                              │ lot
   13                                               │ 1590                                             │ more
   14                                               │ 935                                              │ enjoyable
  ──────
  Result & Flag

  • Line numbers in sequence: 1477,469,1688,1287,856,1569,1980,1008,1677,718,1068,1386,763,1590,935
  • Reconstructed sentence: She traveled because it cost the same as therapy and was a lot more enjoyable
  • SHA1 input: 1477,469,1688,1287,856,1569,1980,1008,1677,718,1068,1386,763,1590,935+She traveled because it cost the same as therapy and was a lot more
  enjoyable
  • Flag: NCD2026{902b03a0c737deee7ebbcb77cd2d3faadd6493c3}

