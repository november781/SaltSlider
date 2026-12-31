# SaltSlider

A Python tool that matches a MD5 and SHA-1 hashes against a precomputed table built from a wordlist. Created for an Applied Cybersecurity class project. 

This is not actually a RainbowTable, it is a full lookup table. Instead of using hash chains and redcution functions to save disk space; this project stores ever hash and trades disk and memory for simplicty and lookup speed.

## How it works
1. Reads a wordlist and hashes each password with MD5 and SHA-1.
2. If you provide a salt, the program inserts it at every possible position in each password and hashes each variation.
2. Looks up the hashes you enter and reports the matching password and algorithm.
4. Optionally saves the table as a compressed file for reuse or expansion later.

## Usage
Uses only the Python standard libary. Wordlists must be supplied separetly.

```
python raibowtable.py
```

`testpass.py` picks a random password from a user-supplied wordlist, inserts a salt at a random position, and prints the hashes to test against.

## Limitations
- The salt must be known, and can only be used once per run
- Salted tables grow quickly as a function of password lenght: 8-character passwords create 9 variations and 18 hashes
- non-UTF-8 encoding can break the wordlist reading in both `rainbowtable.py` and `testpass.py` 
- Only tables you have created should be loaded. Python's `pickle` can run code when loading from an untrusted file.

Created and intended for educational use only.
