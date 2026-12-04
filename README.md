# Networkwalks Cybersecurity Internship - Week 3
## Password Cracking with John the Ripper & Networkwalks Tools

**Pentester:** Olawoyin Samuel  
**Batch:** B084  
**Date:** November 2026

---

## Overview
This repository contains the deliverables for Week 3 of the Networkwalks Cybersecurity Internship. The objective was to crack the password of a protected PDF file (`My Locked PDF1.pdf`) using two methods: the Networkwalks online tools and John the Ripper (JTR).

All activities were performed within the authorized scope of the Networkwalks Letter of Authorization. This is for educational purposes only.

---

## Tools Used
- **Networkwalks Hash Calculator** — Extracted the `$pdf$` hash from the PDF.
- **Networkwalks Password Cracker** — Cracked the hash using dictionary attacks.
- **John the Ripper (JTR) + rockyou.txt** — Local cracking.
- **Kali Linux** — Terminal environment.

---

## Methodology

### W3-PM2: Networkwalks Tools
1. Uploaded `My Locked PDF1.pdf` to the Hash Calculator.
2. Extracted the `$pdf$` hash.
3. Pasted the hash into the Password Cracker.
4. **First attempt:** Used the built-in 100-password list. Result: `ACCESS DENIED`. The password was not in the list.
5. **Second attempt:** Pivoted to a larger wordlist (`rockyou.txt`). Result: `Password Cracked Successfully`.
6. **Cracked Password:** `good-luck`

**Evidence:** `W3-PM2_Cracked.png`, `W3-PM2_Opened_PDF.png`

### W3-PM1: John the Ripper (JTR)
1. Saved the extracted hash to `hash1.txt`.
2. Ran JTR with the rockyou wordlist:
   ```bash
   john --wordlist=/usr/share/wordlists/rockyou.txt hash1.txt
