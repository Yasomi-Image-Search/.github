# Security policy

There is no production release yet; development code is under active review.

Use **Security → Report a vulnerability** in the affected GitHub repository for private reporting when enabled. If unavailable, open a public issue asking a maintainer to enable private reporting without disclosing vulnerability details. Do not include credentials or private media in public reports.

Include the affected revision, platform, impact and a minimal safe reproduction. Maintainers should acknowledge private reports and coordinate fixes before disclosure. No response-time guarantee is implied.

Distributed applications must not contain confidential OAuth secrets. Credentials belong in the OS vault, private account data must be isolated, release assets require integrity validation, and provider responses are untrusted input. Never publish private signing keys.
