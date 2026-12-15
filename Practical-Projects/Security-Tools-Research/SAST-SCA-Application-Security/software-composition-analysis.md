# Software Composition Analysis (SCA)

## 1. Introduction

### What is Software Composition Analysis?

Software Composition Analysis (SCA) is a security practice used to identify, monitor and assess third-party and open-source components included in software applications.

Modern applications rarely consist entirely of code written by their own developers. They use external libraries, frameworks, packages and other components to provide functionality.

These dependencies can contain known vulnerabilities, outdated versions, incompatible licenses or unsupported components.

SCA helps organizations understand what software components are included in an application and whether those components introduce security or compliance risks.

### Why is SCA important?

SCA helps organizations:

- Identify vulnerable open-source dependencies.
    
- Discover direct and transitive packages.
    
- Track component versions.
    
- Identify known CVEs.
    
- Review open-source license information.
    
- Generate Software Bills of Materials.
    
- Prioritize dependency updates.
    
- Monitor third-party software risks.
    

---

## 2. How SCA Works

An SCA tool examines project files and package information to identify software components.

A typical process is:

1. The tool inspects dependency manifests and lockfiles.
    
2. It identifies package names and versions.
    
3. It builds a dependency inventory.
    
4. It checks components against vulnerability and license information.
    
5. It identifies affected versions.
    
6. It reports security and compliance findings.
    
7. Developers review and update affected dependencies.
    

### Dependency manifests and lockfiles

A manifest declares the dependencies a project requires.

A lockfile records resolved package versions and often provides more precise information about the installed dependency tree.

Examples include:

|Ecosystem|Manifest|Lockfile|
|---|---|---|
|Node.js|`package.json`|`package-lock.json`|
|Python|`pyproject.toml`|`poetry.lock`|
|PHP Composer|`composer.json`|`composer.lock`|
|Java Maven|`pom.xml`|Dependency resolution data|
|.NET|Project files|`packages.lock.json`, where used|
|Ruby|`Gemfile`|`Gemfile.lock`|

The files available depend on the project's programming language and package manager.

---

## 3. Direct and Transitive Dependencies

### Direct dependencies

A direct dependency is a package explicitly declared by the application.

Example:

```
{
  "dependencies": {
    "express": "^4.0.0"
  }
}
```

The application directly depends on Express.

### Transitive dependencies

A transitive dependency is installed because another package requires it.

For example:

```
Application
    |
    v
Package A
    |
    v
Package B
    |
    v
Package C
```

The application directly declares Package A, while Packages B and C may be installed through its dependency chain.

Transitive dependencies matter because a vulnerable package can affect an application even when developers did not explicitly add it.

---

## 4. Common SCA Findings

### Vulnerable dependencies

A package version may contain a known security vulnerability recorded in public vulnerability databases.

### Outdated components

An application may use an old package version that no longer receives security updates.

### Unsupported packages

A component may be abandoned or no longer maintained.

### License risks

Open-source components may use licenses with obligations that require legal or organizational review.

### Dependency confusion and supply-chain risks

Incorrect package sourcing, malicious packages and compromised dependencies can introduce security risks into development environments.

SCA helps with component visibility and vulnerability identification, but additional supply-chain controls are required to address all these threats.

---

## 5. Important SCA Concepts

|Concept|Explanation|
|---|---|
|CVE|Public identifier for a known vulnerability.|
|CVSS|Standardized vulnerability severity scoring system.|
|Package|Reusable software component.|
|Dependency tree|Relationship between direct and transitive dependencies.|
|SBOM|Software Bill of Materials listing software components.|
|License compliance|Reviewing licenses and their obligations.|
|Vulnerability database|Information source containing known security vulnerabilities.|
|Remediation|Updating, replacing or otherwise addressing a vulnerable component.|

### Software Bill of Materials (SBOM)

An SBOM is a structured inventory of software components used in an application.

It can include:

- Component name.
    
- Component version.
    
- Supplier or publisher.
    
- Package identifier.
    
- Dependency relationships.
    
- License information.
    
- Other component metadata.
    

Common SBOM formats include:

- SPDX.
    
- CycloneDX.
    

An SBOM improves software transparency and helps organizations respond to newly disclosed vulnerabilities.

---

## 6. Common SCA Tools

|Tool|Main Purpose|
|---|---|
|Snyk Open Source|Dependency vulnerability identification and remediation guidance.|
|OWASP Dependency-Check|Identifies known vulnerabilities in project dependencies.|
|Trivy|Scans dependencies, container images and other supported targets.|
|Mend|Software composition and application security capabilities.|
|GitHub Dependabot|Identifies dependency vulnerabilities and can propose updates.|
|Sonatype Lifecycle|Provides software component governance and policy capabilities.|

Tool features, integrations and licensing differ. Verify the capabilities of the selected edition before adopting it.

---

## 7. Example SCA Workflow

### Step 1: Identify the project

Select the repository and determine its package ecosystem.

### Step 2: Review dependency files

Identify manifests and lockfiles.

For a Node.js project:

```
ls -lah
```

Review:

```
cat package.json
```

If available:

```
cat package-lock.json
```

### Step 3: Run an SCA scan

The exact command depends on the selected SCA tool.

For example, with Snyk:

```
snyk test
```

### Step 4: Review findings

Check:

- Package name.
    
- Installed version.
    
- Vulnerability identifier.
    
- Severity.
    
- Dependency path.
    
- Fixed version.
    
- Application exposure and usage.
    

### Step 5: Remediate

Possible remediation actions include:

- Upgrade to a fixed version.
    
- Replace an affected package.
    
- Remove an unnecessary dependency.
    
- Apply a vendor-supported workaround.
    
- Document a justified exception.
    

### Step 6: Retest

Run the scan again and compare the results.

A successful remediation should be supported by evidence from the updated dependency state and the subsequent scan.

---

## 8. Dependency-Check Example

OWASP Dependency-Check is an SCA tool that identifies known vulnerabilities in project dependencies.

Official project: [https://github.com/dependency-check/DependencyCheck](https://github.com/dependency-check/DependencyCheck)

A typical CLI workflow is:

```
dependency-check.sh --version
```

Scan a project:

```
dependency-check.sh \
  --project "Example Application" \
  --scan /path/to/project \
  --out /path/to/reports
```

The tool can generate reports for reviewing identified components and potential vulnerabilities.

The exact command and available report formats depend on the installed version.

---

## 9. SCA in CI/CD

SCA can be integrated into a CI/CD pipeline to identify vulnerable dependencies before software is released.

```
Developer Commit
       |
       v
Dependency Installation
       |
       v
SCA Scan
       |
       v
Vulnerability Evaluation
       |
       v
Security Policy Check
       |
       v
Build / Release Decision
```

Organizations should define:

- Which dependency findings require immediate action.
    
- Which severity levels block releases.
    
- How exceptions are approved.
    
- How outdated packages are tracked.
    
- How dependency updates are tested.
    
- How SBOMs are generated and retained.
    

---

## 10. Prioritizing SCA Findings

Not every vulnerable dependency presents the same level of risk.

Consider:

- Severity and exploitability.
    
- Whether the vulnerable code is reachable.
    
- Whether the affected functionality is used.
    
- Whether the application is internet-facing.
    
- Whether a fixed version exists.
    
- Whether a vendor workaround is available.
    
- Business impact.
    

A high-severity finding should be investigated promptly, but severity alone does not establish exploitability in the application.

---

## 11. Advantages and Limitations

### Advantages

- Improves visibility into third-party components.
    
- Identifies known dependency vulnerabilities.
    
- Helps manage direct and transitive dependencies.
    
- Supports license reviews.
    
- Improves software supply-chain awareness.
    
- Supports SBOM generation and maintenance.
    
- Can be integrated into CI/CD.
    

### Limitations

- Vulnerability databases may not contain every vulnerability.
    
- Package identification may be incomplete.
    
- Findings require application-context review.
    
- SCA does not identify every custom-code vulnerability.
    
- A clean scan does not prove that dependencies are completely secure.
    
- Updating packages can introduce compatibility or functional problems.
    

---

## 12. Best Practices

- Maintain dependency manifests and lockfiles.
    
- Keep dependencies updated.
    
- Scan projects regularly.
    
- Include transitive dependencies in assessments.
    
- Review package maintainers and sources.
    
- Use trusted package registries.
    
- Generate and retain SBOMs.
    
- Establish a dependency remediation process.
    
- Test application functionality after upgrades.
    
- Document accepted risks and exceptions.
    

---

## 13. Practical Work and Evidence

For an SCA assessment, preserve:

- Project and branch details.
    
- Dependency manifest and lockfile names.
    
- Tool name and version.
    
- Scan date.
    
- Scan command or configuration.
    
- Vulnerability report.
    
- Package and version information.
    
- Remediation recommendations.
    
- Retest evidence.
    

Do not publish confidential source code, private package credentials or internal repository information.

---

## 14. Official References

1. OWASP Dependency-Check: [https://owasp.org/www-project-dependency-check/](https://owasp.org/www-project-dependency-check/)
    
2. Dependency-Check GitHub: [https://github.com/dependency-check/DependencyCheck](https://github.com/dependency-check/DependencyCheck)
    
3. Snyk Open Source Documentation: [https://docs.snyk.io/scan-with-snyk/snyk-open-source](https://docs.snyk.io/scan-with-snyk/snyk-open-source)
    
4. CycloneDX: [https://cyclonedx.org/](https://cyclonedx.org/)
    
5. SPDX: [https://spdx.dev/](https://spdx.dev/)
    
6. NIST Secure Software Development Framework: [https://csrc.nist.gov/Projects/ssdf](https://csrc.nist.gov/Projects/ssdf)
    

---

## 15. Conclusion

Software Composition Analysis is an important part of application security because modern applications depend heavily on external software components.

SCA provides visibility into dependencies, helps identify known vulnerabilities and supports software supply-chain security.

It should be combined with SAST, DAST, secure dependency management and regular security reviews.