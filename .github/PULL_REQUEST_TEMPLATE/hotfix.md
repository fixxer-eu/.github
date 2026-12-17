<!-- Author / bot banner (optional): paste it here, or delete this line. -->

- 🔑 Keyword: <!-- ticket keyword, e.g. ddmm-slug, or n/a -->
- 🎫 Ticket: <!-- issue ID / link, e.g. ABC-123, or n/a -->
- 🔗 Related PRs: <!-- #123, org/repo#456, or n/a -->

## Incident / Impact

<!-- What is broken in production, since when, and who is affected? -->

## Root cause & minimal fix

<!-- Short root cause, and the smallest change that fixes it. -->

## Release flow & rollout

<!-- Ship through the repository's normal release flow (e.g. develop -> staging -> production), only faster. Do not bypass environments unless the incident requires it and it is noted here. -->

- Target branch: per the repository's release flow
- Back-merge / forward-port PR: none
- Rollback plan: revert this PR

## Verification

- Pre-merge verification (local, CI, staging):
- Post-deploy verification (logs, metrics, smoke check):

## Follow-up

- [ ] Follow-up ticket created:
- [ ] Back-merge / forward-port completed (if applicable)

## Checklist

- [ ] Minimal change limited to the incident
- [ ] No secrets, credentials, or personal data added
