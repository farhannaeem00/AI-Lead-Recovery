# Security Policy

## Reporting a vulnerability

Please report suspected vulnerabilities privately through GitHub's private vulnerability reporting feature, if enabled, or contact the maintainer through their GitHub profile. Do not publish credentials, personal lead data, or exploit details in public issues.

## Handling data and credentials

- Keep `.env`, database credentials, JWT secrets, and Gemini API keys out of source control.
- Store deployment secrets in the hosting platform's secret manager.
- Use synthetic lead records for development and tests.
- Review Google Gemini data handling terms before sending customer information.
- Use HTTPS, strong unique secrets, least-privilege database access, backups, and monitoring.
- Treat AI-generated drafts and insights as suggestions requiring human review.

## Project status

This policy is guidance for the repository. It is not an independent security audit or a guarantee of production readiness.
