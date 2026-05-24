# Cryptography Visualization Platform

An interactive web app that visualizes **Elliptic Curve Cryptography (ECC)**
and **AES encryption** with step-by-step calculations and animations.

🔗 **Live demo**: *(open index.html in any browser)*

## What it does

### Elliptic Curve Cryptography (ECC)
- Configure curve parameters a, b and prime field p for y² = x³ + ax + b
- Visualizes all points on the curve over the selected finite field
- Validates curve parameters (discriminant check)
- Simulates **ECC Diffie-Hellman key exchange** between Alice and Bob
  — select generator point G, set private keys, compute public keys and shared secret step by step

### AES
- Interactive **S-Box** table with substitution visualization
- **AES Encryption** with step-by-step round breakdown
- **AES Decryption** with inverse operations shown

## Tech Stack

Pure HTML5 + CSS3 + JavaScript — no install needed.
Uses Bootstrap 5 and Font Awesome via CDN.

## Usage

```bash
open index.html
```

Navigate between tabs: ECC Params → ECC Key Exchange → AES S-Box → AES Encryption → AES Decryption

## Author

KOHIL Islam – USTHB, Cryptographie / Algèbre, 2025–2026
