# Security policy

This is an experimental documentation and skill package, not a hosted service. Security reports may include credential disclosure, unsafe database targeting or instructions that bypass an approval gate.

Do not put credentials, production data, database dumps, sensitive logs or vulnerability reproduction details in public issues or PRs. If you already have an agreed private maintainer contact, send a minimal, redacted description there. If you do not have one, ask a maintainer for a private contact without describing the issue. No repository-specific private reporting channel is advertised here, and GitHub private vulnerability reporting is not claimed to be enabled.

If a credential is exposed, revoke or rotate it promptly with the owner; deleting it from the latest revision is not enough. Coordinate any history rewrite or disclosure with the owner. Do not ask contributors to provide production credentials or original customer data to reproduce a report.

A skill's instructions are not an enforced sandbox. Review actual commands, permissions, test identity and approvals in any project that uses this profile.

Reports about this profile's instructions belong here. Defects in the upstream Laravel Go framework or its bundled native skills belong to their own repositories; this project neither redistributes nor supports them. See the [governance contract](design/11-package-validation-and-governance.md).
