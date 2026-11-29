# Networkswalks-B084-week-4-BLACK-BOX-PENETRATION-TEST
PENETRATION TESTING REPORT
[📄 CLICK HERE TO VIEW BLACK-BOX PENETRATION TEST REPORT](./Black-box%20_Penetration-test_Report_.pdf)


# Black-Box Penetration Testing Report
## NETWORKWALKS Cybersecurity Internship – Week 4

**Project By:** Hafsa Fathima  
**Batch:** NETWORKWALKS – B084  
**Project:** Penetration Testing & Vulnerability Assessment  
**Target:** Mediroza General Hospital  
**Testing Type:** Black-Box Penetration Testing  

---

## 1. Project Overview

This project focuses on performing an authorized black-box penetration test and vulnerability assessment of the Mediroza General Hospital training website.

The objective was to identify security weaknesses, examine exposed services and application resources, assess authentication and access controls, and document security findings with appropriate remediation recommendations.

All testing activities were conducted as part of an educational cybersecurity assignment within the stated authorized scope.

## 2. Objectives

- Perform website reconnaissance and information gathering.
- Identify technologies and web application infrastructure.
- Conduct DNS enumeration and network scanning.
- Examine HTTP response headers and publicly accessible resources.
- Assess authentication and access-control weaknesses.
- Perform assigned PDF hash analysis and password-recovery exercises.
- Analyze exposed database-backup information.
- Document vulnerabilities, risks, and remediation recommendations.

## 3. Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration testing environment |
| WHOIS | Domain registration information |
| WhatWeb | Website technology identification |
| Nslookup | DNS resolution |
| cURL | HTTP header and resource inspection |
| Wafw00f | Web application firewall detection |
| DNSRecon | DNS enumeration |
| Nmap | Network and service scanning |
| Hash Calculator | PDF hash generation |
| Password Cracker | Assigned PDF password-recovery exercise |
| Wireshark | Network traffic analysis, where applicable |

## 4. Project Milestones

### Milestone 1 – Initial Access
- Website reconnaissance.
- Patient portal inspection.
- Authentication testing.
- Review of accessible patient-report resources.

### Milestone 2 – Data Extraction and PDF Password Recovery
- Generated hashes for three assigned PDF files.
- Examined PDF encryption.
- Performed password-recovery exercises using assigned tools.
- Documented the results.

### Milestone 3 – Exposed Database Analysis
- Examined the exposed legacy database backup.
- Reviewed the types of sensitive information exposed.
- Prepared a sanitized summary without publishing confidential records.

### Milestone 4 – Final Penetration Testing Report
- Documented security findings.
- Assigned risk ratings.
- Prepared remediation recommendations.
- Organized screenshots and supporting evidence.

## 5. Vulnerability Assessment Summary

The report documents eight security findings:

| No. | Finding | Severity |
|---|---|---|
| 1 | Weak PDF passwords | Critical |
| 2 | Publicly accessible database backup | Critical |
| 3 | SQL injection in patient portal authentication | Critical |
| 4 | Unauthorized access to patient reports | Critical |
| 5 | No account lockout or rate limiting | High |
| 6 | Username enumeration | High |
| 7 | Directory listing enabled | High |
| 8 | Sensitive directory disclosure via robots.txt | Medium |

**Overall Risk Assessment: Critical**

These are findings recorded in the project report, not independently verified by this repository README.

## 6. Evidence and Screenshots

### Website and Reconnaissance

![Hospital Website](Hospital-website.png)

![WHOIS Results](whois-tool.png)

![WhatWeb Results](Whatweb-tool.png)

![DNSRecon Results](DNSrecon.png)

![Wafw00f Results](Wafwoof-tool.png)

### Network Scanning and Enumeration

![Nmap Results](namp.png)

![cURL Results](curl.png)

### PDF Hash Analysis

![PDF1 Hash](PDF1-Hash.png)

![PDF2 Hash](PDF2-Hash.png)

![PDF3 Hash](PDF3-Hash.png)

### Authentication and Portal Testing

![Patient Portal](Patient-portal.png)

![Patient Reports Index](Patient-reports-index.png)

Only sanitized screenshots should be published in this section.

## 7. Recommendations

- Enforce strong document passwords.
- Remove database backups from public web directories.
- Use parameterized SQL queries.
- Implement server-side authorization.
- Introduce account lockout and rate limiting.
- Use generic authentication error messages.
- Disable directory listing.
- Protect sensitive resources with proper access controls.
- Review and secure HTTP response headers.
- Perform regular security assessments.

## 8. Repository Structure

```text
Black-Box-Penetration-Testing/
│
├── README.md
│
├── Black-box_Penetration-test_Report_.pdf
│
├── DNSrecon.png
├── Hospital-website.png
├── PDF1-Hash.png
├── PDF1-Pwd.png
├── PDF2-Hash.png
├── PDF2-Pwd.png
├── PDF3-Hash.png
├── PDF3-Pwd.png
├── PDF3-Pwd-crack.png
├── Patient-portal.png
├── Patient-reports-index.png
├── Successful-login.png
├── Verifying-invalid-pwd.png
├── Wafw00f-tool.png
├── Whatweb-tool.png
├── curl.png
├── nmap.png
└── whois-tool.png
```

## 9. WEEK 4 PROJECT REPORT

[📄 CLICK HERE TO VIEW BLACK-BOX PENETRATION TEST REPORT](./Black-box%20_Penetration-test_Report_.pdf)

## 10. Conclusion

This Week 4 project provided practical experience in black-box penetration testing, reconnaissance, vulnerability assessment, authentication testing, PDF hash analysis, password recovery, and security reporting.

It strengthened my understanding of identifying security weaknesses, evaluating their potential impact, documenting evidence, and recommending appropriate security improvements.

---

## Disclaimer

This repository is intended for educational and cybersecurity training purposes only.

All testing must be performed with explicit written authorization. No confidential patient information, personal records, recovered passwords, or sensitive database contents should be publicly disclosed.

**Prepared by:** Hafsa Fathima  
**NETWORKWALKS Cybersecurity Internship – Batch B084**
**LinkedIn** : https://www.linkedin.com/in/hafsa-fathima-45799b2ba/


**👤Author:**
**Waqas Karim CCIE**
Cybersecurity Professional B084
**LinkedIn**: https://www.linkedin.com/in/waqaskarim/

