# Slim Cipher

A lightweight educational block cipher written in Python. It encrypts text using a Feistel network with S-box/P-box substitution and permutation, 16 rounds, and 16-bit blocks.

## Features

- Feistel network structure with 16 rounds
- Custom S-box and P-box for confusion and diffusion
- 16-bit block cipher with key-scheduling
- Encrypt/decrypt any plaintext (letters, numbers, symbols)
- Interactive mode: enter your own message and secret key
- Built-in sample test cases
- Recovers the original plaintext after decryption

## How It Works

1. **Text → Blocks** — The message is encoded to UTF-8, prefixed with its length, padded to even bytes, and split into 16-bit blocks.
2. **Key Schedule** — The secret key is mixed into a state and rotated to derive one round key per round (16 total).
3. **Feistel Rounds** — Each round XORs the right half with a round key, passes it through the S-box (substitution) and P-box (permutation), then swaps halves.
4. **Blocks → Text** — Decryption reverses the rounds with the keys in reverse order and strips padding/length to recover the plaintext.

## How to Run

Requires Python 3.

```bash
python "slim cipher.py"
```

You'll get a menu:

```
1. Encrypt and decrypt a plaintext message
2. Run sample test cases
3. Exit
```

### Option 1 — Interactive

Enter any plaintext and a secret key. The program shows the plaintext blocks, ciphertext blocks (hex), and the recovered plaintext.

### Option 2 — Sample Test Cases

Runs preset cases such as:

| Plaintext | Key |
|-----------|-----|
| HELLO     | health |
| CSE461    | cse461 |
| 12345     | slim |
| IoHT security! | security |

## Files

- `slim cipher.py` — the full implementation (cipher, key schedule, I/O, tests)
- `Security project report (slim).pdf` — accompanying project report
- `.gitignore` — excludes Python bytecode caches

## Disclaimer

This is a toy/educational cipher. **Do not use it for real security.** It is not cryptographically secure and is intended for learning about Feistel networks, S-boxes, P-boxes, and block-cipher structure.
