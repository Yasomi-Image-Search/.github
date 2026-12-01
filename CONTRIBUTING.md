# Contributing

Use a focused branch and a pull request in the repository that owns the change. Never force-push shared branches. Coordinate engine contract changes across all clients and pin tested engine revisions.

Rust changes require formatting, Clippy, tests and a build. Slint interfaces must compile and be tested through native facilities; web DOM tests do not exercise Slint. Flutter changes require formatting, analysis, widget tests and the applicable native build. Record exact commands and results, including unavailable platform checks.

Provider contributions need current official API documentation, terms/attribution review, realistic sanitized parser fixtures, error and pagination handling, safe rating mappings, and a separate opt-in live test. Never include API keys, passwords, session cookies or confidential client secrets. Mark incomplete adapters honestly in PROVIDERS.md. Do not bypass access restrictions or anti-bot controls.

Keep networking, filesystem work and decoding off UI threads. Preserve source attribution and user data. Add meaningful tests for non-trivial behavior and trust boundaries. Keep generated bridge code reproducible and commit lockfiles.

Code is contributed under GPL-3.0-or-later. Include third-party attribution where required.
