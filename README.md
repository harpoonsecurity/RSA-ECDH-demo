# RSA-ECDH-demo

An interactive walkthrough of asymmetric cryptography — one self-contained
HTML file that builds RSA and ECDH from primes and curves, with no build
step, no dependencies, and no server.

Open `index.html` in any modern browser and step through key generation,
encryption, signing, and Diffie-Hellman key exchange — each operation
shown with the exact algebra and a plain-language note explaining
*why* it's there.

- **Live (GitHub Pages):** <https://harpoonsecurity.github.io/RSA-ECDH-demo/>
- **Live (mirror):** <https://theqissilent.app/apps/rsa-ecdh.html>

## What it shows

### RSA
- **Key generation** — pick two small primes `p` and `q`, watch the
  derivation of `n = p·q`, `φ(n) = (p−1)(q−1)`, and `d = e⁻¹ mod φ(n)` via
  the extended Euclidean algorithm (full step table).
- **Encryption** — `c = m^e mod n`, walked through left-to-right
  square-and-multiply with the binary expansion of `e` highlighted bit by bit.
- **Decryption** — `m = c^d mod n`, same algorithm with the much larger
  private exponent.
- **Signing & verifying** — `s = m^d mod n`, `m =? s^e mod n`. The
  duality between encrypt/decrypt and sign/verify is explained.

### ECDH
- **The toy curve** — y² ≡ x³ + 2x + 2 (mod 17), all 18 finite points
  rendered on an SVG grid alongside the algebraic enumeration.
- **Point addition** — pick any two points, see the slope λ, the
  intermediate `x_R`, and the final `(x_R, y_R)`. A geometric inset
  shows the continuous-curve picture (line through P and Q, third
  intersection, reflection).
- **Scalar multiplication** — input `k`, watch G, 2G, 3G, …, kG built
  up by repeated addition with the running point displayed.
- **Diffie-Hellman key exchange** — Alice and Bob each pick a private
  scalar; their public points and the shared secret `abG` are shown
  on the curve, alongside what an eavesdropper sees on the public
  channel.

### Concepts covered
- What "asymmetric" actually means (vs. symmetric).
- The trapdoor function — easy forward, impossibly hard backward.
- Why factoring `n` is hard but multiplying `p·q` is easy.
- Why `e = 65537` is chosen for real RSA.
- Euler's theorem and why `e·d ≡ 1 (mod φ(n))` is the heart of RSA.
- The elliptic-curve group law (geometric + algebraic).
- Why the discrete logarithm on a curve is the hard problem behind ECDH.
- Forward secrecy and ephemeral DH.
- Why both will eventually fall to Shor's algorithm — and what
  replaces them (ML-KEM and ML-DSA in CNSA 2.0).

## Implementation notes

Everything is in one file (`index.html`) — HTML, CSS, and a from-scratch
JavaScript implementation including:

- BigInt-based modular arithmetic (`gcd`, extended Euclidean, `modPow`,
  `modInverse`).
- Square-and-multiply trace builder so the UI can scrub through every
  step of the modular exponentiation.
- Elliptic curve point addition and doubling over F<sub>p</sub>,
  exact algebra of the slope λ for both same-point doubling and
  distinct-point addition.
- Curve point enumeration (every (x, y) satisfying the curve equation)
  and the order-19 cyclic group of (G).

Verified against:

- RSA round-trip on three parameter sets, including
  `(p, q, e) = (61, 53, 17) → d = 2753`.
- All 19 multiples of `G = (5, 1)` matched against a hand-computed table.
- Diffie-Hellman shared-secret symmetry across multiple `(a, b)` choices.

This implementation is **not constant-time** and is only meant for
teaching. It uses tiny primes and a 17-element field — no actual
encryption is taking place. Real RSA uses 2048-bit primes and real
ECDH uses curves like P-256 or X25519 with 256-bit scalars.

## Part of

This is one app in a small, growing collection of cryptography
demonstrations at <https://theqissilent.app/>.

## License

The MIT License (MIT)

Copyright (c) 2026 Jim Walker (<https://www.linkedin.com/in/jimwalker80/>)
