# Security

Do not report vulnerabilities through a public issue. Contact
security@antfly.io with the affected component, reproduction details, and
impact. Do not include active credentials in the report.

The Kickstart must use a dedicated, instance-scoped, read-only Antfly key for
retrieval. Generation credentials remain server-side and separate. The model
and browser must not receive Antfly management credentials.

See [`shared/security/read-only-tools.json`](shared/security/read-only-tools.json)
and [`docs/validation.md`](docs/validation.md) for enforced boundaries and
release checks.
