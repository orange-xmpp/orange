# Security policy

## Reporting a vulnerability

Use GitHub's [private vulnerability reporting form][report] to contact the
Orange maintainers. Keep security reports out of public issues and pull
requests. Include the affected version or commit, the impact you observed
and the steps to reproduce it. Remove passwords and other secrets from logs
before attaching them.

We aim to acknowledge reports in the private thread within seven calendar
days. We use that thread to confirm the impact and coordinate disclosure.

## Supported releases and fixes

Before 1.0, only the latest Orange release receives security fixes. We ship
a fix in a new release, describe it in `NEWS` and publish a GitHub security
advisory with the affected versions and the version to upgrade to. When a
vulnerability warrants a CVE, we request one if needed and include its ID
in the advisory.

## Threat model

The agent protects credentials at rest. Malware running as the same user
is outside that protection.

[report]: https://github.com/orange-xmpp/orange/security/advisories/new
