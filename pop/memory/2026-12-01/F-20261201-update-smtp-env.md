---
id: F-20261201-update-smtp-env
date: 2026-12-01
---
# Installer environment compatibility

User authorized correcting the updater and retrying the production deployment after its SMTP_HOST rejection. Continue the explicitly authorized main hotfix route. Accept the same SMTP settings and derived-origin allowance key as the installer; do not restage or rewrite retained secrets. The origin allowance remains rederived before deployment.

Evidence: [[install/update.sh|Updater]] — follow for environment compatibility; [[install/test.sh|Installer contract tests]] — follow for self-update with SMTP configuration and credential redaction. Specs/DOX impact: no new operational contract; restores shared installer-environment compatibility while preserving existing continuity and promotion gates.
