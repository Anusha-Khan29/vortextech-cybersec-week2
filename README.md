# Hands-On with Basic Security Tools

**Internship Task – Vortex Tech**
**Author:** Anosha

## Overview

This task covers two basic hands-on security exercises: building a simple password strength checker in Python, and performing a network port scan using Nmap on Kali Linux.

## Part 1: Password Strength Checker

A Python script was written to evaluate password strength based on:
- Minimum length (8 characters)
- Character variety (uppercase, lowercase, digits, special characters)
- A check against a small list of common passwords (e.g. `123456`, `password`, `qwerty`)

The script takes a password as input at runtime, scores it based on how many checks pass, and prints a rating — **Weak**, **Medium**, or **Strong** — along with specific feedback on how to improve it.


## Part 2: Port Scanning with Nmap

A scan was performed :
- Run basic scan
- Detailed scan with version detetction flag
- Scanning Router 





## Conclusion

Weak passwords and open ports represent the same core risk: unnecessary exposure. A weak or reused password can be guessed or reused across accounts, while an open, unneeded port expands the attack surface for a network. Neither requires a sophisticated attacker — both are usually the first things checked. Good password hygiene (length, variety, uniqueness) and closing unused ports are simple, low-cost steps that meaningfully reduce real-world risk.




