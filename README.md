# Networkwalks Cybersecurity Internship - Week 3

## Password Cracking with John the Ripper and Networkwalks Tools

**Pentester:** Olawoyin Samuel  
**Batch:** B084  
**Date:** [Your Submission Date]

---

## Overview

This week focused on password cracking—recovering passwords from encrypted files. The target was `My Locked PDF1.pdf`, a password-protected PDF. I used two methods: Networkwalks online tools (PM2) and John the Ripper (PM1).

The lab explicitly warned: *"Do not assume a single approach will work for all 3 files."* That warning proved accurate, as I had to pivot my approach mid-lab.

---

## W3-PM2: Networkwalks Online Tools

**Tool:** Networkwalks Hash Calculator + Password Cracker

**Process:**
1. Uploaded `My Locked PDF1.pdf` to the Hash Calculator.
2. Extracted the `$pdf$` hash.
3. Pasted the hash into the Password Cracker.

**First Attempt (Failed):**
The built-in wordlist (100 passwords) returned "ACCESS DENIED." The password was not in the list.

**Second Attempt (Successful):**
I pivoted to a larger wordlist. The Password Cracker successfully cracked the hash.

**Result:** `good-luck`

---

## W3-PM1: John the Ripper

**Tool:** John the Ripper + rockyou.txt

**Process:**
1. Saved the extracted hash to `hash1.txt`.
2. Ran:
   ```bash
   john --wordlist=/usr/share/wordlists/rockyou.txt hash1.txt
   ```
3. John cracked the hash in 7 seconds.

**Result:** `good-luck`

**Verification:** Opened `My Locked PDF1.pdf` with `good-luck`. Successfully decrypted the file.

---

## Lessons Learned

**1. Wordlist selection matters.**
The built-in 100-password list failed. `rockyou.txt` succeeded. A dictionary attack is only as effective as the wordlist used.

**2. Verify the crack.**
Do not assume a cracked password is correct. Always open the file to confirm.

**3. Document the friction.**
The "ACCESS DENIED" error was not a failure—it was a data point. It told me the password was not common. That informed my pivot to a larger wordlist.

---

## Files in This Repository

| File | Description |
|------|-------------|
| John the Ripper showing `good-luck` |
| `W3-PM2_Cracker_Cracked.png` | Networkwalks Password Cracker showing `hash values` |
| `Opened_PDF.png` | Decrypted PDF contents |

---

**- End of README -**
