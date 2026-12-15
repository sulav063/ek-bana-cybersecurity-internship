## Project Overview

This project documents practical web application penetration testing using **PortSwigger Burp Suite** through an isolated DigiBank training application assessment.

The assessment was conducted on **13 March 2026** and focused on identifying application-level security weaknesses through HTTP request interception, request manipulation, authentication testing, input validation testing, and business logic analysis.

Four vulnerabilities were identified and documented:

- OTP Authentication Bypass – Critical
    
- Negative Withdrawal Amount and Daily Limit Bypass – High
    
- Negative Money Transfer Manipulation – High
    
- Negative Electricity Bill Payment – Medium
    

This project demonstrates practical experience in web application penetration testing, security vulnerability identification, HTTP traffic analysis, and remediation recommendations.

## Assessment Background

|Field|Details|
|---|---|
|Application|DigiBank Web Application|
|Assessment Type|Black-Box Web Application Penetration Test|
|Assessment Date|13 March 2026|
|Assessment Environment|Isolated Docker-based training lab|
|Application Port|8080/TCP|
|Web Server|Apache httpd 2.4.62 (Debian)|
|Testing Approach|Manual application-layer security testing|
|Primary Testing Tool|PortSwigger Burp Suite|

The assessment was conducted against an intentionally vulnerable training application. No real financial data, production banking infrastructure, or real user accounts were accessed or affected.