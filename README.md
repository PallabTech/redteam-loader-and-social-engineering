# Custom C++ Loader and Healthcare Phishing Campaign

## Project Overview

This repository contains a custom C++ loader designed to deliver encrypted shellcode via process injection with AMSI bypass techniques. It supports a multi-stage healthcare-themed phishing campaign conceptualized to deliver the payload in a realistic attack chain.

---

## Contents

- `loader.cpp` – Custom C++ loader with AMSI bypass, XOR decryption, and process injection.
- `encrypt_shellcode.py` – Python script for simple shellcode encryption.
- `report.pdf` – Detailed project report including methodology, experiments, and results.
- Additional documentation and social engineering email templates.

---

## Features

- AMSI bypass implementation to evade basic Windows Defender script scanning.
- XOR encryption of shellcode for basic obfuscation.
- Injection into a suspended `notepad.exe` process and execution of the shellcode.
- Multi-stage phishing email design crafted around healthcare compliance themes.

---

## Usage Instructions

1. Generate shellcode using Metasploit or your preferred tool.
2. Encrypt the shellcode with `encrypt_shellcode.py`.
3. Paste the encrypted shellcode bytes into `loader.cpp` shellcode array.
4. Cross-compile the loader on Kali Linux:

