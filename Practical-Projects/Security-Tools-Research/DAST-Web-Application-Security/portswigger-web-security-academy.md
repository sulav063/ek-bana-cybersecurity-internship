# PortSwigger Web Security Academy – Web Application Security Training

## 1. Introduction

### What is PortSwigger Web Security Academy?

PortSwigger Web Security Academy is a free online cybersecurity training platform developed by PortSwigger. It provides structured learning materials and interactive labs for understanding and practicing web application security.

The platform combines theoretical explanations, vulnerability demonstrations and practical exercises.

Official website: [https://portswigger.net/web-security](https://portswigger.net/web-security)

### Why is it used?

Web application vulnerabilities can occur in authentication, authorization, input handling, application logic and server configuration.

The Academy helps learners understand these weaknesses by providing:

- Technical explanations.
    
- Vulnerability examples.
    
- Guided learning paths.
    
- Interactive security labs.
    
- Practical exercises.
    
- Burp Suite integration.
    

It is useful for students, developers, penetration testers and application security professionals.

---

## 2. How the Academy Works

The Academy follows a theory-and-practice learning approach.

```
Select Security Topic
        |
        v
Read Technical Explanation
        |
        v
Understand Vulnerability
        |
        v
Open Practical Lab
        |
        v
Investigate Application Behavior
        |
        v
Use Burp Suite Where Appropriate
        |
        v
Complete Lab
        |
        v
Study Prevention and Remediation
```

Each topic explains how a vulnerability occurs and how it can be prevented.

Labs provide controlled environments where learners can investigate application behavior without testing real production systems.

---

## 3. Main Learning Categories

The Academy covers a wide range of web application security topics.

|Category|What it teaches|
|---|---|
|SQL Injection|How unsafe database queries can expose or manipulate data.|
|Cross-Site Scripting (XSS)|How untrusted input can cause script execution in a browser.|
|Cross-Site Request Forgery (CSRF)|How authenticated users can be tricked into unintended actions.|
|Authentication|Weaknesses in login and identity verification.|
|Access Control|Failures in enforcing user permissions.|
|Server-Side Request Forgery (SSRF)|Risks caused by servers making attacker-influenced requests.|
|Path Traversal|Improper restriction of file access paths.|
|File Upload|Security risks associated with uploaded content.|
|Command Injection|Unsafe execution of operating-system commands.|
|XXE|XML External Entity processing weaknesses.|
|Business Logic|Errors in application workflows and business rules.|
|API Testing|Security weaknesses in API endpoints and authorization.|
|Web Cache Poisoning|Abuse of incorrect caching behavior.|
|Request Smuggling|Inconsistent interpretation of HTTP requests between components.|
|WebSockets|Security weaknesses in WebSocket communication.|

The availability and organization of learning topics may change as PortSwigger updates the Academy.

---

## 4. Understanding Important Vulnerability Types

### 4.1 SQL Injection

SQL Injection occurs when an application constructs database queries using untrusted input without appropriate protection.

Potential consequences include:

- Unauthorized database access.
    
- Information disclosure.
    
- Authentication bypass.
    
- Data modification or deletion.
    

Prevention includes parameterized queries, secure database access and proper input handling.

### 4.2 Cross-Site Scripting

XSS occurs when untrusted data is included in a web page in a way that allows unintended script execution.

Common categories include:

- Reflected XSS.
    
- Stored XSS.
    
- DOM-based XSS.
    

Prevention includes context-aware output encoding, safe DOM APIs, input handling and Content Security Policy as a defense-in-depth measure.

### 4.3 Broken Access Control

Broken access control occurs when an application does not correctly enforce permissions.

Examples include:

- Accessing another user's information.
    
- Performing administrative actions without permission.
    
- Modifying resources outside the user's ownership.
    

Applications should enforce authorization on the server side for every sensitive operation.

### 4.4 Authentication Weaknesses

Authentication vulnerabilities involve weaknesses in identity verification.

Examples include:

- Weak login controls.
    
- Password reset weaknesses.
    
- OTP validation failures.
    
- Session management problems.
    
- Authentication workflow bypasses.
    

Secure authentication requires server-side verification, appropriate session handling and protections against abuse.

### 4.5 Server-Side Request Forgery

SSRF occurs when a server makes requests using attacker-controlled or insufficiently validated input.

It may allow unauthorized access to internal services or resources.

Prevention includes strict destination validation, network segmentation, egress filtering and blocking access to sensitive internal addresses.

### 4.6 Business Logic Vulnerabilities

Business logic vulnerabilities occur when an application fails to enforce its intended business rules.

Examples include:

- Incorrect transaction validation.
    
- Improper account balance handling.
    
- Workflow bypasses.
    
- Inconsistent quantity or amount checks.
    
- Missing transaction limits.
    

These vulnerabilities often require manual testing and an understanding of how the application is intended to operate.

---

## 5. Burp Suite Integration

The Academy is closely integrated with Burp Suite.

Burp Suite can help learners:

- Intercept lab requests.
    
- Inspect HTTP headers.
    
- Review cookies.
    
- Modify parameters.
    
- Replay requests using Repeater.
    
- Compare application responses.
    
- Investigate application behavior.
    

### Typical learning workflow

1. Open a lab.
    
2. Read the vulnerability description.
    
3. Launch the lab environment.
    
4. Configure Burp Suite if needed.
    
5. Browse the application.
    
6. Inspect requests and responses.
    
7. Investigate the relevant security behavior.
    
8. Complete the exercise.
    
9. Study the remediation guidance.
    

The Academy teaches concepts, while Burp Suite provides practical tools for examining web traffic.

---

## 6. Lab Difficulty Levels

Academy labs are commonly categorized by difficulty:

- Apprentice.
    
- Practitioner.
    
- Expert.
    

These levels help learners progress from fundamental concepts to more complex vulnerability scenarios.

A recommended learning approach is to understand the vulnerability theory before attempting the lab. After completing an exercise, review why the vulnerability occurred and how developers should prevent it.

---

## 7. Learning and Practical Methodology

For each lab, maintain technical notes containing:

|Field|Description|
|---|---|
|Topic|Vulnerability category.|
|Lab title|Name of the exercise.|
|Difficulty|Apprentice, Practitioner or Expert.|
|Objective|What the lab teaches.|
|Theory|Explanation of the vulnerability.|
|Tools|Burp Suite or other permitted tools.|
|Observation|Relevant application behavior.|
|Root cause|Why the security weakness exists.|
|Remediation|How developers should prevent it.|
|Status|Not Started, In Progress or Completed.|

### Learning progression

A sensible progression is:

1. HTTP fundamentals.
    
2. Authentication and session management.
    
3. Access control.
    
4. SQL Injection.
    
5. Cross-Site Scripting.
    
6. CSRF.
    
7. File upload and path traversal.
    
8. SSRF and server-side vulnerabilities.
    
9. Business logic.
    
10. Advanced API and HTTP protocol vulnerabilities.
    

This sequence is a suggested study path, not a requirement imposed by the Academy.

---

## 8. Advantages and Limitations

### Advantages

- Free educational platform.
    
- Practical interactive labs.
    
- Detailed technical explanations.
    
- Integration with Burp Suite.
    
- Multiple vulnerability categories.
    
- Progressive difficulty levels.
    
- Suitable for self-directed learning.
    

### Limitations

- Labs are simulated training environments.
    
- Completing labs does not prove professional assessment experience.
    
- Some vulnerabilities require additional knowledge beyond the provided exercise.
    
- Lab completion alone does not demonstrate the ability to assess a complex production application.
    
- The Academy does not replace secure software development or real-world assessment methodology.
    

---

## 9. Security Best Practices Learned

The Academy supports understanding of important secure development practices:

- Validate untrusted input on the server.
    
- Use parameterized database queries.
    
- Enforce authorization for every sensitive operation.
    
- Secure authentication and session management.
    
- Apply context-aware output encoding.
    
- Restrict file access and upload handling.
    
- Validate external request destinations.
    
- Apply secure HTTP and cookie configurations.
    
- Implement appropriate logging and monitoring.
    
- Test security controls throughout development.
    

---

## 10. Practical Work and Evidence

Document actual Academy progress without claiming that uncompleted labs were solved.

Suggested evidence:

- Academy learning dashboard.
    
- Completed lab status.
    
- Vulnerability topic notes.
    
- Sanitized Burp Suite request and response screenshots.
    
- Personal explanation of the root cause.
    
- Remediation notes.
    

A useful record for an individual lab:

```
## Lab: [Actual Lab Name]

### Vulnerability Category
[Category]

### Learning Objective
[What the exercise teaches]

### Technical Explanation
[How the vulnerability occurs]

### Investigation
[What was examined]

### Root Cause
[Underlying security weakness]

### Remediation
[How to prevent the issue]

### Status
[Actual completion status]

### Evidence
[Sanitized screenshot or notes]
```

Do not publish confidential information, real credentials or sensitive session data.

---

## 11. Important Terms

|Term|Meaning|
|---|---|
|Web Security Academy|PortSwigger's online web security training platform.|
|Interactive Lab|A controlled environment for practicing a security concept.|
|DAST|Dynamic Application Security Testing.|
|HTTP|Protocol used for web communication.|
|XSS|Cross-Site Scripting.|
|CSRF|Cross-Site Request Forgery.|
|SSRF|Server-Side Request Forgery.|
|SQL Injection|Injection of untrusted input into database queries.|
|Authentication|Verification of identity.|
|Authorization|Control over permitted actions and resources.|
|Business Logic|Rules governing application workflows.|

---

## 12. Official References

1. PortSwigger Web Security Academy: [https://portswigger.net/web-security](https://portswigger.net/web-security)
    
2. Academy Learning Paths: [https://portswigger.net/web-security/learning-paths](https://portswigger.net/web-security/learning-paths)
    
3. SQL Injection: [https://portswigger.net/web-security/sql-injection](https://portswigger.net/web-security/sql-injection)
    
4. Cross-Site Scripting: [https://portswigger.net/web-security/cross-site-scripting](https://portswigger.net/web-security/cross-site-scripting)
    
5. Authentication: [https://portswigger.net/web-security/authentication](https://portswigger.net/web-security/authentication)
    
6. Access Control: [https://portswigger.net/web-security/access-control](https://portswigger.net/web-security/access-control)
    
7. SSRF: [https://portswigger.net/web-security/ssrf](https://portswigger.net/web-security/ssrf)
    
8. Business Logic Vulnerabilities: [https://portswigger.net/web-security/logic-flaws](https://portswigger.net/web-security/logic-flaws)
    
9. Burp Suite Documentation: [https://portswigger.net/burp/documentation](https://portswigger.net/burp/documentation)
    

---

## 13. Conclusion

PortSwigger Web Security Academy provides a structured environment for learning web application security through theory and interactive practice.

It helps learners understand common vulnerability classes, investigate HTTP communication using Burp Suite and develop a stronger foundation in manual web application security testing.