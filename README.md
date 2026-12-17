# .github

Organization-wide default GitHub files for **Fixxer**.

GitHub automatically uses the files in this repository for every repository in the organization that does not define its own version.

## Pull Request templates

| Template | When to use | How to select it |
| --- | --- | --- |
| Default | Standard PRs, features, and enhancements | Prefilled automatically when you open a PR |
| Bugfix | Non-urgent bug fix | Add `?template=bugfix.md` to the PR compare URL |
| Chore | CI, workflows, config, dependencies, or refactor | Add `?template=chore.md` to the PR compare URL |
| Hotfix | Urgent production fix | Add `?template=hotfix.md` to the PR compare URL |
| Alignment | Aligning existing code with a rule or standard | Add `?template=alignment.md` to the PR compare URL |
| Architecture | Creating or updating an architecture rule or ADR | Add `?template=architecture.md` to the PR compare URL |
| Security | Security vulnerability fix (CVE/GHSA) | Add `?template=security.md` to the PR compare URL |

Example compare URL:

```
https://github.com/<org>/<repo>/compare/<base>...<branch>?expand=1&template=bugfix.md
```

### Header & title conventions

- Keep the first 3 lines (`🔑 Keyword`, `🎫 Ticket`, `🔗 Related PRs`) in that exact format so automated checks can parse them. Use `n/a` when there is no ticket or keyword.
- Keep the ticket ID in the PR title (e.g. `feat(ABC-123): short summary`) so squash-merge commits remain linked to release tooling.

### Notes

- Templates are **optional**. They only prefill the PR description; any part can be edited or removed, and nothing is enforced here.
- A repository that has its own PR template (in `.github/`, `docs/` or its root) uses its own instead of these.
- PRs opened via CLI/API are not pre-filled: copy the matching template into the body.
- This repository is **public**: never add confidential or internal information here.

## Layout

```
.github/
├── pull_request_template.md        # default template (standard PRs & features)
└── PULL_REQUEST_TEMPLATE/
    ├── alignment.md
    ├── architecture.md
    ├── bugfix.md
    ├── chore.md
    ├── hotfix.md
    └── security.md
```
