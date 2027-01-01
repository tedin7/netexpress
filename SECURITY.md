# Security Policy

## Reporting a Vulnerability

Please report security vulnerabilities privately via GitHub Security Advisories:
<https://github.com/tedin7/netexpress/security/advisories/new>.

## Security Model & Known Limits

- Pure Blood library with `caps: []`, zero `unsafe`, and zero FFI (only depends on Blood's official `xml` package).
- `.xml` and `.xml.gz` are streamed chunk by chunk; `.zip` inputs in the CLI are held in memory during extraction.
- **Important limit:** NeTEx ID hash tables are not yet hardened/salted against adversarial hash-collision inputs (tracked in [issue #4](https://github.com/tedin7/netexpress/issues/4)). Process files from trusted transit publishers until salted hashing lands.
