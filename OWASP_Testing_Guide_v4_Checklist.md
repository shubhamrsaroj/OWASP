# 🔒 OWASP Web Application Security Testing Checklist (v4)

## 📋 Table of Contents
1. [Information Gathering](#1-information-gathering)
2. [Configuration Management](#2-configuration-and-deployment-management)
3. [Identity Management](#3-identity-management)
4. [Authentication](#4-authentication)
5. [Authorization](#5-authorization)
6. [Session Management](#6-session-management)
7. [Input Validation](#7-input-validation)
8. [Error Handling](#8-error-handling)
9. [Cryptography](#9-cryptography)
10. [Business Logic](#10-business-logic)
11. [Client-Side Testing](#11-client-side-testing)
12. [API Testing](#12-api-testing)
13. [Web Services](#13-web-services)
14. [Mobile Application Testing](#14-mobile-application-testing)

## 🕵️ Testing Methodology Legend
- ❌ Not Tested
- 🟡 Partially Tested
- ✅ Fully Tested
- 🚫 Not Applicable

## 1. Information Gathering
- [ ] Identify application technologies
- [ ] Map application architecture
- [ ] Discover hidden parameters
- [ ] Analyze server headers
- [ ] Enumerate application endpoints

### Tools
- Burp Suite
- OWASP ZAP
- Nmap
- Wireshark

## 2. Configuration and Deployment Management
- [ ] Check for unnecessary HTTP methods
- [ ] Test HTTP Strict Transport Security (HSTS)
- [ ] Verify secure server configurations
- [ ] Check for misconfigured CORS
- [ ] Test SSL/TLS configurations

### Recommended Checks
```bash
# Check HSTS
curl -s -I https://example.com | grep Strict-Transport-Security

# Check SSL/TLS
testssl.sh https://example.com
```

## 3. Identity Management
- [ ] Test user registration process
- [ ] Analyze password complexity
- [ ] Check password reset mechanisms
- [ ] Test for username enumeration
- [ ] Verify multi-factor authentication
- [ ] Test session management

### Password Complexity Requirements
- Minimum 12 characters
- Mix of uppercase, lowercase
- Include numbers and symbols
- No common dictionary words

## 4. Authentication
- [ ] Test for weak password policies
- [ ] Check for brute-force protection
- [ ] Test remember me functionality
- [ ] Verify logout mechanism
- [ ] Test OAuth/SSO implementations
- [ ] Check for credential storage security

### Brute Force Protection Test
```python
def test_brute_force(url, username):
    for i in range(10):
        attempt_login(url, username, weak_password)
        check_account_lockout()
```

## 5. Authorization
- [ ] Test horizontal privilege escalation
- [ ] Check vertical privilege escalation
- [ ] Verify access control mechanisms
- [ ] Test direct object references
- [ ] Check role-based access control

### Privilege Escalation Checklist
- Test changing user IDs
- Attempt accessing admin panels
- Verify role restrictions

## 6. Session Management
- [ ] Test session fixation
- [ ] Check session timeout
- [ ] Verify secure session tokens
- [ ] Test cookie attributes
- [ ] Check for session hijacking vulnerabilities

### Session Security Indicators
```
- Secure flag
- HttpOnly flag
- SameSite attribute
- Encrypted session tokens
```

## 7. Input Validation
- [ ] Test for SQL injection
- [ ] Check for XSS vulnerabilities
- [ ] Test for command injection
- [ ] Verify input length limits
- [ ] Check for XML/JSON injection
- [ ] Test for file inclusion vulnerabilities

### Injection Testing Payload Examples
```
' OR 1=1 --
<script>alert('XSS')</script>
../../etc/passwd
```

## 8. Error Handling
- [ ] Check for information disclosure
- [ ] Test error messages
- [ ] Verify secure error handling
- [ ] Check for stack traces
- [ ] Test exception management

## 9. Cryptography
- [ ] Test encryption mechanisms
- [ ] Check key management
- [ ] Verify secure random number generation
- [ ] Test for weak cryptographic algorithms
- [ ] Check certificate validation

### Cryptographic Strength
- Use AES-256
- RSA 2048+ bit keys
- HTTPS/TLS 1.2+

## 10. Business Logic
- [ ] Test transaction flows
- [ ] Check for race conditions
- [ ] Verify business logic constraints
- [ ] Test for workflow manipulation
- [ ] Check for improper data validation

## 11. Client-Side Testing
- [ ] Test client-side validation
- [ ] Check for HTML5 security issues
- [ ] Verify local storage security
- [ ] Test for cross-site flashing
- [ ] Check for client-side encryption

## 12. API Testing
- [ ] Test API authentication
- [ ] Check for rate limiting
- [ ] Verify input validation
- [ ] Test for excessive data exposure
- [ ] Check for improper methods

### API Security Checklist
- Use OAuth 2.0/JWT
- Implement rate limiting
- Validate all inputs
- Use HTTPS
- Minimal data exposure

## 13. Web Services
- [ ] Test SOAP/REST interfaces
- [ ] Check for XML/JSON vulnerabilities
- [ ] Verify service authentication
- [ ] Test for insecure direct object references
- [ ] Check for service-level access controls

## 14. Mobile Application Testing
- [ ] Test mobile app authentication
- [ ] Check for insecure data storage
- [ ] Verify secure communication
- [ ] Test for reverse engineering risks
- [ ] Check for platform-specific vulnerabilities

## 🚨 Ethical Considerations
- Always get explicit permission
- Only test on systems you own
- Document and responsibly disclose findings
- Never exploit vulnerabilities maliciously

## 📚 Additional Resources
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [NIST Security Guidelines](https://www.nist.gov/cybersecurity)
- [CWE Top 25 Vulnerabilities](https://cwe.mitre.org/top25/archive/2022/2022_cwe_top25.html)

## 📝 Disclaimer
This checklist is a guide. Always adapt to specific application contexts and consult security professionals.

---

**Last Updated**: August 2025
**Version**: 4.0
