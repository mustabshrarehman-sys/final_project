# Mediroza General Hospital – Penetration Test Report

> ⚠️ **Educational project.** This report documents a black-box penetration test carried out in a controlled training environment (Networkwalks, Week 4 Pentest Project) against a fictional target, with written client authorisation covering every technique described. None of the techniques in this repo should ever be used against a system without explicit written permission from its owner.

**Client:** Mediroza General Hospital
**Prepared by:** Networkwalks (Week 4 Pentest Project)
**Target:** https://medirozahospital.com
**Engagement type:** Black-box Pentest
**Duration:** 5 days
**Authorisation:** Written authorisation granted by the client for all testing described in this report
**Classification:** CONFIDENTIAL – for the client's authorised recipients only

---

## Table of Contents

1. [Executive Summary](#01-executive-summary)
2. [Scope and Methodology](#02-scope-and-methodology)
3. [Findings and Proof of Exploitation](#03-findings-and-proof-of-exploitation)
4. [Risk Rating](#04-risk-rating)
5. [Recommendations and Remediation](#05-recommendations-and-remediation)
6. [Appendix A – Evidence Index](#appendix-a--evidence-index)
7. [Appendix B – Document Control](#appendix-b--document-control)

---

## 01. Executive Summary

Networkwalks was engaged to carry out a black-box penetration test of Mediroza General Hospital's web infrastructure at **https://medirozahospital.com**, with written client authorisation. The engagement progressed through four milestones: gaining access to the patient portal, defeating the protection on the files retrieved, pivoting from those files to a critical server-side exposure, and reporting.

Testing found that the patient portal (`/patient/portal.php`) exposed three patients' confidential pathology reports as password-"protected" PDF downloads. The PDFs' protection was weak on two counts: the files could be fully viewed in a standard PDF reader without any password at all, and the owner-level password that did exist was crackable in seconds using common weak-password guesses (`123456`, `password`, `!@#$%^&`). Metadata embedded in one of the three recovered PDFs contained an internal comment from an IT staff member, left over from a prior site migration, revealing that a database backup had been moved to an `/old` directory rather than deleted. That backup was subsequently retrieved and found to contain the hospital's **entire staff payroll** (30 employees, including national ID numbers and monthly salaries) and its **complete shareholder register** (10 shareholders) in plain text.

**Overall risk to the client: CRITICAL.** A chain starting from a single weakly-protected patient portal led to full disclosure of patient health data, staff personal and financial data, and the hospital's ownership structure.

| Severity | Count |
|---|---|
| Critical | 2 |
| High | 2 |
| Medium | 1 |
| Low | 1 |

---

## 02. Scope and Methodology

### 2.1 Scope

| Item | Detail |
|---|---|
| Target | https://medirozahospital.com |
| In scope | The target domain and its web infrastructure |
| Out of scope | Social engineering, denial of service, testing outside the agreed domain |
| Testing type | Black-box |
| Authorisation | Client provided written authorisation to conduct security testing on their web infrastructure |

### 2.2 Methodology

Testing followed a standard black-box web application methodology:

1. Reconnaissance of the target site and its patient-facing portal
2. Identification of the "My Reports" download feature and the files it exposed
3. Analysis of the PDF files' protection mechanism
4. Password recovery against each file's encryption
5. Metadata and content analysis of the recovered files
6. Follow-up retrieval of a server-side resource identified through that analysis
7. Risk analysis and reporting

### 2.3 Tools Used

| Tool | Purpose |
|---|---|
| Web browser (Firefox, Kali Linux) | Portal navigation and file retrieval |
| `qpdf` | Removing/cracking PDF password protection (`--password` / `--decrypt`) |
| Networkwalks Hash Extractor (course-provided tool) | Extracting the crackable password hash from each PDF's encryption dictionary |
| Password-cracking tool | Cracking the extracted hashes to recover the three PDFs' owner passwords |
| `exiftool` | Extracting document metadata (author, creator, comments, subject) from the recovered PDFs |
| PDF reader/editor | Visual inspection of recovered report contents |

### 2.4 Limitations

- Testing was limited to the target domain only, per the rules of engagement; no social engineering or denial-of-service techniques were used.
- The assessment focused on the path demonstrated by the three milestones (portal → file protection → metadata pivot) rather than a full infrastructure sweep.
- Passwords for the three PDFs were recovered by targeted guessing of common weak passwords rather than full dictionary/brute-force attack, since each password proved to be a trivially common value.

---

## 03. Findings and Proof of Exploitation

### Finding 1 – Unrestricted Access to Multiple Patients' Confidential Reports via Patient Portal

**Affected asset:** `medirozahospital.com/patient/portal.php` ("My Reports")
**Category:** Broken access control

**Description:** The patient portal's "My Reports" page returned confidential pathology lab reports for **three different patients** (S. Dlamini, P. Reddy, E. Thompson) from a single portal session, with download links offered directly on the page. A patient portal should scope a user's session to that patient's own records only; here, reports belonging to unrelated patients were retrievable from the same page.

**Proof of exploitation:**

- Screenshot 1 (`Screenshot_2026-12-01_160821.png`): the "My Reports" page at `medirozahospital.com/patient/portal.php`, listing three downloadable, password-marked PDF reports for Dlamini (Lab Ref LR-2024-1187), Reddy (LR-2024-1192) and Thompson (LR-2024-1205).

![Screenshot 1 – My Reports page listing 3 patients' PDF downloads](./screenshots/Screenshot_2026-12-01_160821.png)

**Impact:** Any party who can reach this page can obtain pathology reports belonging to patients other than themselves, a direct breach of patient confidentiality.

---

### Finding 2 – PDF Reports Readable Without a Password Despite Being Marked "Password Protected"

**Affected asset:** The three downloaded PDF reports
**Category:** Cryptographic failure / security misconfiguration

**Description:** Although the portal advertised the reports as password-protected ("PDF (encrypted)"), each PDF opened and displayed its full confidential content in a standard PDF viewer **without any password being entered**. This indicates the files were protected only by an owner/permissions password (restricting printing or editing) and not by a user/open password that would actually prevent viewing — the protection advertised to patients did not function as described.

**Proof of exploitation:**

- Screenshots 2–4 (`Screenshot_2026-12-01_163004.png`, `163126.png`, `164042.png`): each of the three PDFs (`patient_report_1.pdf`, `patient_report_2.pdf`, `patient_report_3.pdf`, each tab-labelled "SECURED") open and fully readable in a PDF editor, with no password prompt, showing full patient name, date of birth, referring doctor and lab results for Dlamini, Reddy and Thompson respectively.

| Screenshot 2 (`patient_report_1.pdf`) | Screenshot 3 (`patient_report_2.pdf`) | Screenshot 4 (`patient_report_3.pdf`) |
|---|---|---|
| ![Screenshot 2](./screenshots/Screenshot_2026-12-01_163004.png) | ![Screenshot 3](./screenshots/Screenshot_2026-12-01_163126.png) | ![Screenshot 4](./screenshots/Screenshot_2026-12-01_164042.png) |

**Impact:** The stated protection gave patients a false sense of confidentiality; the reports were in fact readable by anyone who obtained the file, with no password barrier at all.

---

### Finding 3 – Weak Owner Passwords on PDF Files, Trivially Recovered

**Affected asset:** The three downloaded PDF reports
**Category:** Weak credential / cryptographic strength

**Description:** Although the files could be viewed without a password (Finding 2), each file still carried an owner password restricting operations such as editing. Testers used the Networkwalks Hash Extractor to pull the crackable password hash out of each PDF's encryption dictionary, then ran a password-cracking tool against those hashes (corroborated by direct `qpdf --password` guesses, below) to recover all three owner passwords in seconds, confirming poor password hygiene in how the files were protected at the point of creation.

**Proof of exploitation:**

- Screenshot 5 (`Screenshot_2026-12-01_165648.png`): `qpdf --password=... --decrypt` run against all three files from a Kali Linux terminal, recovering:

| File | Recovered password |
|---|---|
| `patient_report_1.pdf` | `123456` |
| `patient_report_2.pdf` | `password` |
| `patient_report_3.pdf` | `!@#$%^&` |

![Screenshot 5 – qpdf recovering the three owner passwords](./screenshots/Screenshot_2026-12-01_165648.png)

- Screenshot 6 (`Screenshot_2026-12-01_165702.png`): the resulting decrypted files (`report_1_open.pdf`, `report_2_open.pdf`, `report_3_open.pdf`) saved to disk.

![Screenshot 6 – decrypted files saved to disk](./screenshots/Screenshot_2026-12-01_165702.png)

- Screenshots 7–9 (`165816.png`, `165836.png`, `165849.png`): each decrypted file opened and confirmed to show the full pathology report for Thompson, Reddy and Dlamini respectively — Haemoglobin, White Cell Count, lipid profile and related results all legible.

| Screenshot 7 (Thompson) | Screenshot 8 (Reddy) | Screenshot 9 (Dlamini) |
|---|---|---|
| ![Screenshot 7](./screenshots/Screenshot_2026-12-01_165816.png) | ![Screenshot 8](./screenshots/Screenshot_2026-12-01_165836.png) | ![Screenshot 9](./screenshots/Screenshot_2026-12-01_165849.png) |

**Impact:** All three of the hospital's top-level/owner passwords used exactly the kind of values (`123456`, `password`, a short special-character string) that any basic password-cracking attempt defeats in seconds, demonstrating no meaningful protection was actually in place.

---

### Finding 4 – Embedded Document Metadata Discloses an Undeleted Database Backup Location

**Affected asset:** `patient_report_3.pdf` (decrypted copy, `report_3_open.pdf`) and the backup it points to
**Category:** Sensitive information disclosure (metadata) → leads to Critical exposure

**Description:** Metadata extraction on the three decrypted PDFs showed that two carried standard system-generated metadata (Author "Mediroza Diagnostics Lab", Creator "Mediroza CMS 1.4.2"), but the third (`report_3_open.pdf`, Thompson's report) carried an **Author field of "j.malik"** — matching the hospital's IT Systems Administrator, Jameel Malik — together with a **Comments field reading: "DB backup moved to /old before site migration, do not delete."** This internal note, left in the file by mistake, directly disclosed the existence and approximate location of a database backup that should never have reached a patient-facing document.

**Proof of exploitation:**

- Screenshot 10 (`Screenshot_2026-12-01_172035.png`): `exiftool report_1_open.pdf` showing Author "Mediroza Diagnostics Lab", Creator "Mediroza CMS 1.4.2", Subject "Full Blood Count".
- Screenshot 11 (`Screenshot_2026-12-01_172110.png`): `exiftool report_2_open.pdf` showing the same standard authoring pattern, Subject "Lipid Profile".
- Screenshot 12 (`Screenshot_2026-12-01_172244.png`): `exiftool report_3_open.pdf` showing **Author: j.malik** and **Comments: "DB backup moved to /old before site migration, do not delete."**

| Screenshot 10 (`report_1_open.pdf`) | Screenshot 11 (`report_2_open.pdf`) | Screenshot 12 (`report_3_open.pdf` — the pivot) |
|---|---|---|
| ![Screenshot 10](./screenshots/Screenshot_2026-12-01_172035.png) | ![Screenshot 11](./screenshots/Screenshot_2026-12-01_172110.png) | ![Screenshot 12](./screenshots/Screenshot_2026-12-01_172244.png) |

**Impact:** This single metadata leak was the pivot point of the entire engagement: it directly led testers to the exposed database backup documented in Finding 5.

---

### Finding 5 – Critical Exposure of the Full HR and Shareholder Database Backup

**Affected asset:** `mediroza_db_backup_2019.sql` (database `mediroza_hr`, hosted per the internal note in an `/old` directory)
**Category:** Sensitive data exposure / security misconfiguration

**Description:** Following the metadata lead in Finding 4, testers retrieved the referenced backup file. It is a full SQL dump, generated by the Mediroza CMS 1.4.2 backup module on 2019-08-27, of the `mediroza_hr` database, containing two tables in plain text:

- **`staff`** — 30 employee records: full name, job title, department, work email, phone number, **national ID number**, **monthly salary (ZAR)** and join date.
- **`shareholders`** — 10 records covering the entire share register: shareholder name, percentage held, shares held and share class.

The file itself carries a header warning that it "contains confidential staff and shareholder records," yet it was left reachable rather than deleted, exactly as the metadata comment in Finding 4 indicated.

**Key verified facts:**

- Backup date: 2019-08-27 02:14:03; database `mediroza_hr`, host `localhost`
- 30 staff records including the Medical Director, CFO, HR Director and clinical/nursing staff, with salaries ranging from roughly R19,000 to R160,000/month
- 10 shareholder records totalling 100% / 1,000,000 shares, including individual clinicians, an external holding company (Cedar Health Holdings) and a family trust
- Three employee join dates (IDs 27, 28, 30) post-date the backup's own generation timestamp, suggesting the file was modified, or the backup process is unreliable, after the original backup date

**Impact:** Full compromise of confidentiality for the hospital's entire workforce and ownership structure in one file — identity-theft-grade personal data (national IDs), confidential remuneration data, and the complete shareholder register, all in plain text with no encryption.

---

## 04. Risk Rating

Ratings reflect likelihood and impact in the context of a healthcare provider holding regulated personal and health information.

| # | Finding | Rating | Justification |
|---|---|---|---|
| 1 | Broken access control on patient portal (multiple patients' reports exposed) | **High** | Direct, repeatable exposure of patient health data to unauthorised viewers; no special skill required. |
| 2 | PDF reports readable with no password despite being marked encrypted | **High** | The advertised protection was entirely absent for viewing; any recipient of the file reads full patient health data. |
| 3 | Weak, trivially-cracked owner passwords on PDFs | **Medium** | Compounds Finding 2: even the nominal protection layer used dictionary-grade passwords crackable in seconds. |
| 4 | Sensitive internal comment embedded in patient-facing PDF metadata | **Medium** | Low effort to find once suspected, but was the direct pivot to a Critical-impact exposure (Finding 5). |
| 5 | Full HR and shareholder database backup exposed in plain text | **Critical** | Single file discloses national IDs, salaries and the entire ownership structure for every staff member and shareholder; no encryption or access control protected it. |

### Regulatory Considerations

Because the exposed data includes national ID numbers, salaries and patient health information and identifies individuals, this is very likely relevant under South Africa's **Protection of Personal Information Act (POPIA)** — in particular the duty to secure personal information with appropriate technical and organisational measures (Section 19) and to notify the Information Regulator and affected data subjects of a security compromise (Section 22). The client should obtain legal advice on notification obligations.

---

## 05. Recommendations and Remediation

### Finding 1 – Patient Portal Access Control

1. Audit the portal's session/authorisation logic so a logged-in patient can only retrieve their own records.
2. Add server-side authorisation checks on every report-download endpoint, not reliance on obscure or guessable identifiers.
3. Review access logs to determine who else retrieved these three reports.

### Finding 2 & 3 – PDF Protection

1. Reissue patient reports using a genuine open/user password (not merely an owner/permissions password), or move to an authenticated-download model with no standalone encrypted file at all.
2. Generate strong, unique, randomly-generated passwords per report and deliver them through a secure channel (e.g., SMS/portal, not guessable defaults).
3. Ban common weak passwords (`123456`, `password`, simple symbol strings) in any system generating protected documents.

### Finding 4 – Metadata Hygiene

1. Strip author, comment and custom metadata fields from all patient-facing documents before release; configure the CMS/reporting module to not carry internal notes into generated PDFs.
2. Review other previously issued PDFs for similar leftover internal metadata.
3. Train IT/operations staff not to leave infrastructure notes in content destined for patients.

### Finding 5 – Exposed Database Backup

1. **Immediate:** remove the backup from the `/old` location (or wherever it is ultimately found to reside) and confirm it is not reachable by any external party; review logs for prior access.
2. Treat the data as potentially compromised until logs prove otherwise; engage the privacy officer and legal counsel on POPIA notification.
3. Encrypt all backups at rest, store them outside any web-accessible path, and apply role-based access control.
4. Define and enforce a backup retention and secure-deletion policy; this 2019 backup should have been deleted, not relocated.
5. Investigate the date anomalies in the `staff` table (three join dates post-dating the backup) to confirm whether the file was altered after creation.

### Remediation Roadmap

| Priority | Action | Target |
|---|---|---|
| 1 | Remove exposed backup; review access logs | 24–48 hrs |
| 2 | Legal/privacy assessment and POPIA notification decision | 72 hrs |
| 3 | Fix portal access control; reissue PDFs with real open passwords | 30 days |
| 4 | Strip metadata from document generation pipeline | 30 days |
| 5 | Backup encryption, storage relocation and retention policy | 30–60 days |
| 6 | Retest to confirm remediation | After fixes |

---

## Appendix A – Evidence Index

| # | File | Description |
|---|---|---|
| 1 | `Screenshot_2026-12-01_160821.png` | Patient portal "My Reports" page listing 3 encrypted PDF downloads |
| 2 | `Screenshot_2026-12-01_163004.png` | `patient_report_1.pdf` open, full content visible with no password entered |
| 3 | `Screenshot_2026-12-01_163126.png` | `patient_report_2.pdf` open, full content visible with no password entered |
| 4 | `Screenshot_2026-12-01_164042.png` | `patient_report_3.pdf` open, full content visible with no password entered |
| 5 | `Screenshot_2026-12-01_165648.png` | `qpdf` recovering owner passwords for all three PDFs |
| 6 | `Screenshot_2026-12-01_165702.png` | Decrypted output files (`report_1/2/3_open.pdf`) saved |
| 7 | `Screenshot_2026-12-01_165816.png` | Decrypted `report_3_open.pdf` content (Thompson) |
| 8 | `Screenshot_2026-12-01_165836.png` | Decrypted `report_2_open.pdf` content (Reddy) |
| 9 | `Screenshot_2026-12-01_165849.png` | Decrypted `report_1_open.pdf` content (Dlamini) |
| 10 | `Screenshot_2026-12-01_172035.png` | `exiftool` metadata for `report_1_open.pdf` |
| 11 | `Screenshot_2026-12-01_172110.png` | `exiftool` metadata for `report_2_open.pdf` |
| 12 | `Screenshot_2026-12-01_172244.png` | `exiftool` metadata for `report_3_open.pdf` — reveals the `/old` backup comment |

> **Note:** Personal data (full national IDs, salaries, patient details) should be redacted from any copy of this report shared outside the authorised recipient list, and screenshots/evidence files should **not** be committed to a public repository.

## Appendix B – Document Control

| Version | Author | Change |
|---|---|---|
| 1.0 | Networkwalks trainee | Initial draft based on engagement evidence |

---

<sub>This project was conducted in a controlled environment for educational purposes only. The target was authorised for security testing by Networkwalks. These techniques must never be applied to any system without explicit written permission from the owner.</sub>
