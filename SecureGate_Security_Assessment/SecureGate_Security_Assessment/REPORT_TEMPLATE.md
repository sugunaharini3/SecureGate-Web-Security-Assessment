# SecureGate — Vulnerability Assessment Report

**Tester:** [Your name]  
**Date:** [DD Month YYYY]  
**Application:** SecureGate (locally hosted)  
**Target:** http://127.0.0.1:5000  
**Assessment type:** Manual, limited-scope educational assessment

## 1. Executive summary
This assessment reviewed the local SecureGate application for common web security weaknesses. Findings below must be completed from observed test results. Do not report a vulnerability when the test passed.

## 2. Scope and limitations
In scope: local registration, login, dashboard, notes, logout, input validation, and HTTP response headers.  
Out of scope: public websites, third-party systems, denial-of-service testing, and production infrastructure.

## 3. Methodology
Manual functional testing, browser developer tools, review of application behavior, and review of the local source code.

## 4. Findings
Copy this section for each verified finding.

### Finding [SG-01]: [Title]
- **Category:** [Relevant OWASP category]
- **Risk:** [Critical / High / Medium / Low / Informational]
- **Affected component:** [Route or feature]
- **Evidence:** [Screenshot filename and what it demonstrates]
- **Observation:** [Exact observed behavior]
- **Impact:** [What could happen and under what conditions]
- **Recommendation:** [Specific fix]
- **Status:** [Open / Fixed / Not reproduced]

## 5. Checks that passed
List checks that did not reveal a vulnerability, with evidence. Examples: unauthenticated dashboard redirect, parameterized database query review, per-user note filtering, password hashing review, and security-header inspection.

## 6. Conclusion
Summarize only verified findings and the most important improvements.

## 7. Appendix
Attach genuine screenshots and test notes.
