# DVWA Security Scan Results

## Scan Configuration

- **Target Application:** DVWA (Damn Vulnerable Web Application)
- **Target URL:** http://localhost
- **Security Level:** Low (intentionally vulnerable)
- **Tool:** OWASP ZAP 2.17.0
- **Scan Type:** Automated Scan (Traditional Spider + Active Scan)
- **Scan Date:** January 13, 2026
- **Scan Duration:** ~10 minutes

## Vulnerability Metrics

### Summary by Risk Level

- 🔴 **High Risk:** 0 vulnerabilities
- 🟠 **Medium Risk:** 4 vulnerabilities
- 🟡 **Low Risk:** 5 vulnerabilities
- 🔵 **Informational:** 3 alerts

**Total Alerts:** 12

### Scan Coverage

- **URLs Found:** 11
- **Nodes Added:** 8
- **Total Requests:** 1,669
- **Spider Completion:** 100%
- **Active Scan Completion:** 100%

## Vulnerabilities Identified

### Medium Risk Vulnerabilities (4)

#### 1. Content Security Policy (CSP) Header Not Set (3 instances)
- **Risk Level:** Medium
- **Confidence:** High
- **URLs Affected:**
  - GET: http://localhost
  - GET: http://localhost/login.php
  - GET: http://localhost/sitemap.xml
- **Description:** Content Security Policy header not implemented
- **Impact:** Increases risk of XSS attacks and data injection

#### 2. Directory Browsing (3 instances)
- **Risk Level:** Medium
- **Confidence:** Medium
- **URLs Affected:**
  - GET: http://localhost/dvwa/
  - GET: http://localhost/dvwa/css/
  - GET: http://localhost/dvwa/images/
- **Description:** Directory listing enabled
- **Impact:** Information disclosure, reveals application structure

#### 3. HTTP Only Site
- **Risk Level:** Medium
- **Confidence:** High
- **URL Affected:** GET: https://localhost/
- **Description:** Application accessible over insecure HTTP
- **Impact:** Data transmitted without encryption

### Low Risk Vulnerabilities (5)

#### 4. Missing Anti-clickjacking Header (2 instances)
- **Risk Level:** Low
- **Confidence:** Medium
- **Description:** X-Frame-Options header not set
- **Impact:** Vulnerable to clickjacking attacks

#### 5. Cookie No HttpOnly Flag (2 instances)
- **Risk Level:** Low
- **Confidence:** Medium
- **Description:** Cookies accessible via JavaScript
- **Impact:** Session hijacking risk via XSS

#### 6. Cookie without SameSite Attribute (2 instances)
- **Risk Level:** Low
- **Confidence:** Medium
- **Description:** SameSite attribute not configured
- **Impact:** Cross-site request forgery (CSRF) risk

### Informational Alerts (3)

#### 7. In Page Banner Information Leak
- **Risk Level:** Informational
- **Description:** Version information disclosed in banners

#### 8. Authentication Request Identified
- **Risk Level:** Informational
- **Description:** Authentication endpoints detected

#### 9. Session Management Response Identified (2 instances)
- **Risk Level:** Informational
- **Description:** Session management mechanisms identified

#### 10. User Agent Fuzzer (Systemic)
- **Risk Level:** Informational
- **Description:** User agent testing completed

#### 11. Server Leaks Version Information via "Server" HTTP Response Header Field (Systemic)
- **Risk Level:** Informational
- **Description:** Server version disclosed in headers

#### 12. X-Content-Type-Options Header Missing (Systemic)
- **Risk Level:** Informational
- **Description:** MIME sniffing protection not enabled

## Key Findings

### Critical Observations

1. **No High Risk Vulnerabilities:** The scan did not identify any critical security issues, which is expected for DVWA at low security level with limited attack surface.

2. **Configuration Issues:** Most vulnerabilities are related to missing security headers and configuration weaknesses rather than application logic flaws.

3. **Information Disclosure:** Directory browsing and version information leaks could aid attackers in reconnaissance.

4. **Session Security:** Cookies lack modern security attributes (HttpOnly, SameSite), increasing session hijacking risk.

### Security Recommendations

1. **Implement CSP:** Add Content-Security-Policy headers to mitigate XSS attacks
2. **Disable Directory Browsing:** Configure web server to prevent directory listing
3. **Add Security Headers:**
   - X-Frame-Options: DENY
   - X-Content-Type-Options: nosniff
4. **Secure Cookies:**
   - Add HttpOnly flag
   - Add Secure flag (for HTTPS)
   - Implement SameSite attribute
5. **Hide Version Information:** Remove or obfuscate server version banners

## Testing Methodology

### Spider Phase
- Traditional spider crawled application
- Discovered 11 unique URLs
- Mapped application structure
- Identified 8 nodes

### Active Scan Phase
- Executed 1,669 attack requests
- Tested OWASP Top 10 vulnerabilities
- Analyzed HTTP responses
- Generated security alerts

### Analysis Phase
- Categorized vulnerabilities by risk
- Documented affected URLs
- Provided remediation guidance
- Generated comprehensive report

## Limitations

- **Test Environment:** Local DVWA installation with low security setting
- **Scope:** Limited to automated scanning (no manual testing)
- **Authentication:** Basic authentication testing only
- **Coverage:** Spider-based discovery (JavaScript-heavy apps may have incomplete coverage)

## Conclusion

This automated security scan successfully identified 12 security issues in DVWA, ranging from medium risk configuration weaknesses to informational findings. The results demonstrate proficiency in:

- Security testing tool operation (OWASP ZAP)
- Vulnerability identification and classification
- Risk assessment and prioritization
- Security documentation and reporting

All testing was performed in a controlled local environment for educational and portfolio demonstration purposes.

---

**Report Generated:** January 13, 2026
**Tested By:** Artur Dmytriyev
**Tool:** OWASP ZAP 2.17.0

