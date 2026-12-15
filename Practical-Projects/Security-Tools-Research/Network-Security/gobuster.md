# Gobuster – Directory, DNS and Virtual Host Enumeration

## 1. Introduction

### What is Gobuster?

Gobuster is a command-line enumeration tool written in Go. It is used during authorized security assessments to discover web directories, files, DNS subdomains, virtual hosts and other resources that may not be directly visible through normal website navigation.

Official project: [https://github.com/OJ/gobuster](https://github.com/OJ/gobuster)

Gobuster uses wordlists to generate candidate names and sends requests or queries to determine which resources exist.

### Why is it used?

Web applications may contain resources that are not linked from their public pages, such as:

- Administrative directories.
    
- Login pages.
    
- Backup files.
    
- Configuration paths.
    
- Development endpoints.
    
- API routes.
    
- Hidden virtual hosts.
    
- Subdomains.
    

Gobuster helps security assessors identify these resources for further review.

**Important:** Discovering a path or subdomain does not automatically mean that it is vulnerable. Each discovery must be investigated and validated.

---

## 2. How Gobuster Works

Gobuster takes a target, a wordlist and an enumeration mode.

It generates candidate names from the wordlist and tests them against the target.

### Basic workflow

```
Select Target
     |
     v
Select Enumeration Mode
     |
     v
Choose Wordlist
     |
     v
Generate Candidate Names
     |
     v
Send HTTP Requests or DNS Queries
     |
     v
Analyze Responses
     |
     v
Display Discovered Resources
```

### Wordlists

A wordlist is a text file containing possible directory names, filenames, subdomains or virtual-host names.

For example:

```
admin
login
backup
uploads
config
api
```

Gobuster tests the candidate values against the selected target.

The quality and size of the wordlist affect the results, scan duration and number of requests.

---

## 3. Main Gobuster Modes

|Mode|Purpose|
|---|---|
|`dir`|Discovers web directories and files.|
|`dns`|Discovers DNS subdomains.|
|`vhost`|Identifies possible virtual hosts on a web server.|
|`fuzz`|Replaces a specified placeholder with wordlist entries in requests.|
|`s3`|Checks for S3 bucket names.|
|`gcs`|Checks for Google Cloud Storage bucket names.|
|`tftp`|Performs TFTP enumeration.|

Mode availability and options can vary by Gobuster version. Check the installed version's help output.

---

## 4. Installation

### Linux

On systems with Go available:

```
go install github.com/OJ/gobuster/v3@latest
```

Ensure that the Go binary directory is included in the PATH.

Check installation:

```
gobuster version
```

Display available modes:

```
gobuster help
```

### Kali Linux

Gobuster may also be available through the distribution's package repositories:

```
sudo apt update
sudo apt install gobuster
```

Verify:

```
gobuster version
```

Use the official project documentation for installation requirements and version-specific instructions.

---

## 5. Directory and File Enumeration

### Basic directory scan

```
gobuster dir -u https://example.com -w /path/to/wordlist.txt
```

Explanation:

- `dir`: Selects directory and file enumeration.
    
- `-u`: Specifies the target URL.
    
- `-w`: Specifies the wordlist.
    

### Specify file extensions

```
gobuster dir -u https://example.com \
-w /path/to/wordlist.txt \
-x php,txt,html,bak
```

The `-x` option adds file extensions to candidate names.

For example, a candidate named `admin` may be tested as `admin.php`, `admin.txt` and other selected extensions.

### Specify status codes

```
gobuster dir -u https://example.com \
-w /path/to/wordlist.txt \
-s 200,204,301,302,403
```

The `-s` option selects status codes to display, subject to the installed version's behavior.

### Save results

```
gobuster dir -u https://example.com \
-w /path/to/wordlist.txt \
-o gobuster-results.txt
```

The `-o` option saves results to a file.

### Add a request delay

```
gobuster dir -u https://example.com \
-w /path/to/wordlist.txt \
--delay 500ms
```

A delay can help control request frequency. Follow the target owner's rate limits and assessment rules.

---

## 6. Understanding HTTP Status Codes

Gobuster relies on HTTP responses to help identify resources.

|Status code|Meaning|Interpretation|
|---|---|---|
|200|OK|The server returned a successful response.|
|201|Created|A resource was created.|
|204|No Content|The request succeeded without a response body.|
|301|Moved Permanently|The resource has a permanent redirect.|
|302|Found|The resource has a temporary redirect.|
|401|Unauthorized|Authentication is required or was not accepted.|
|403|Forbidden|Access is denied.|
|404|Not Found|The requested resource was not found.|
|500|Internal Server Error|The server encountered an error.|

A 403 response may indicate that a resource exists but is not accessible to the current requester. It does not prove that the resource can be accessed by an attacker.

Some applications return custom responses for nonexistent paths. This can cause misleading results, so assessors should investigate response behavior and false positives.

---

## 7. DNS Enumeration

DNS enumeration can help identify subdomains associated with a domain.

Example:

```
gobuster dns -d example.com \
-w /path/to/subdomains.txt
```

Explanation:

- `dns`: Selects DNS enumeration.
    
- `-d`: Specifies the domain.
    
- `-w`: Specifies the subdomain wordlist.
    

Possible discoveries include:

- `dev.example.com`
    
- `mail.example.com`
    
- `api.example.com`
    
- `test.example.com`
    

A discovered subdomain should be checked against the approved scope before any further testing.

DNS enumeration does not guarantee that every subdomain will be found. Results depend on the wordlist, DNS configuration and resolution behavior.

---

## 8. Virtual Host Enumeration

A web server can host multiple websites using the same IP address. This is known as virtual hosting.

Gobuster's `vhost` mode can test possible hostnames.

Example:

```
gobuster vhost -u https://example.com \
-w /path/to/hosts.txt
```

Virtual-host enumeration can help identify additional applications hosted by the same server.

Results should be verified because web servers may return similar responses for unknown hostnames.

---

## 9. Fuzzing Mode

Gobuster's `fuzz` mode replaces a placeholder in a request with values from a wordlist.

Example:

```
gobuster fuzz -u https://example.com/FUZZ \
-w /path/to/wordlist.txt
```

The placeholder `FUZZ` is replaced with each wordlist entry.

Fuzzing can be useful for discovering application routes and resources, but it should be limited to approved testing targets.

---

## 10. Interpreting Results

A Gobuster result should be investigated rather than immediately reported as a vulnerability.

For each discovery, consider:

1. Does the resource actually exist?
    
2. Does the response contain meaningful application content?
    
3. Is authentication required?
    
4. Is access correctly restricted?
    
5. Does the resource expose sensitive information?
    
6. Is the resource intended to be publicly available?
    
7. Can the result be reproduced?
    

For example, discovering `/admin/` only establishes that the server responded in a way consistent with that path. It does not establish an authentication bypass or administrative access.

---

## 11. Real-World Applications

Gobuster can support:

- Web application reconnaissance.
    
- Hidden directory discovery.
    
- Backup-file discovery.
    
- Subdomain enumeration.
    
- Virtual-host discovery.
    
- Application route discovery.
    
- Initial attack-surface mapping.
    

It is often used alongside Nmap, Burp Suite and OWASP ZAP.

|Tool|Role|
|---|---|
|Nmap|Identifies network hosts, ports and services.|
|Gobuster|Discovers web paths, files and hostnames.|
|Burp Suite|Investigates and manipulates HTTP requests.|
|OWASP ZAP|Performs automated and manual web application testing.|

---

## 12. Advantages and Limitations

### Advantages

- Open-source and command-line based.
    
- Supports several enumeration modes.
    
- Uses customizable wordlists.
    
- Supports output files for documentation.
    
- Can be integrated into assessment workflows.
    
- Useful for identifying resources not linked from application pages.
    

### Limitations

- Results depend heavily on wordlist quality.
    
- Large wordlists can generate substantial traffic.
    
- Custom error pages can produce false positives.
    
- It does not prove that discovered resources are vulnerable.
    
- It does not replace manual web application testing.
    
- DNS and virtual-host results may be incomplete.
    

---

## 13. Security Best Practices

- Obtain authorization before enumeration.
    
- Use only approved domains and IP addresses.
    
- Respect rate limits.
    
- Avoid unnecessary large-scale requests.
    
- Use suitable wordlists.
    
- Validate discoveries manually.
    
- Do not attempt to access restricted information without authorization.
    
- Sanitize target names and results before publishing evidence.
    

---

## 14. Practical Work and Evidence

Record actual Gobuster activities using:

|Field|Details|
|---|---|
|Assessment|Name of the authorized assessment or lab.|
|Target|Sanitized target URL or domain.|
|Mode|Directory, DNS, VHost or Fuzz.|
|Wordlist|Wordlist used.|
|Extensions|Extensions selected, if applicable.|
|Command|Exact executed command.|
|Findings|Actual discovered paths or hostnames.|
|Validation|How discoveries were investigated.|
|Evidence|Sanitized screenshots and output files.|

Directory discovery alone must not be reported as a security vulnerability.

---

## 15. Official References

1. Gobuster GitHub Repository: [https://github.com/OJ/gobuster](https://github.com/OJ/gobuster)
    
2. Gobuster Releases: [https://github.com/OJ/gobuster/releases](https://github.com/OJ/gobuster/releases)
    
3. Go Programming Language: [https://go.dev/](https://go.dev/)
    
4. RFC 9110 – HTTP Semantics: [https://www.rfc-editor.org/rfc/rfc9110](https://www.rfc-editor.org/rfc/rfc9110)
    
5. RFC 1034 – Domain Names: [https://www.rfc-editor.org/rfc/rfc1034](https://www.rfc-editor.org/rfc/rfc1034)
    

---

## 16. Conclusion

Gobuster is a useful enumeration tool for discovering web directories, files, DNS subdomains and virtual hosts. It helps security professionals map an application's accessible resources and identify areas that require further investigation.

Its results must be validated using manual testing and other security tools before being treated as confirmed security findings.