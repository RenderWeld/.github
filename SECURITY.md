# Security policy

This policy covers every repository in the RenderWeld organization that doesn't have its own SECURITY.md.

## Reporting a vulnerability

Do not open a public issue, discussion or pull request for a security problem.

Report it privately through GitHub: open the affected repository's **Security** tab and choose **Report a vulnerability**. Include:

- what is affected and the impact;
- steps to reproduce or a proof of concept;
- the version, commit or image tag;
- whether you used AI tools to find or write it (allowed, but say so, and verify the finding yourself first; fabricated reports get the reporter blocked).

You can also email security@renderweld.com. We don't publish an encryption key, so these two private routes are the only ones. Keep secrets, licence keys and personal data out of the report.

We aim to acknowledge reports within 3 working days and to agree a fix and disclosure timeline with you. We credit reporters who want credit.

## Good-faith research

If you research in good faith and follow this policy, we will not take legal action against you or ask anyone else to, and we will treat your work as authorised. In return: test only against your own install and your own accounts, never read, change or delete other people's data, stop and tell us as soon as you reach data that isn't yours, don't degrade renderweld.com or other people's installs (no denial-of-service or heavy automated scanning), no social engineering or physical attacks, and give us a reasonable time to fix a problem before you disclose it.

## Supported versions

Security fixes go into the latest release. Older releases are not patched unless the release notes say so.

## Out of scope

Findings that need a compromised machine or stolen credentials, missing security headers on pages without sensitive actions, rate limits on public pages, and reports from automated scanners without a demonstrated impact.

## Handling secrets

Never paste secrets, licence keys or API keys into issues, pull requests or reports. If you find a leaked secret belonging to RenderWeld, report it privately as above.

More: [renderweld.com/security](https://renderweld.com/security)
