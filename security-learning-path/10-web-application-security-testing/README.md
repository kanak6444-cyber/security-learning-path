# 10 - Web Application Security Testing

## Objective
Learn the OWASP Top 10 and practice safe, non-destructive checks against an application you own or a legal target (e.g. OWASP Juice Shop, DVWA).

## OWASP Top 10 (2021) — quick reference
1. Broken Access Control
2. Cryptographic Failures
3. Injection (SQLi, XSS, etc.)
4. Insecure Design
5. Security Misconfiguration
6. Vulnerable and Outdated Components
7. Identification and Authentication Failures
8. Software and Data Integrity Failures
9. Security Logging and Monitoring Failures
10. Server-Side Request Forgery (SSRF)

## Practice Targets (legal by design)
- OWASP Juice Shop: `docker run -p 3000:3000 bkimminich/juice-shop`
- DVWA: `docker run -p 80:80 vulnerables/web-dvwa`

## Safe Recon Commands
```bash
whatweb http://localhost:3000                 # fingerprint tech stack
curl -I http://localhost:3000                  # inspect response headers
nikto -h http://localhost:3000                  # automated misconfig scan
```

## Script: header_security_check.py
Checks a target for common missing security headers (a purely observational, non-intrusive check).
```python
#!/usr/bin/env python3
"""header_security_check.py - report missing common security headers."""
import sys
import requests

EXPECTED_HEADERS = [
    "Content-Security-Policy",
    "X-Content-Type-Options",
    "X-Frame-Options",
    "Strict-Transport-Security",
    "Referrer-Policy",
]

def check(url: str):
    resp = requests.get(url, timeout=10)
    print(f"Status: {resp.status_code}")
    for header in EXPECTED_HEADERS:
        status = "OK" if header in resp.headers else "MISSING"
        print(f"  [{status}] {header}")

if __name__ == "__main__":
    if len(sys.argv) != 2:
        print("Usage: python3 header_security_check.py <url>")
        sys.exit(1)
    check(sys.argv[1])
```

## Using Burp Suite (proxy-based testing)
1. Set browser proxy to `127.0.0.1:8080`.
2. Import Burp's CA cert into the browser for HTTPS interception.
3. Browse the target app; review requests in the Proxy > HTTP history tab.
4. Send interesting requests to Repeater to modify and resend manually.

## Checklist
- [ ] Ran Juice Shop or DVWA locally
- [ ] Used whatweb/nikto against the practice target
- [ ] Ran header_security_check.py and reviewed results
- [ ] Intercepted a request with Burp Suite
