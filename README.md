# SWYNEX-TECHNOLOGY-WEB-SECURITY-REVIEW
# Web Security Review – Cybersecurity Internship

## Project Overview

This repository contains the practical work completed for **Task 3 – Web Security Review** as part of my Cybersecurity Internship.

The assessment was performed against OWASP Juice Shop, an intentionally vulnerable web application, in a local laboratory environment. The purpose was to understand web application security testing, identify potential security weaknesses, and document the findings using industry-standard security testing tools.

## Objectives

- Understand HTTP requests and responses.
- Analyze HTTP security headers.
- Perform Cross-Origin Resource Sharing (CORS) testing.
- Examine authentication mechanisms.
- Test session termination behavior.
- Assess authorization controls.
- Identify and document an Insecure Direct Object Reference (IDOR) vulnerability.
- Prepare a professional security assessment report.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Security testing environment |
| OWASP Juice Shop | Vulnerable web application |
| Burp Suite Community Edition | HTTP interception and request analysis |
| Docker | Running the target application |
| cURL | HTTP request and response testing |

## Testing Environment

- Operating System: Kali Linux
- Target Application: OWASP Juice Shop
- Deployment: Local Docker container
- Target URL: `http://127.0.0.1:3000`

**Note:** Testing was conducted against a locally hosted training application, not a public production website.

## Methodology

The assessment included the following activities:

1. **Environment Setup:** Started the OWASP Juice Shop Docker container and verified application availability.
2. **Information Gathering:** Examined HTTP responses and application behavior.
3. **CORS Assessment:** Inspected CORS headers and tested cross-origin requests.
4. **Security Headers Review:** Checked the presence of selected HTTP security headers.
5. **Authentication Testing:** Compared authenticated, unauthenticated, and invalid-token requests.
6. **Session Testing:** Examined the behavior of a previously issued token after logout.
7. **Authorization Testing:** Compared access to two different user baskets to assess object-level authorization.

## Key Findings

### 1. Insecure Direct Object Reference (IDOR) / Broken Object-Level Authorization

**Finding ID:** WSR-02

**Affected Endpoint:**
`GET /rest/basket/{id}`

**Description:**

During testing, two separate user accounts were created. While authenticated as Account A, a request was made to access the basket belonging to Account B by changing the basket identifier.

The application returned HTTP 200 OK and exposed metadata belonging to Account B's basket.

**Impact:**

This demonstrated unauthorized read access to another user's basket metadata.

**Preliminary Severity:** Medium

**Recommendation:**

- Implement server-side object-level authorization.
- Verify basket ownership before returning basket information.
- Derive the authenticated user's identity from the validated session.
- Perform authorization checks on every object-level operation.

**Testing Limitation:** Only basket read access was confirmed. Basket modification and deletion were not tested.

### 2. CORS Configuration Observation

The tested application responses included:

`Access-Control-Allow-Origin: *`

This indicates that the tested responses allowed cross-origin access according to the observed CORS configuration.

No sensitive authenticated cross-origin data exposure was demonstrated during this assessment. Therefore, this observation was not classified as a confirmed vulnerability.

### 3. HTTP Security Headers Observation

The following headers were observed in the inspected application response:

- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: SAMEORIGIN`
- `Feature-Policy: payment 'self'`

Some other security headers were not observed in the inspected response. These observations require further assessment before being classified as security vulnerabilities.

### 4. Authentication and Session Testing

- Unauthenticated requests to the tested protected endpoint returned HTTP 401 Unauthorized.
- Invalid bearer-token requests were rejected.
- The tested protected identity endpoint rejected the old token after logout.

These results indicate that authentication enforcement was functioning on the tested endpoints. They do not establish the security of every endpoint or the complete authentication system.

## Recommendations

- Enforce object-level authorization on all sensitive endpoints.
- Review JWT contents and avoid including unnecessary sensitive information in token payloads.
- Apply appropriate token expiration and session-management controls.
- Review CORS policies and restrict trusted origins where appropriate.
- Review and configure suitable HTTP security headers.
- Conduct further testing of input validation, SQL injection, XSS, file uploads, and other attack surfaces.

## Project Report

The detailed practical assessment report is available in this repository:

`Web_Security_Review_Report.docx`

It contains the testing methodology, observations, findings, recommendations, and assessment limitations.

## Scope and Limitations

This was a limited-scope educational security assessment of a local OWASP Juice Shop instance.

The following areas were not tested:

- SQL Injection
- Cross-Site Scripting (XSS)
- Command Injection
- File Upload Vulnerabilities
- Local and Remote File Inclusion
- Path Traversal
- Basket modification and deletion authorization

The results should not be interpreted as a comprehensive security audit.

## Disclaimer

This project was conducted for educational and internship assessment purposes in an authorized local laboratory environment.

All testing was performed against an intentionally vulnerable application. Unauthorized testing against systems without permission is not encouraged.

## Learning Outcomes

Through this practical assessment, I gained hands-on experience with:

- Web application security testing.
- HTTP request and response analysis.
- Burp Suite Proxy and Repeater.
- CORS and security-header assessment.
- Authentication and session testing.
- IDOR and broken object-level authorization analysis.
- Security documentation and vulnerability reporting.

---

**Prepared by:** Hasnain  
**Domain:** Cybersecurity  
**Project:** Internship Task 3 – Web Security Review
