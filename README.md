# Mediroza General Hospital – Penetration Test Report

> **Educational Project:** This repository documents a controlled, authorised penetration-testing exercise completed as part of the Networkwalks Week 4 Pentest Project. Sensitive information has been removed or redacted for public sharing. Security testing must only be performed on systems for which explicit written permission has been granted.

## Project Overview

| Item | Details |
|---|---|
| Project | Networkwalks – Week 4 Pentest Project |
| Assessment Type | Black-box Web Application Penetration Test |
| Target | Authorised training target (details redacted) |
| Duration | 5 Days |
| Report Classification | Public Educational Summary |

## Executive Summary

The assessment examined a simulated healthcare web application and identified weaknesses affecting patient-record access, document protection, document metadata, and database backup security.

The exercise demonstrated how multiple security weaknesses can combine to create a serious confidentiality risk. Target-specific paths, credentials, personal identifiers, patient information, and confidential business data have intentionally been omitted from this public version.

**Overall Risk in the Training Scenario: CRITICAL**

## Scope and Methodology

### Scope

- Authorised training web application.
- Patient-facing report-download functionality.
- PDF document security and metadata.
- Security implications of an exposed database backup.

### Out of Scope

- Social engineering.
- Denial-of-service testing.
- Testing systems outside the agreed scope of authorisation.

### Methodology

The assessment followed a black-box web application testing workflow:

1. Reconnaissance of the authorised training application.
2. Review of the patient-facing portal and report-download functionality.
3. Assessment of downloaded PDF protection.
4. Review of document metadata for unintended information disclosure.
5. Evaluation of the security impact of the exposed backup scenario.
6. Risk assessment and preparation of remediation recommendations.

## Tools Used

| Tool | Purpose |
|---|---|
| Firefox (Kali Linux) | Application navigation and evidence review |
| `qpdf` | Assessment of PDF encryption and document protection |
| Networkwalks Hash Extractor | Course-provided PDF hash-analysis exercise |
| Password-Auditing Tool | Evaluation of weak document-password protection |
| `exiftool` | Inspection of document metadata |
| PDF Reader/Editor | Review of PDF document behaviour |

## Findings Summary

| # | Finding | Severity |
|---|---|---|
| 1 | Broken access control in the patient-report workflow | High |
| 2 | PDF documents readable without expected viewing protection | High |
| 3 | Weak document-protection password configuration | Medium |
| 4 | Internal information exposed through document metadata | Medium |
| 5 | Sensitive database backup exposed in the training scenario | Critical |

### Finding 1 – Broken Access Control

**Description:** The training application allowed access to reports that should have been restricted to the authenticated patient's own records.

**Impact:** A user could potentially access another person's confidential records, resulting in a privacy breach.

**Recommendations:**
- Enforce server-side authorisation checks for every report request.
- Ensure each authenticated user can access only records they are permitted to view.
- Review access logs and test authorisation boundaries.

### Finding 2 – Insufficient PDF Viewing Protection

**Description:** Documents presented as protected could be opened and viewed without the expected password barrier.

**Impact:** Anyone obtaining a document could potentially read its contents despite the protection message shown by the application.

**Recommendations:**
- Use genuine document-level access protection where appropriate.
- Prefer authenticated downloads with server-side authorisation.
- Verify document security settings before distributing reports.

### Finding 3 – Weak Document-Protection Configuration

**Description:** The lab exercise demonstrated that the document-protection mechanism relied on weak password settings.

**Impact:** Weak passwords can be guessed or recovered using common password-auditing techniques.

**Recommendations:**
- Use strong, unique passwords.
- Avoid common or predictable password patterns.
- Apply appropriate document-protection mechanisms and test them before release.

### Finding 4 – Information Disclosure Through PDF Metadata

**Description:** A document contained internal metadata that should not have been included in a patient-facing file.

**Impact:** Metadata can unintentionally reveal internal comments, staff information, software details, or operational clues.

**Recommendations:**
- Remove unnecessary metadata before distributing documents.
- Review document-generation workflows and templates.
- Check previously generated documents for unintended metadata.

### Finding 5 – Exposed Database Backup

**Description:** The training scenario included a database backup that was accessible from an inappropriate location and contained confidential organisational information.

**Impact:** An exposed backup can disclose personal, financial, and business information, creating a critical confidentiality risk.

**Recommendations:**
- Store backups outside publicly accessible web directories.
- Restrict backup access using least-privilege permissions.
- Encrypt backups at rest and in transit.
- Apply retention and secure-deletion policies.
- Review access logs and investigate possible unauthorised access.

## Risk Rating

| Severity | Number of Findings |
|---|---:|
| Critical | 1 |
| High | 2 |
| Medium | 2 |
| Low | 0 |

These ratings reflect the impact and likelihood represented in the controlled training scenario.

## Remediation Roadmap

| Priority | Recommended Action | Suggested Target |
|---|---|---|
| 1 | Restrict access to sensitive backups and review access logs | Immediate |
| 2 | Review privacy and incident-response obligations | As soon as possible |
| 3 | Fix patient-record authorisation and document access controls | 30 Days |
| 4 | Improve PDF protection and metadata handling | 30 Days |
| 5 | Implement backup encryption, access restrictions, and retention controls | 30–60 Days |
| 6 | Perform a follow-up assessment to validate fixes | After remediation |

## Evidence Screenshots

The following screenshots demonstrate the assessment workflow. Only sanitised screenshots should be uploaded. Patient names, medical information, dates of birth, national ID numbers, phone numbers, email addresses, salaries, credentials, internal hostnames, sensitive URLs, and other identifying information must be removed or irreversibly redacted.

Store the sanitised screenshots in the repository's `images/` folder using these filenames:

| # | Filename | Description |
|---|---|---|
| 1 | `01-patient-portal.png` | Patient portal access-control evidence |
| 2 | `02-pdf-report-1.png` | PDF protection assessment – sample 1 |
| 3 | `03-pdf-report-2.png` | PDF protection assessment – sample 2 |
| 4 | `04-pdf-report-3.png` | PDF protection assessment – sample 3 |
| 5 | `05-qpdf-password-recovery.png` | PDF password-auditing exercise |
| 6 | `06-decrypted-files.png` | Lab output-file evidence |
| 7 | `07-thompson-report.png` | Sanitised sample document view |
| 8 | `08-reddy-report.png` | Sanitised sample document view |
| 9 | `09-dlamini-report.png` | Sanitised sample document view |
| 10 | `10-report-1-metadata.png` | Sanitised metadata inspection – sample 1 |
| 11 | `11-report-2-metadata.png` | Sanitised metadata inspection – sample 2 |
| 12 | `12-report-3-metadata.png` | Sanitised metadata inspection – sample 3 |

### Evidence Gallery

![Patient portal access-control evidence](./images/01-patient-portal.png)

![PDF protection assessment – sample 1](./images/02-pdf-report-1.png)

![PDF protection assessment – sample 2](./images/03-pdf-report-2.png)

![PDF protection assessment – sample 3](./images/04-pdf-report-3.png)

![PDF password-auditing exercise](./images/05-qpdf-password-recovery.png)

![Lab output-file evidence](./images/06-decrypted-files.png)

![Sanitised sample document – Thompson](./images/07-thompson-report.png)

![Sanitised sample document – Reddy](./images/08-reddy-report.png)

![Sanitised sample document – Dlamini](./images/09-dlamini-report.png)

![Sanitised metadata inspection – sample 1](./images/10-report-1-metadata.png)

![Sanitised metadata inspection – sample 2](./images/11-report-2-metadata.png)

![Sanitised metadata inspection – sample 3](./images/12-report-3-metadata.png)

## Public Repository Safety Checklist

Before making this repository public, confirm that:

- [ ] All screenshots have been reviewed and sensitive information has been irreversibly redacted.
- [ ] No real patient records, names, national IDs, medical details, salaries, or shareholder information are included.
- [ ] No passwords, password hashes, tokens, cookies, or other credentials are included.
- [ ] No real target URLs, internal paths, backup locations, or sensitive infrastructure details are exposed.
- [ ] Original unredacted reports, PDFs, database dumps, and backup files have not been committed.
- [ ] The GitHub repository contains only material approved for public release.

> **Important:** Redacting this README does not automatically sanitise screenshots or remove sensitive files already committed to Git history. Review the entire repository and its commit history before sharing it publicly.

## Disclaimer

This repository is an educational summary of a controlled penetration-testing exercise. It does not grant permission to test any real system. Always obtain explicit written authorisation and follow the agreed scope before conducting security testing.
