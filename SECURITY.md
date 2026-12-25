# Security Policy

## Reporting a Vulnerability

Please **do not** open public GitHub issues for security vulnerabilities.

Instead, use GitHub's **Private Vulnerability Reporting** feature on the public repository:
https://github.com/RayAstra/ADN-Browser/security/advisories/new

Include:
- ADN Browser version (`adn://settings` -> About ADN)
- Windows version
- Steps to reproduce or proof-of-concept
- Expected vs. actual security impact

## Security Commitments

- **Sandboxed Browsing**: Web content runs in isolated, sandboxed processes kept current with OS security updates.
- **Local Privacy by Default**: ADN Browser does not collect or transmit personal browsing data or telemetry.
- **Encrypted Local Vault**: Saved credentials are protected with OS-level local encryption and never stored in plaintext.
- **Automatic Protections**: HTTPS upgrade, Global Privacy Control (`Sec-GPC: 1`), and ADN Shield are enabled out of the box.
- **No Console Logging**: Webpage console output is never written to disk.
