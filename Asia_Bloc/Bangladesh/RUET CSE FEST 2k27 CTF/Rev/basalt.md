A native executable. A fixed-length input. One expected result. The program is waiting for the right input. Can you find it?

Flag Format: RUETCTF{...}


soln :

  The expected 16-byte input is m4gm4_r1s3s_h3r3, giving the flag:

    RUETCTF{m4gm4_r1s3s_h3r3}

  Summary of Analysis (basalt)

  • Format & Entry: basalt is a 64-bit ARM64 Mach-O executable (LC_MAIN at 0x100002c70), passing the main function 0x100000980 to lang_start
  (0x10000a2e4).
  • Input & Check 1 (Diffusion Hash): 0x100000980 reads 0x10 (16) bytes from stdin (0x1000009c8–0x100000a00) and computes a 32-bit rolling hash across
  all 16 bytes (0x100000a08–0x100000b9c), which is checked against 0x7b340f5a at 0x100002a44–0x100002a50.
  • Check 2 (Linear System mod 7919): In the loop at 0x100000c44–0x100002a40, the binary evaluates 128 equations modulo 0x1eef (7919) using:
      • A 128 × 16 matrix of u16 coefficients at 0x100039b58 (file offset 0x39b58).
      • A 128-entry u16 table at 0x100039a58 (file offset 0x39a58), from which an offset in {0..5} is derived per row by counting how many of {0x4f, 0x9f,
      0xef, 0x13f, 0x18f} (79, 159, 239, 319, 399) the entry exceeds.
      • A 128-entry u16 target vector at 0x10003ab58 (file offset 0x3ab58).
  • Solution & Verification: Solving the rank-16 linear system over 𝔽₇₉₁₉ yields the unique 16-byte solution m4gm4_r1s3s_h3r3, which independently passes
  the w9 == 0x7b340f5a check. When all checks pass (0x100002a80–0x100002b24), the binary prints RUETCTF{ (decoded from 0x100039a50 XOR 0xa1), the 16
  input bytes, } (0xa1 ^ 0xdc), and \n (0x10003ac58).