# Security Policy

## Reporting

Report vulnerabilities privately to OmniPays maintainers. Do not open public issues for unpatched vulnerabilities.

Include affected contract/protocol IDs, network, reproduction steps, and impact.

## Security notes

- Protect aggregator admin keys; admin controls adapter registration and pause/removal.
- Never commit secret keys or populated `.env` files.
- Validate destination network before running deploy/manual scripts.
- Review audit reports in `audits/` alongside current code before production deployment.
