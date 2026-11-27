# Mediroza General Hospital — Penetration Testing & Security Assessment

**Author:** Islam Tamer  
**Cohort / Batch:** Week 4 — Batch B084  
**Target:** `medirozahospital.com` (Networkwalks Controlled Penetration Testing Lab)  
**Repository:** `mediroza-hospital-pentest`  

> **About This Repository:** End-to-end penetration testing report and methodology write-up for **Mediroza General Hospital** (`medirozahospital.com`) covering `robots.txt` reconnaissance, SQL injection authentication bypass, PDF hash extraction and John the Ripper password cracking, metadata forensics, and unauthenticated database backup exposure.

---

## Executive Summary
During the security assessment of **Mediroza General Hospital** (`medirozahospital.com`), multiple critical vulnerabilities were identified and chained together across the patient portal, encrypted pathology reports, and web server directory configuration. Exploiting these weaknesses resulted in unauthorized portal access, decryption of protected patient documents, and full access to an exposed internal HR and corporate governance database backup.

### Key Impact Summary
- **Authentication Bypass:** Full unauthenticated access gained to the Patient Portal via SQL Injection.
- **Cryptographic Compromise:** All 3 encrypted PDF pathology reports cracked and decrypted.
- **Database Exposure:** Unauthenticated access to the `mediroza_hr` database backup (`mediroza_db_backup_2019.sql`), exposing confidential employee payroll records (30 staff members) and corporate shareholder equity records (10 shareholders). *(Note: All extracted PII, salary figures, and shareholder records have been redacted from this public repository.)*

---

## Methodology & Phases Executed

### Phase 1: Web Reconnaissance & Enumeration
- Inspected public web configuration and crawler directives at `https://medirozahospital.com/robots.txt`.
- Identified restricted internal paths disclosed in `robots.txt` (`/patient/`, `/staff/`, `/old/`).

### Phase 2: Patient Portal Authentication Bypass (SQL Injection)
- Tested the Patient Portal (`/patient/`) login form for input validation and SQL injection vulnerabilities.
- Bypassed authentication using the SQL injection payload `admin'-- -`.
- Gained unauthorized access to patient pathology records and downloaded three password-protected PDF files (`patient_report_1.pdf`, `patient_report_2.pdf`, and `patient_report_3.pdf`).

### Phase 3: PDF Hash Extraction, Password Cracking & Metadata Forensics
- Extracted the PDF encryption hashes (PDF 1.4 Standard Security Handler Revision 3, 128-bit RC4) using `pdf2john`.
- Cracked all three PDF passwords using **John the Ripper (JtR)** with the **Networkwalks (`nw`) wordlist**:
  ```bash
  john --wordlist=nw_wordlist.txt pdf_hashes.txt
