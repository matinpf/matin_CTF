# matin_CTF

A small personal toolkit of classical-cipher helpers and write-ups that I built in 2019 while playing cryptography challenges in Capture the Flag (CTF) competitions.

## Contents

| File | Description |
| --- | --- |
| `Caesar_Ciphe_Decrypt.py` | Breaks a Caesar cipher by trying all 26 shifts and using letter frequencies to spot English plaintext. |
| `Vinegar.py` | Vigenère cipher encryption and decryption. |
| `write up/` | Solution scripts for past challenges: *Vinegar* from TJCTF 2018 and *C2: flipping-bits* from Square CTF 2018. |

## Running it

Requires Python 3 and only the standard library. Each script can be run on its own, for example:

```bash
python Vinegar.py
```

Note: the file names in `write up/` contain a colon, which Windows does not allow, so on Windows the repository can only be fully checked out under WSL or Linux.
