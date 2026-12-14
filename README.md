# nostra-proof

<p align="center"><img src="banner.png" alt="nostra-proof: two signatures on every payment, shown step by step" width="100%"></p>

A small, self-contained demonstration of how a Nostra payment is signed with two post-quantum signatures, and how the checks refuse a payment when a single bit is changed.

This is a demonstration of an early version of Nostra's payment format. Payments on the live networks also sign the network's genesis id and an expiry height: see the [protocol](https://github.com/NostraPQ/nostra-chain/blob/main/docs/protocol.md).

## What it shows

1. It makes a fresh pair of keys from random seeds and prints the address they give.
2. It builds a test payment on the network "testnet" and signs it with both keys.
3. It prints the sizes and checks both signatures. Both are valid, so the payment is accepted.
4. It flips 1 bit in the ML-DSA signature. That signature fails, so the payment is refused.
5. It flips 1 bit in the SLH-DSA signature. That signature fails, so the payment is refused.
6. It checks the untouched payment as if it were on a different network. Both signatures fail, because the network name is part of what is signed. A payment cannot be replayed on another network.

Nothing is written to disk. The seeds and secret keys exist in memory for the length of the run.

## Why two signatures

Every Nostra payment carries two signatures, made with two different kinds of maths:

- **ML-DSA-65** (FIPS 204) is lattice-based. Its signatures are fairly small and quick to check.
- **SLH-DSA-SHA2-128s** (FIPS 205) is hash-based. Its security rests on the hash function SHA-256 alone, which is very well studied.

Both are post-quantum standards published by NIST. A payment is accepted when both signatures are valid, and refused otherwise. To forge a payment, someone would have to break both schemes at once. If a weakness is ever found in lattice maths, the hash-based signature still protects the coins, and the other way round.

## Quick start

You need Node.js 22 or later. There is nothing to install.

```sh
git clone https://github.com/NostraPQ/nostra-proof.git
cd nostra-proof
node proof.mjs
```

For machine-readable output:

```sh
node proof.mjs --json
```

To run the tests:

```sh
npm test
```

The command exits with code 0 when every expectation is met, and a non-zero code if any check gives an unexpected result. Signing with SLH-DSA-SHA2-128s is deliberately slow, so a run takes a few seconds.

## Sample output

Your keys, addresses and recipient will differ on every run.

```
Nostra payment proof
====================

Fresh keys made from random seeds (never saved to disk).
  ML-DSA-65 public key         1,952 bytes  (lattice, FIPS 204)
  SLH-DSA-SHA2-128s public key 32 bytes  (hash-based, FIPS 205)
  Address  0x525e5d8d1e511c05d02382f3a6a7fde7eb192d6f1314917982f8582f697dbc9b

Test payment on "testnet"
  To       0x1f6235c1ee74aba3438edc4c1133de02a4a274dba310b710f261a1b01acdb9ac
  Amount   1000   Fee 10   Nonce 0

Sizes
  Signed bytes        2,041
  ML-DSA signature    3,309
  SLH-DSA signature   7,856
  Payment in total    13,206   as expected

Checks
  1. untouched payment
     ML-DSA valid, SLH-DSA valid  ->  accepted
  2. 1 bit flipped in the ML-DSA signature
     ML-DSA invalid, SLH-DSA valid  ->  refused
  3. 1 bit flipped in the SLH-DSA signature
     ML-DSA valid, SLH-DSA invalid  ->  refused
  4. checked as a mainnet payment
     ML-DSA invalid, SLH-DSA invalid  ->  refused

Tampered and replayed copies: refused
Untouched payment: accepted
```

## Byte layout

A payment that carries its own public keys (version 1). Every field has a fixed size, and numbers are unsigned and big-endian, so there is exactly one way to write each payment.

| Offset | Size  | Field                            |
| -----: | ----: | -------------------------------- |
|      0 |     1 | Version (1)                      |
|      1 | 1,952 | ML-DSA-65 public key             |
|  1,953 |    32 | SLH-DSA-SHA2-128s public key     |
|  1,985 |    32 | Recipient address                |
|  2,017 |     8 | Amount                           |
|  2,025 |     8 | Fee                              |
|  2,033 |     8 | Nonce                            |
|  2,041 | 3,309 | ML-DSA-65 signature              |
|  5,350 | 7,856 | SLH-DSA-SHA2-128s signature      |
|        | 13,206 | Total                          |

Bytes 0 to 2,040 are the signed part. Both signatures cover the same message:

```
"Nostra payment v1\n" + network name + "\n" + signed bytes
```

The sender's address is not stored in the payment. It is worked out from the two public keys:

```
address = sha256("Nostra address v1\n" + ML-DSA public key + SLH-DSA public key)
```

and written as `0x` followed by 64 lowercase hex digits.

## Files

- `proof.mjs`: the command that runs the demonstration.
- `lib/payment.js`: the payment format, signing and checks.
- `test/proof.test.js`: tests, run with `node --test`.
- `vendor/`: the noble cryptography libraries this uses, copied with only the import paths changed. See `THIRD-PARTY-NOTICES.md`.

## Links

- Website: https://nostra.sh
- X: https://x.com/NostraPQ
- Contact: help@nostra.sh

## Licence

MIT. See `LICENSE`. The files in `vendor/` keep their own MIT licences.
