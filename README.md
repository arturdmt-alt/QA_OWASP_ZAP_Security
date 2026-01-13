# QA Security Testing with OWASP ZAP

![Security](https://img.shields.io/badge/Security-Testing-red)
![OWASP](https://img.shields.io/badge/OWASP-ZAP%202.17.0-blue)
![Vulnerabilities](https://img.shields.io/badge/Vulnerabilities-12%20Found-orange)
![DVWA](https://img.shields.io/badge/Target-DVWA-red)

Professional security testing and vulnerability assessment using OWASP ZAP automated scanning.

## ⚠️ Legal Disclaimer

**Educational and Portfolio Demonstration Only**

This project demonstrates professional security testing techniques. All security scans performed against:

- **DVWA (Damn Vulnerable Web Application)** - intentionally vulnerable application designed for security testing practice
- **Local environment only** - isolated Docker container on localhost
- **No production systems** - no external or unauthorized targets

### Important Legal Notice

- **Unauthorized security testing is illegal** in most jurisdictions under laws including the Computer Fraud and Abuse Act (CFAA) and similar legislation worldwide
- All testing performed in a controlled, isolated, and ethical manner
- This project is intended solely to demonstrate security testing skills for employment purposes

**Warning:** Do NOT use these techniques against systems without explicit written authorization.

## Project Overview

Professional security testing demonstration using OWASP ZAP to perform automated vulnerability scanning on DVWA. This project showcases proficiency in security vulnerability identification, penetration testing tools, risk assessment, security documentation, and OWASP Top 10 awareness - essential skills for QA Security Engineers and Security Testers.

## Features

- Automated security vulnerability scanning with OWASP ZAP
- Traditional spider for comprehensive application crawling
- Active security testing for OWASP Top 10 vulnerabilities
- Risk-based vulnerability classification (High/Medium/Low/Informational)
- Professional HTML security reports with detailed findings
- Complete scan documentation with metrics and evidence
- Screenshot documentation of all testing phases

## Tech Stack

- **Security Testing Tool:** OWASP ZAP 2.17.0
- **Target Application:** DVWA (Damn Vulnerable Web Application)
- **Containerization:** Docker
- **Documentation:** Markdown, HTML Reports
- **Methodology:** OWASP Testing Guide

## Project Structure
```
QA_OWASP_ZAP_Security/
├── docs/
│   ├── images/                          # Security scan screenshots
│   │   ├── zap-dashboard-overview.jpg
│   │   ├── alerts-panel-expanded.jpg
│   │   ├── high-medium-alerts.jpg
│   │   ├── spider-results.jpg
│   │   ├── active-scan-complete.jpg
│   │   └── dvwa-target.jpg
│   └── reports/
│       └── dvwa_security_report.html    # ZAP HTML report
├── scans/                               # ZAP session files (optional)
├── test_cases/
│   └── security_tests.md                # Test case documentation
├── SCAN_RESULTS.md                      # Detailed vulnerability metrics
├── .gitignore
└── README.md
```

## Installation

### Prerequisites

- Docker Desktop installed and running
- OWASP ZAP 2.17.0 or later
- Windows/Linux/macOS
- 4GB RAM minimum
- 10GB free disk space

### Setup OWASP ZAP

1. **Download OWASP ZAP:**
   - Visit: https://www.zaproxy.org/download/
   - Download installer for your OS (Windows 64-bit used in this project)
   - Version: ZAP 2.17.0

2. **Install and Launch:**
```bash
   # Run installer, accept defaults
   # Launch ZAP
   # Session: "No, I do not want to persist this session"
   # Click "Start"
```

### Setup DVWA (Target Application)

1. **Pull and Run DVWA:**
```bash
   docker pull vulnerables/web-dvwa
   docker run -d -p 80:80 --name dvwa vulnerables/web-dvwa
   docker ps  # Verify running
```

2. **Configure DVWA:**
   - Browser: http://localhost
   - Login: `admin` / `password`
   - Click: "Create / Reset Database"
   - Login again: `admin` / `password`
   - DVWA Security → Set to: **Low** → Submit

## Running Security Scan

### Automated Scan Process

1. **Launch OWASP ZAP**

2. **Start Automated Scan:**
   - Quick Start tab → "Automated Scan" (blue spider icon)
   
3. **Configure Scan:**
```
   URL to attack: http://localhost
   ☑ Use traditional spider
   Use ajax spider: Never
```
   
4. **Execute Scan:**
   - Click: "Attack"
   - Duration: 5-10 minutes
   - Monitor: Spider, Active Scan, and Alerts tabs

### Generate HTML Report
```
ZAP → Report → Generate HTML Report
Title: "DVWA Security Assessment"
✓ Include all alerts
✓ Include site information
Save as: docs/reports/dvwa_security_report.html
```

## Test Results

### Scan Summary

**Configuration:**
- Target: http://localhost (DVWA)
- Security Level: Low
- Scan Type: Automated (Spider + Active Scan)
- Duration: ~10 minutes
- Total Requests: 1,669

### Vulnerability Metrics

**Alerts by Risk Level:**
- 🔴 **High Risk:** 0 vulnerabilities
- 🟠 **Medium Risk:** 4 vulnerabilities
- 🟡 **Low Risk:** 5 vulnerabilities
- 🔵 **Informational:** 3 alerts

**Total Alerts:** 12

**Coverage:**
- URLs Found: 11
- Nodes Added: 8
- Spider Completion: 100%
- Active Scan Completion: 100%

### Key Vulnerabilities Identified

#### Medium Risk (4)

1. **Content Security Policy (CSP) Header Not Set** (3 instances)
   - Impact: Increased XSS attack risk
   - Affects multiple pages

2. **Directory Browsing** (3 instances)
   - Impact: Information disclosure
   - Reveals application structure

3. **HTTP Only Site**
   - Impact: Unencrypted data transmission
   - No HTTPS enforcement

#### Low Risk (5)

4. **Missing Anti-clickjacking Header** (2 instances)
5. **Cookie No HttpOnly Flag** (2 instances)
6. **Cookie without SameSite Attribute** (2 instances)

#### Informational (3)

7. In Page Banner Information Leak
8. Authentication Request Identified
9. Session Management Response Identified (2 instances)

*Complete details available in [SCAN_RESULTS.md](SCAN_RESULTS.md)*

## Screenshots

### ZAP Dashboard Overview
![ZAP Dashboard](docs/images/zap-dashboard-overview.jpg)

*OWASP ZAP interface showing 12 security alerts identified during automated scan*

### Alerts Panel
![Alerts Panel](docs/images/alerts-panel-expanded.jpg)

*Complete vulnerability list categorized by risk level*

### Alert Details
![Alert Details](docs/images/high-medium-alerts.jpg)

*Detailed view of Content Security Policy vulnerability with affected URLs*

### Spider Results
![Spider Results](docs/images/spider-results.jpg)

*Spider scan results - 11 URLs discovered*

### Active Scan Complete
![Active Scan](docs/images/active-scan-complete.jpg)

*Active scan completion showing 1,669 security test requests executed*

### Target Application
![DVWA Target](docs/images/dvwa-target.jpg)

*DVWA security configuration page set to Low security level*

## Test Cases

Security test cases documented in [test_cases/security_tests.md](test_cases/security_tests.md)

**Coverage:**
- TC_SEC_001: Spider Scan - Application discovery
- TC_SEC_002: Active Scan - Vulnerability detection with metrics
- TC_SEC_003: SQL Injection Detection - Database attack testing
- TC_SEC_004: XSS Detection - Cross-site scripting testing
- TC_SEC_005: Report Generation - Professional documentation

## Key Learning Outcomes

- OWASP ZAP configuration and operation for automated security testing
- Spider and active scan methodologies for vulnerability discovery
- OWASP Top 10 vulnerability identification and classification
- Security risk assessment using CVSS-based severity levels
- Professional security report generation and documentation
- Ethical hacking principles and legal compliance awareness
- Docker containerization for isolated testing environments
- Security testing workflow from setup to reporting

## Limitations

- **Automated Testing Only:** No manual penetration testing or business logic testing
- **Limited Scope:** DVWA intentionally vulnerable; real applications require comprehensive testing
- **Low Security Level:** Testing at DVWA's lowest security setting for maximum vulnerability detection
- **Spider-Based Discovery:** JavaScript-heavy applications may require ajax spider or manual exploration
- **Local Environment:** Results specific to localhost deployment

## Security Recommendations

Based on scan results:

1. **Implement Content Security Policy (CSP)** to mitigate XSS attacks
2. **Disable directory browsing** to prevent information disclosure
3. **Add security headers:**
   - X-Frame-Options: DENY
   - X-Content-Type-Options: nosniff
4. **Secure cookies** with HttpOnly, Secure, and SameSite attributes
5. **Enable HTTPS/TLS** for encrypted data transmission
6. **Remove server version banners** to prevent information leakage

## Future Enhancements

- Manual penetration testing for business logic vulnerabilities
- Authentication and authorization bypass testing
- API security testing with specialized tools
- Integration with CI/CD pipeline for continuous security testing
- Custom ZAP scripts for application-specific vulnerabilities
- Automated regression testing for previously identified issues

## Stopping DVWA
```bash
docker stop dvwa
docker rm dvwa
docker ps  # Verify stopped
```

## Resources

- [OWASP ZAP Documentation](https://www.zaproxy.org/docs/)
- [DVWA GitHub Repository](https://github.com/digininja/DVWA)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

## Author

**Artur Dmytriyev**

- GitHub: [@arturdmt-alt](https://github.com/arturdmt-alt)
- LinkedIn: [Artur Dmytriyev](https://www.linkedin.com/in/arturdmytriyev)
