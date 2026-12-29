# A baseball card encoded as a prime number

This repository contains prime numbers whose digits **are** a baseball card.

The card is the **2025 Topps Update Series CJ Alexander — card #US143, Halloween
parallel, serial-numbered 3/5, rookie card (RC)** (Athletics, third baseman).
Each prime here, decoded, reproduces that card's image bit-for-bit.

## How it works

1. The card image is raw RGB pixel bytes. Lined up big-endian, those bytes form
   one very large integer `N`.
2. `N` itself is almost never prime, so we find the next prime above it:
   `P = N + nonce`, where `nonce` is the (small) gap to the nearest prime.
3. Because `N` is astronomically large, adding `nonce` only changes the final
   few digits — i.e. the **single bottom-right corner pixel**. Every other pixel
   of `P`, decoded, is exactly the card.
4. `P` is a prime number. `P - nonce` is the card, exactly.

This is the "illegal prime" / "prime portrait" technique (cf. Phil Carmody's
2001 illegal prime; the 2017 Trinity Hall Prime) applied to a full-color,
licensed sports trading card — which, to our knowledge, has not been done before.

## The primes

| File | Resolution | Digits | Verified |
|------|-----------|--------|----------|
| `alexander_front_50px` | 36×50 | 13,005 | yes |
| `alexander_back_50px`  | 50×36 | 13,004 | yes |
| `alexander_front_64px` | 46×64 | 21,270 | yes |
| `alexander_back_64px`  | 64×46 | 21,269 | yes |
| `alexander_front_80px` | 57×80 | 32,945 | yes |
| `alexander_back_80px`  | 80×57 | 32,944 | yes |
| `alexander_front_100px` | 72×100 | 52,018 | yes |
| `alexander_back_100px`  | 100×72 | 52,018 | yes |
| `alexander_front_128px` | 92×128 | 85,079 | yes |

The 128px back is not finished.

Each card ships as:
- `<name>.prime.txt` — the prime, in full
- `<name>.meta.json` — nonce, dimensions, color mode, byte count, SHA-256 of the
  original image, and the primality method used
- `<name>_reconstructed.png` — the decoded image

## Verify it yourself

Requires `pip install pillow gmpy2`.

Rebuild the image from the prime (instant):

    python decode.py alexander_front_80px.meta.json

Rebuild **and** re-run the primality tests (slower, runs Miller-Rabin again):

    python verify.py alexander_front_80px.meta.json

`verify.py` confirms two things independently: that the number passes the
primality tests, and
that `prime − nonce` reconstructs an image whose SHA-256 matches the recorded
original.

## A note on "prime"

These are **probable primes** by the Baillie–PSW test plus additional
Miller–Rabin rounds (via GMP/gmpy2) — the same standard used for essentially all
large general primes. A deterministic ECPP proof is a separate, far larger
computation. The 50px front now has one, described below.

The metadata records the number of Miller-Rabin rounds requested from GMP. Since
version 6.2, GMP counts its Baillie-PSW test as the first 24 of them, so a request
for 50 rounds runs Baillie-PSW plus 26, and a request for 5 runs Baillie-PSW alone.

## Proof for the 50px front

The 50px front is a proven prime. The other eight are probable primes.

The proof is an elliptic curve primality certificate (ECPP) of 861 steps, computed
in December 2026 with [CM](https://www.multiprecision.org/cm/) 0.4.4 in about 60
hours on 12 processor cores. Two files hold it:

- `alexander_front_50px.cert.gp`: the certificate in PARI/GP format
- `alexander_front_50px.cert.primo`: the same certificate in Primo format

The PARI/GP file was checked with PARI/GP 2.15.4 and 2.17.3 on two computers. The
Primo file was written by the same program from the same data and has not been
checked separately.

To check it yourself, install [PARI/GP](https://pari.math.u-bordeaux.fr/) and run
`gp` in this folder:

    default(parisizemax, "8G");
    default(threadsizemax, "1G");
    c = read("alexander_front_50px.cert.gp");
    P = eval(readstr("alexander_front_50px.prime.txt")[1]);
    c[1][1] == P
    primecertisvalid(c)

Both answers should be `1`: the certificate is for the published number, and it is
valid. The last command takes about an hour. Without the two memory settings it
stops with a "thread stack overflows" error.

## Homage

This project is a deliberate homage to two ideas that made it possible:

- **Moneyball, and Billy Beane.** The card is an **Athletics** player — the
  franchise Billy Beane turned into the definitive story of mathematics winning
  baseball (Michael Lewis, *Moneyball*). Turning an A's rookie card into a prime
  number is a tip of the cap to that marriage of the diamond and the equation.
- **Illegal numbers.** It stands in the lineage of Phil Carmody's 2001 *illegal
  prime* — the idea that meaning, data, even a picture can live inside a prime
  number. This is that idea, wearing an Athletics uniform.

## Provenance

This folder is committed to Git and its manifest is anchored with
OpenTimestamps (`MANIFEST.sha256.ots`), establishing the date these primes
existed. Author: Brandon.
