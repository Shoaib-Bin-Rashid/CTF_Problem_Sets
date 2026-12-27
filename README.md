# CTF Problem Sets

> Original CTF challenges authored by **Shoaib Bin Rashid** (`R3D_XplOiT`) for
> practice sessions and workshops with the RUET Cyber Security Club (RCSC).

This repository holds the challenges I have *written* (as opposed to
[writeups of challenges I have solved](https://github.com/Shoaib-Bin-Rashid/CTF_Writeups)).
Each task ships a short, story-framed problem statement and any files a solver
needs. They are beginner-to-intermediate crypto puzzles designed to teach one
concept at a time.

> **Use.** These are teaching challenges for learners in authorised practice
> settings. Feel free to try them, host them for a club session, or adapt them
> with credit. The solutions are intentionally left out of this repository so the
> challenges stay solvable.

## Challenge index — Cryptography

| # | Challenge | Concept |
|---|-----------|---------|
| 01 | [Basic XOR](./Cryptography/Task_01_Basic_XOR) | Single-byte XOR with a known key |
| 02 | [XOR It Re Baba!](./Cryptography/Task_02_XOR%20It%20Re%20Baba!) | Repeating-key XOR |
| 03 | [ROTten AK47](./Cryptography/Task_03_ROTten%20AK47) | ROT / Caesar rotation |
| 04 | [Basic RSA](./Cryptography/Task_04_Basic_RSA) | Textbook RSA with a factorable modulus |
| 05 | [MonoPrime](./Cryptography/Task_05_MonoPrime) | RSA where the modulus is a single prime |
| 06 | [Captain Crypto's Rookie Mistake](./Cryptography/Task_06_Captain_Crypto%E2%80%99s_Rookie_Mistake) | RSA key-reuse / small-exponent slip |
| 07 | [Guess The Hash](./Cryptography/Task_07_Guess_The_Hash) | Identifying and cracking a hash |
| 08 | [Roll The Brute](./Cryptography/Task_08_Roll_The_Brute) | Brute-forcing a weak keyspace |
| 09 | [The Unbreakable](./Cryptography/Task_09_The_Unbreakable) | One-time-pad misuse |
| 10 | [The Encrypted Committee](./Cryptography/Task_10_The_Encrypted_Committee) | Hastad-style broadcast scenario |
| + | [The Altered Territories](./Cryptography/The%20Altered%20Territories) | Bonus challenge |

## Structure

```
Cryptography/
└── Task_NN_<Name>/
    ├── Readme.md     <- story-framed problem statement
    └── <files>       <- any ciphertext / data the solver needs
```

## Author

**Shoaib Bin Rashid** — [GitHub](https://github.com/Shoaib-Bin-Rashid) ·
[LinkedIn](https://www.linkedin.com/in/shoaib-bin-rashid/)

## License

MIT — see [LICENSE](./LICENSE). You may reuse and adapt these challenges with
attribution.
