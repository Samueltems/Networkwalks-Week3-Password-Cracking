# Week 3: Password Cracking

**Pentester:** Olawoyin Samuel
**Batch:** B084

## W3-PM2: Networkwalks Tools
- Extracted hash from `My Locked PDF1.pdf` using Hash Calculator.
- Cracked with Password Cracker.
- **Password: `good-luck`**

## W3-PM1: John the Ripper
- Saved hash to `hash1.txt`.
- Ran `john --wordlist=/usr/share/wordlists/rockyou.txt hash1.txt`
- **Password: `good-luck`**

## Lessons Learned
- The built-in 100-password list failed. Pivoting to `rockyou.txt` succeeded.
- Wordlist selection is critical in dictionary attacks.
