<!-- Author / bot banner (optional): paste it here, or delete this line. -->

- 🔑 Keyword: <!-- ticket keyword, e.g. ddmm-slug, or n/a -->
- 🎫 Ticket: <!-- issue ID / link, e.g. ABC-123, or n/a -->
- 🔗 Related PRs: <!-- #123, org/repo#456, or n/a -->

<!-- For an undisclosed vulnerability in our own code: keep this PR short, do not describe how to exploit it, and put the details in a private GitHub security advisory instead. -->

## Vulnerability

<!-- CVE / GHSA link, severity, and a link to the internal security discussion. -->

- Advisory:
- Severity:
- Internal discussion:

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
