# Online Boutique - SAST Security Assessment

## Tools
- Gitleaks: No secrets detected in scanned Git history.
- Semgrep: 27 findings identified using p/security-audit.

## Findings
- 1 JavaScript insecure gRPC client connection.
- 2 Go insecure gRPC server findings.
- 2 weak random number generation findings.
- 1 TLS-related finding.
- 4 HTML variable-in-href findings.
- 16 unquoted HTML attribute findings.
- 1 Flask development server configuration finding.

## Assessment
Findings require review and validation.
The gRPC connections use plaintext communication.
The original Google application source is preserved.
No findings have been automatically suppressed.

## Remediation plan
- Review gRPC encryption and service communication.
- Review random number generation.
- Review HTML template escaping and attributes.
- Review Flask server configuration.
- Integrate security scanning into GitHub Actions.
