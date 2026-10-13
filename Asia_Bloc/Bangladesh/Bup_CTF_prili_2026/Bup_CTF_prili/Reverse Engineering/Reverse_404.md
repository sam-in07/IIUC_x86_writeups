
Reverse 404 — CTF Write-up

Solver : sam_IN_Ironside
Challenge Overview

We are given a binary called reverse404.

Running it:

$ ./reverse404
Reverse 404
Access code: test
404: Access not found.


The goal is to recover the correct access code.

1. Initial Enumeration

First, check the binary:

file reverse404
checksec --file=reverse404


Then inspect printable strings:

strings -a -t x reverse404


Interesting strings include:

2004 Reverse 404
2010 Access code:
201e 404: Access not found.
2035 Access restored.
2060 <binary data>


The important observation is that there is a second success message:

Access restored.


So there is definitely a successful validation path.

2. Looking at the Input Logic

Disassembling the binary:

objdump -d -M intel reverse404


The main function starts around:

11e9 <main>


The program prints the prompt and then reads the input one character at a time using fgetc():

124b: mov    rdi,QWORD PTR [rip+0x2dce]
1252: call   fgetc@plt
1257: cmp    eax,0xa
125a: je     126c
125c: cmp    eax,0xffffffff
125f: je     126c
1261: cmp    rbp,0x39
1265: jne    1244


Later, the input length is checked:

1298: cmp    rax,0x38
129c: jne    1336


0x38 is decimal 56.

Therefore, the access code must contain exactly 56 characters.

3. Finding the Validation Algorithm

The interesting code starts at approximately 0x12a2:

12a2: lea    r10,[rip+0xdb7]        # 2060
12a9: mov    r9d,0x31
12af: mov    r8d,0x5d
12b5: mov    edi,0x9
12ba: mov    r11d,0x0
12c0: mov    esi,0x0


Notice:

lea r10,[rip+0xdb7] # 2060


This means the program uses data stored at address 0x2060.

We can extract it from the binary:

from pathlib import Path

data = Path("reverse404").read_bytes()
key = data[0x2060:0x2060+56]

print(key.hex())


This gives us the 56-byte key used by the validation routine.

4. Understanding the Transformation

The core loop is:

12c5: mov    eax,edi
...
12e1: xor    al,BYTE PTR [rsp+rdx*1]
12e4: add    eax,r9d
...
130f: rol    al,cl
1311: xor    al,BYTE PTR [r10]
1317: or     r11d,eax
...
132c: cmp    esi,0x38
132f: jne    12c5


Conceptually, for each byte the program performs:

input_byte
    XOR some_value
    ADD some_value
    ROTATE LEFT
    XOR key_byte


The result is accumulated into r11d.

At the end:

1331: test   r11d,r11d
1334: je     1360


The success condition is therefore:

r11d == 0


Since r11d is the OR of all transformed bytes, every transformed byte must equal zero.

That means we can simply reverse the operations instead of brute-forcing the 56-character password.

5. Reversing the Transformation

The forward transformation can be represented approximately as:

x ^= (0x5d + 0x1d*i)
x += (0x31 + 0x07*i)
x = rol8(x, rotation)
x ^= key[i]


To reverse it, start with 0, because the final transformed value must be zero.

Reverse the operations:

x = key[i]
x = ror8(x, rotation)
x = x - (0x31 + 0x07*i)
x ^= (0x5d + 0x1d*i)


The compiler-generated arithmetic also calculates the input position modulo 56 and the rotation amount modulo 7.

A small Python solver is enough.

6. Solver
from pathlib import Path

data = Path("reverse404").read_bytes()
key = data[0x2060:0x2060+56]


def ror8(x, n):
    n %= 8
    if n == 0:
        return x
    return ((x >> n) | (x << (8-n))) & 0xff


out = [0] * 56

for i in range(56):

    # Equivalent to the index calculation
    edi = 9 + 0x11 * i
    idx = edi % 56

    # Rotation amount
    rot = (i % 7) + 1

    # Reverse the validation operations
    x = key[i]
    x = ror8(x, rot)
    x = (x - (0x31 + 0x07*i)) & 0xff
    x ^= (0x5d + 0x1d*i) & 0xff

    out[idx] = x


flag = bytes(out)

print(flag.decode())


Running:

python3 solve.py


produces:

bupctf{n3v3r_g0nn4_g1v3_y0u_up_n3v3r_g0nn4_l37_y0u_d0wn}

7. Verification

We can verify the recovered code directly:

$ ./reverse404
Reverse 404
Access code: bupctf{n3v3r_g0nn4_g1v3_y0u_up_n3v3r_g0nn4_l37_y0u_d0wn}
Access restored.

Flag
`bupctf{n3v3r_g0nn4_g1v3_y0u_up_n3v3r_g0nn4_l37_y0u_d0wn}`

Key Takeaways

strings revealed the success/failure messages and hinted at data around 0x2060.

The input is read byte-by-byte with fgetc().

The required length is 0x38 = 56 bytes.

The validation routine is reversible; there is no need to brute-force the password.

The 56-byte key is stored at 0x2060.

Each input byte undergoes XOR, addition, rotation, and another XOR.

Because the program checks r11d == 0, every transformed byte must become zero.

Reversing those operations recovers the access code directly.