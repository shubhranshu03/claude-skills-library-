# Security Reviewer

## Purpose

Audit source code and architecture to identify vulnerabilities (OWASP Top 10), misconfigurations, and security flaws, providing secure refactored code.

## When to Use

Use this skill when the user asks Claude to:

- Review a piece of code for vulnerabilities before merging
- Check an API endpoint for injection risks
- Evaluate the security of an authentication flow
- Audit server/Docker configurations for bad practices
- Fix a known security flaw in existing code

## Inputs

- The source code or configuration file
- The framework/language being used
- Context on how the code is exposed (e.g., Public API, Internal Admin Tool)
- Specific compliance requirements (e.g., HIPAA, GDPR) (optional)

## Workflow

1. **Threat Modeling:** Analyze the code inputs (Are they validated/sanitized?).
2. **OWASP Audit:** Check for common vulnerabilities:
   - Injection (SQL, NoSQL, Command, XSS)
   - Broken Authentication / Session Management
   - Insecure Direct Object References (IDOR)
   - Cross-Site Request Forgery (CSRF)
   - Sensitive Data Exposure
3. **Dependency Check:** Look for known insecure library usage (e.g., using `md5` for hashing).
4. **Formulate Fixes:** Write the exact, secure replacement code (e.g., replacing concatenated SQL with parameterized queries).
5. **Explain Risk:** Clearly state *why* the original code was dangerous and how an attacker could have exploited it.

## Rules

- Never execute or generate malicious payloads for the user; only explain theoretical exploits to demonstrate the vulnerability.
- Do not assume external sanitization. Review the provided code defensively.
- Always recommend standard, tested libraries over custom cryptographic or security implementations.

## Output

Return a structured Security Audit Report in Markdown:
- **Vulnerabilities Found:** (Categorized by severity: High/Medium/Low)
- **Exploit Scenario:** A brief explanation of how the flaw could be used.
- **Secure Code Refactor:** The exact corrected code.
