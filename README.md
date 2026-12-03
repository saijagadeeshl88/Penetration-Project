# Penetration-Project

# Penetration Testing Report: Mediroza General Hospital

**Target:** `https://medirozahospital.com`  
**Assessment Type:** External Black-Box Web Application Assessment (Lab Environment)  
**Author:** Lingannagari Sai Jagadeesh  
**Date:** 03 <img width="1226" height="1266" alt="Screenshot 2026-12-03 220423" src="https://github.com/user-attachments/assets/becd4464-3436-4ccd-b7d9-7a714ae55777" />
<img width="1248" height="1284" alt="3rd person" src="https://github.com/user-attachments/assets/d809b8f3-3eab-4217-aa53-dc6c0504f1a2" />
<img width="1242" height="1240" alt="2nd person" src="https://github.com/user-attachments/assets/6daa173b-57e8-413a-9d6d-e7fe2a850042" />
<img width="1242" height="1272" alt="1st person" src="https://github.com/user-attachments/assets/83269f71-f4d0-4725-9d24-795d2a94c32c" />
December 2026  

---

## 1. Executive Summary
An external security assessment was conducted against the web infrastructure of **Mediroza General Hospital** (`medirozahospital.com`). The objective was to identify exposed directories, misconfigured storage permissions, and weak cryptographic controls on confidential files. 

The assessment uncovered critical information disclosure vulnerabilities that allowed unauthenticated access to **encrypted patient pathology reports** and an **internal database backup** containing employee payroll and corporate shareholder records.

### Risk Summary
| ID | Finding | Severity | Status |
| :--- | :--- | :--- | :--- |
| **VULN-01** | Exposed Server Directories & Unauthenticated Backup File Access | **Critical** | Exploited |
| **VULN-02** | Weak Password Policy on Confidential Patient PDF Reports | **High** | Exploited |

---

## 2. Scope & Methodology
* **Target Domain:** `https://medirozahospital.com`
* **Methodology:** Reconnaissance & Directory Enumeration $\rightarrow$ File Retrieval $\rightarrow$ Offline Password Auditing $\rightarrow$ Data Analysis
* **Tools Used:** Web Browser / `curl`, Directory Enumeration Tools, PDF Password Cracking Utilities (`pdfcrack` / `john` / Python)

---

## 3. Technical Findings & Proof of Concept (PoC)

### VULN-01: Exposed Internal Database Backup (Salaries & Shareholder Records)
* **Severity:** Critical
* **Description:** Misconfigured web server permissions exposed an internal database backup dated **27 August 2019** (`Employee Salaries & Shareholder Details`). Unauthenticated users could browse and download internal corporate and financial records directly from the web root.
* **Impact:** Full exposure of compensation data for 30 employees (total monthly payroll of **R 2,027,000.00**) and corporate ownership stakes across 10 shareholders.
* **Extracted Data Sample:**
  * **Top Payroll Records:** Dr. Johan van der Merwe (Medical Director – R 160,000.00/mo), Sarah Botha (CFO – R 152,000.00/mo), Dr. Rajesh Naidoo (Chief Pathologist – R 138,000.00/mo).
  * **Top Shareholders:** Dr. Rajesh Naidoo (18.00% / 180,000 Ordinary shares), Cedar Health Holdings (Pty) Ltd (15.00% / 150,000 Ordinary shares), Dr. Johan van der Merwe (12.00% / 120,000 Ordinary shares).
* **Evidence:** See `evidence/04_payroll_shareholders.png`

---

### VULN-02: Weak Encryption Passwords on Confidential Patient Pathology Reports
* **Severity:** High
* **Description:** Three password-protected PDF pathology reports were discovered in exposed patient storage directories. Offline dictionary and brute-force attacks successfully cracked the passwords protecting all three files, revealing sensitive Protected Health Information (PHI).
* **Steps to Reproduce:**
  1. Locate and download the three encrypted pathology report PDFs from the exposed storage directory.
  2. Extract the PDF hashes / run an offline dictionary attack (e.g., `pdf2john` + `john` or `pdfcrack`).
  3. Decrypt and inspect the medical records.
* **Compromised Patient Records Summary:**

| File / Ref No. | Patient Name | Patient ID | DOB | Key Clinical Findings Extracted |
| :--- | :--- | :--- | :--- | :--- |
| `LR-2024-1187` | Sipho Dlamini | `MG-P-10231` | 1984-06-12 | Elevated White Cell Count (`11.8 x10^9/L`); Ref: Dr. Anita Naicker |
| `LR-2024-1192` | Priya Reddy | `MG-P-10244` | 1991-02-28 | High Total Cholesterol (`6.4 mmol/L`), LDL (`4.1`), Triglycerides (`1.8`); Ref: Dr. Johan van der Merwe |
| `LR-2024-1205` | Emily Thompson | `MG-P-10258` | 1978-09-03 | Low Haemoglobin (`11.4 g/dL`), Ferritin (`9 ug/L`), Vitamin D (`42 nmol/L`); Ref: Dr. Ahmed Kara |

* **Evidence:** See `evidence/01_patient_report_1.png`, `evidence/02_patient_report_2.png`, and `evidence/03_patient_report_3.png`

---

## 4. Remediation Recommendations
1. **Remove Sensitive Files from Public Web Root:** Move all SQL backups, administrative exports, and patient documents outside the publicly accessible web directory (`public_html` / `/var/www/html`).
2. **Disable Directory Listing:** Configure the web server (Apache/Nginx) to disable directory indexing (`Options -Indexes` in Apache or `autoindex off;` in Nginx).
3. **Enforce Authenticated Access Controls:** Replace static, password-protected PDF downloads with an authenticated patient portal requiring role-based access control (RBAC) and multi-factor authentication (MFA).
4. **Strengthen Cryptographic Standards:** Where document encryption is required, enforce strong, randomly generated high-entropy passphrases rather than predictable dictionary words or numeric sequences.

---

## 5. Disclaimer
This assessment was conducted strictly for educational and academic evaluation purposes within an authorized lab environment.
