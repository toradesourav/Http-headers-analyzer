# HTTP Header Analyzer

Fetches a URL and grades its HTTP security posture: checks for 8
common security headers (HSTS, CSP, X-Frame-Options, etc.), flags
version-disclosure headers (`Server`, `X-Powered-By`), and reports
cookies missing `Secure`/`HttpOnly`/`SameSite` flags.

## ⚠️ Authorized use only
Only use against systems you own or have explicit written permission
to test.

## Requirements
```
pip install requests
```

## Usage
```bash
python header_analyzer.py --url https://target.com

# Self-signed / internal test targets
python header_analyzer.py --url https://internal.target.com --insecure
```

## What it checks
**Security headers (8):** Strict-Transport-Security,
Content-Security-Policy, X-Frame-Options, X-Content-Type-Options,
Referrer-Policy, Permissions-Policy, Cross-Origin-Opener-Policy,
Cross-Origin-Resource-Policy.

**Info disclosure:** `Server`, `X-Powered-By`, `X-AspNet-Version`,
`X-AspNetMvc-Version` — version strings that help an attacker
fingerprint the stack and pick known exploits.

**Cookies:** every `Set-Cookie` header is checked individually (using
urllib3's `getlist`, since `requests` collapses multiple Set-Cookie
headers into one string) for missing `Secure`, `HttpOnly`, or
`SameSite` flags.

## Status
Part of a personal 100-tool security scripting project. Verified
against a local mock server with a mixed header set (1 good header,
7 missing, 2 disclosure headers) and two cookies — one fully
protected, one missing all three flags. All correctly detected and
scored.

## License
MIT
