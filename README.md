Based on the OWASP Application Security Verification Standard 5.0.0
(https://github.com/OWASP/ASVS) by the OWASP Foundation, licensed under
CC BY-SA 4.0. Changes: requirement descriptions shortened, STRIDE
categories added.

This mapping is licensed under CC BY-SA 4.0.

## Files

| File | Contents |
|---|---|
| `STRIDE-ASVS-mapping.xlsx` | The whole mapping in one spreadsheet, a sheet per category, for reading |
| `spoofing.csv` | Spoofing (123 requirements) |
| `tampering.csv` | Tampering (136) |
| `repudiation.csv` | Repudiation (15) |
| `information-disclosure.csv` | Information Disclosure (108) |
| `denial-of-service.csv` | Denial of Service (40) |
| `elevation-of-privilege.csv` | Elevation of Privilege (47) |

Every CSV has the same columns:

| Column | Example |
|---|---|
| ASVS Chapter | V6 Authentication |
| Section | Password Security |
| Req ID | V6.2.1 |
| Level | L1 |
| Requirement Description | Verify user-set passwords are at least 8 characters. |

## How to read it

- A requirement is listed under every threat it helps prevent, so the same
  ID can appear in several files. For example, output encoding is under
  Tampering, and command injection is under Tampering, Information
  Disclosure and Elevation of Privilege.
- Descriptions are shortened. Check the official ASVS text before relying
  on a requirement: the short version leaves out examples and some detail.
- Levels are as in ASVS: L1 is the baseline, L2 is for most applications
  handling sensitive data, L3 is for the most critical ones.

## Coverage

327 of the 345 ASVS 5.0.0 requirements are mapped. The other 18 are left
out on purpose, because they fit no STRIDE category well. Most of them ask
for documentation (V2.1.1, V2.1.2, V3.1.1, V6.1.3, V7.1.3, V11.1.1,
V11.1.4, V13.1.1, V15.1.1); the rest are V3.3.2, V3.4.7, V4.1.2, V5.4.1,
V6.3.5, V6.3.7, V7.4.4, V7.5.2 and V11.2.2.

## Source

OWASP ASVS 5.0.0: https://github.com/OWASP/ASVS

Requirement IDs and levels follow that version. Other ASVS versions
number requirements differently, so this mapping does not apply to them.
