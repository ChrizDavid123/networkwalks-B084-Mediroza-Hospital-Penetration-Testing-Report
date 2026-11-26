# Mediroza General Hospital — Black-Box Penetration Testing Report

A structured black-box penetration testing and vulnerability assessment conducted on the **Mediroza General Hospital** web infrastructure (`https://medirozahospital.com`) as part of the **NetworkWalks Internship (Week 4)**.

## ⚠️ Disclaimer
This security assessment was conducted strictly within authorized scope for educational and research purposes under the supervision of the NetworkWalks security team. Do not apply these techniques against unauthorized targets.

---

## 📋 Assessment Overview

* **Pentester:** Chrizlen Dave P. Rollan
* **Batch:** BO84-NETWORKWALKS
* **Module:** WK4 Mediroza (Penetration Testing Project)
* **Target:** `https://medirozahospital.com`
* **Testing Type:** Black-Box Web Application Penetration Test

---

## 🛠️ Methodology & Tools Used

The engagement followed a four-phase penetration testing workflow:
1. **Reconnaissance & Footprinting:** Identified active WAF protection (`wafw00f`) and enumerated hidden paths via `robots.txt` (`curl`).
2. **Initial Access:** Identified and exploited a SQL Injection vulnerability on the patient login portal (`/patient/login.php`) to bypass authentication.
3. **Data Extraction:** Retrieved exposed database backups (`mediroza_db_backup_2019.sql`) and encrypted patient pathology PDFs.
4. **Password Cracking:** Extracted PDF hashes and performed dictionary attacks (`John the Ripper` & NetworkWalks cracking tools) to recover plaintext passwords.

### Tools
* **Kali Linux** (`wafw00f`, `curl`, `John the Ripper`)
* **Browser Developer Tools**
* **NetworkWalks Hash Calculator & Password Cracker**

---

## 🔍 Key Findings Summary

| Vulnerability | Affected Endpoint / File | Severity |
| :--- | :--- | :---: |
| **SQL Injection (Authentication Bypass)** | `/patient/login.php` | **Critical** |
| **Unprotected Database Backup Exposure** | `/old/mediroza_db_backup_2019.sql` | **High** |
| **Weak PDF Encryption / Predictable Passwords** | `patient_report_1.pdf` – `3.pdf` | **High** |
| **Sensitive Path Disclosure via `robots.txt`** | `/robots.txt` | **Medium** |
| **Verbose Database Error Leakage** | `/patient/login.php` (`mysqli_query()`) | **Medium** |

---

## 🛡️ Recommended Remediations

* **Parameterized Queries:** Replace raw SQL concatenation with prepared statements (`PDO` or `mysqli_prepare()`) to eliminate SQL injection vectors.
* **Backup & Directory Hardening:** Remove legacy `.sql` backups from public web roots and disable directory indexing.
* **Strong Encryption & Password Policies:** Enforce high-entropy passwords and AES-256 encryption for sensitive patient documents.
* **Proper Access Controls:** Protect sensitive directories with server-side authentication rather than relying on `robots.txt` disallow rules.
* **Error Suppression:** Disable verbose database errors (`display_errors = Off`) in production environments.

---

## 📄 Repository Contents
* `Week_4_Penetration_Testing_Report.pdf` — Full technical report including proof-of-exploitation screenshots, risk ratings, and detailed remediation steps.
