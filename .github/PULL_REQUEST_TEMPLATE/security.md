<!-- Keep the first 3 lines in this format when applicable; use "n/a" when there is no ticket or keyword. -->
🔑 Keyword: ddmm-slug
🎫 Ticket: ABC-123
🔗 Related PRs: none

<!-- For an undisclosed vulnerability in our own code: keep this PR short, do not describe how to exploit it, and put the details in a private GitHub security advisory instead. -->

## Vulnerability

<!-- CVE / GHSA link, severity, and the Slack thread in #improve-security-not-bureaucracy. -->

- Advisory:
- Severity:
- Slack thread:

## Exposure

<!-- Which repositories and environments were affected, and is the vulnerable code actually reachable here? ("Are we affected" summary) -->

- Affected repos / environments:
- Reachable: yes / no / partially, because

## Fix

<!-- Version before and after. Per ADR-0004: upgrade the parent package rather than forcing a sub-dependency with pnpm overrides, and respect the 5-day minimumReleaseAge. -->

- Package: `name` from `x.y.z` to `x.y.z`
- Parent package upgraded (if transitive):
- Release age respected (published on):

## Verification

- Lockfile resolves to the fixed version:
- Audit (pnpm audit / bundle audit / Trivy) clean for this advisory:
- Post-deploy check (version running in each environment): none yet

## Checklist

- [ ] One vulnerability / advisory group per PR
- [ ] No pnpm overrides or resolutions added to force a sub-dependency (ADR-0004)
- [ ] No exploit details for undisclosed issues
- [ ] No infra identifiers (account IDs, ARNs, hostnames, IPs, bucket names)
- [ ] No secrets, credentials, or personal data added
