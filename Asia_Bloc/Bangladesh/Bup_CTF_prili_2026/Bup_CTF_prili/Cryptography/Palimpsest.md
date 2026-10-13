Palimpsest
Solver : sam_IN_Ironside
Category: Cryptography
Author: RayQuaZa


Challenge Description

The conservator swears every page uses a fresh press. Under ultraviolet light, each symbol has three depths, yet the same erased text keeps showing through.

We are given palimpsest.py and a remote service exposing:

PALIMPSEST/1
Commands: SAMPLE, INFO, QUIT
READY


The interesting part is that SAMPLE gives us a fresh public key and six ciphertext blocks each time.

1. Understanding the encryption

The challenge works with 40 ternary digits, or trits:

NTRITS = 40
BLOCK_RADIX = 3**NTRITS


A plaintext is converted into an integer and split into blocks of 3^40.

Each block is represented as:

m=d0+3d1+32d2+⋯+339d39

where every digit satisfies:

di∈{0,1,2}

The first 40 small primes are used:

PRIMES = SMALL_PRIMES[:NTRITS]


The encryption key generation is:

p = random_cubic_prime()

s = ...
gcd(s, p - 1) == 1

inverse = pow(s, -1, p - 1)

roots = tuple(
    pow(prime, inverse, p)
    for prime in PRIMES
)


Thus, for each prime qi,

rooti=qis−1(modp)

2. Encryption formula

The block encryption is:

def encrypt_block(block, params):
    ciphertext = 1

    for root in params.roots:
        block, digit = divmod(block, 3)
        ciphertext *= pow(root, digit, params.p)
        ciphertext %= params.p

    return ciphertext


Therefore:

c=∏i=039rootidi(modp)

Since:

rootis≡qi(modp)

we would normally decrypt using:

cs

which gives:

cs=∏iqidi

and then factor the result into the first 40 primes.

This is exactly what the private decrypt_block() function does.

The problem is that s is not public.

So initially this looks like we need to recover s.

We don't.

3. The important weakness: cubic residues

Look at the prime generation:

candidate -= candidate % 6
candidate += 1


Therefore every generated p satisfies:

p≡1(mod6)

In particular:

3∣p−1

This is the important weakness.

Because 3 divides p−1, the multiplicative group modulo p contains elements of order 3.

We can therefore define the cubic residue character:

χ(x)=x(p−1)/3(modp)

For a prime modulus p, this value is one of:

1,ω,ω2

where:

ω3=1

So there are exactly three possible values.

This matches perfectly with the three possible plaintext digits:

0, 1, 2


That's the "three depths" hinted at in the challenge description.

4. Turning multiplication into addition

Recall:

c=∏irootidi

Raise both sides to:

p−13

We get:

c(p−1)/3=∏irootidi(p−1)/3

The cubic residues form a group of order 3.

Therefore multiplication corresponds to addition of exponents modulo 3.

We can encode:

1       -> 0
omega   -> 1
omega²  -> 2


Then:

χ(c)=∑idiχ(rooti)(mod3)

This is the crucial equation.

For every ciphertext we obtain a linear equation:

a0d0+a1d1+⋯+a39d39=b(mod3)

where:

ai=χ(rooti)

and:

b=χ(c)

So the cryptography has effectively become linear algebra over F3.

5. Why the SAMPLE command is useful

The server allows us to request samples.

Each sample contains:

{
    "p": ...,
    "roots": [...],
    "ciphertexts": [...]
}


There are six ciphertexts per sample.

The important observation is that although every sample generates a fresh:

p

s

roots

the plaintext being encrypted remains the same.

Therefore the 40 unknown trits for block 0 are the same in every sample.

Likewise for blocks 1–5.

Our collected data showed:

56 samples
6 ciphertext blocks per sample
40 unknown trits per block


So for each block we get:

56 equations

with only:

40 unknowns

This is more than enough to solve the system.

6. Collecting samples

We repeatedly send:

SAMPLE


and save the JSON responses.

After collecting all 56 samples:

samples.json


we can verify:

import json

x = json.load(open("samples.json"))

print("samples:", len(x))
print("blocks:", len(x[0]["ciphertexts"]))
print("unique p:", len({a["p"] for a in x}))
print("unique roots:", len({tuple(a["roots"]) for a in x}))


Output:

samples: 56
blocks: 6
unique p: 56
unique roots: 56


So every sample really does use fresh parameters.

7. Computing the cubic character

For every root and ciphertext we calculate:

pow(x, (p - 1) // 3, p)


We find an element omega satisfying:

ω3=1

and map the three possible values to:

1       -> 0
omega   -> 1
omega²  -> 2


For example:

def cubic_value(x, p):
    e = (p - 1) // 3

    g = 2

    while True:
        omega = pow(g, e, p)

        if omega != 1:
            break

        g += 1

    value = pow(x, e, p)

    if value == 1:
        return 0

    if value == omega:
        return 1

    if value == pow(omega, 2, p):
        return 2

    raise ValueError("invalid cubic character")


Now every root becomes a coefficient in F3, and every ciphertext becomes the right-hand side.

8. Building the linear system

For one block, each sample produces:

a0 a1 a2 ... a39 = b


where every value is modulo 3.

So we construct:

A = []
b = []

for sample in samples:
    p = sample["p"]
    roots = sample["roots"]
    ciphertext = sample["ciphertexts"][block_index]

    row = [
        cubic_value(root, p)
        for root in roots
    ]

    rhs = cubic_value(ciphertext, p)

    A.append(row)
    b.append(rhs)


This gives us a 56 × 40 system.

9. Gaussian elimination over F3

Normal Gaussian elimination works here, except all arithmetic is performed modulo 3.

The only nonzero values are:

1
2


and their inverses are:

1⁻¹ = 1
2⁻¹ = 2


We perform row reduction and obtain the 40 plaintext trits.

After solving, we verify every equation:

for row, rhs in zip(A, b):
    got = sum(x * y for x, y in zip(row, digits)) % 3

    if got != rhs:
        raise ValueError("verification failed")


This is useful because it confirms that the recovered trits are actually consistent with all 56 samples.

10. Reconstructing the blocks

Once the 40 trits are recovered:

d0 d1 d2 ... d39


we convert them back into an integer:

m=d0+3d1+32d2+⋯+d39339

In Python:

def digits_to_int(digits):
    value = 0

    for digit in reversed(digits):
        value = value * 3 + digit

    return value


We get:

block 0:
2101012022000112102101021111201222221120

block 1:
1022101021200221010210102202221200010200

block 2:
1221102200201121121022222021111120102000

block 3:
2010102001100022120200111111120210022200

block 4:
0011221120221200101001011211022001010111

block 5:
2101002201010000000000000000000000000000


Their integer values are:

3451822081095148997
952241157125320870
321501118215445828
1304080102472488535
5909842674775717137
202694

11. Reassembling the plaintext

The original encode_blocks() function stores blocks in little-endian order:

blocks.append(block)


So the first block is the least significant block.

We therefore reconstruct the message by processing the blocks in reverse:

radix = 3 ** 40

message = 0

for block in reversed(blocks):
    message = message * radix + block


Finally convert the resulting integer back to bytes:

data = message.to_bytes(
    (message.bit_length() + 7) // 8,
    "big"
)

print(data)


Output:

b'bupctf{CUb1C_r3s1DU35_UnVeil_3ras3D_tR1t5}'

Flag
bupctf{CUb1C_r3s1DU35_UnVeil_3ras3D_tR1t5}

12. The core vulnerability

The important part of the challenge can be summarized in four lines:

Encryption gives:

c=∏irootidi

The modulus satisfies:

p≡1(mod3)

Therefore we can calculate:

χ(x)=x(p−1)/3

which turns the multiplicative equation into:

χ(c)=∑idiχ(rooti)(mod3)

With 56 fresh samples, we get enough linear equations to recover all 40 trits of every block.

We never need to recover the private s.

Final Takeaway

The challenge disguises the plaintext as a multiplicative combination of 40 values modulo a 512-bit prime. Normally recovering the exponents would look difficult.

However, the deliberate choice of a cubic prime (p ≡ 1 mod 6) leaks exactly the information we need.

The cubic character reduces every group element to one of three values, matching the ternary plaintext representation. This converts the encryption into a linear system over:

F3

and the repeated SAMPLE oracle gives enough independent equations to solve it.

Final flag:

`bupctf{CUb1C_r3s1DU35_UnVeil_3ras3D_tR1t5}`