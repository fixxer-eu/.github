# .github

Organization-wide default GitHub files for **Fixxer**.

GitHub automatically uses the files in this repository for every repository in the organization that does not define its own version.

## Pull Request templates

| Template | When to use | How to select it |
| --- | --- | --- |
| Default | Any standard PR | Prefilled automatically when you open a PR |
| Feature | New feature or enhancement | Add `?template=feature.md` to the PR compare URL |
| Bugfix | Non-urgent bug fix | Add `?template=bugfix.md` to the PR compare URL |
| Hotfix | Urgent production fix | Add `?template=hotfix.md` to the PR compare URL |

Example compare URL:

```
https://github.com/<org>/<repo>/compare/<base>...<branch>?expand=1&template=feature.md
```

You can also switch from the default template: open the **Preview** tab of the PR description and click one of the template links at the top.

### Notes

- Templates are **optional**. They only prefill the PR description; any part can be edited or removed, and nothing is enforced.
- A repository that has its own PR template (in `.github/`, `docs/` or its root) uses its own instead of these.
- PRs created through the API or CLI are not prefilled automatically; tools can read these files and send them as the PR body.
- This repository is **public**: never add confidential or internal information here.

## Layout

```
.github/
├── pull_request_template.md        # default template
└── PULL_REQUEST_TEMPLATE/
    ├── feature.md
    ├── bugfix.md
    └── hotfix.md
```
