# python-project-template

A reusable Python project template with pre-commit hooks, linting, type
checking, secrets detection, conventional commits, CalVer versioning, and
auto-generated changelogs.

## What's included

| Concern | Tool | Config |
|---|---|---|
| Code formatting | black + isort | `pyproject.toml` |
| Linting | flake8 + flake8-bugbear | `.flake8` |
| Type checking | mypy | `pyproject.toml` |
| Secrets detection | detect-secrets | `.secrets.baseline` |
| Git hook enforcement | pre-commit | `.pre-commit-config.yaml` |
| Commit message format | commitizen | `pyproject.toml` |
| Versioning | CalVer `YYYY.MM.MICRO` | `pyproject.toml` |
| Changelog | commitizen auto-generation | `CHANGELOG.md` |

## Using this template

### 1. Create a new repo from the template

On GitHub, click **"Use this template"** > **"Create a new repository"**.
Clone your new repo locally.

### 2. Update project metadata

Edit `pyproject.toml` and set the project name, description, and initial
version for today's date:

```toml
[tool.commitizen]
version = "YYYY.MM.0"   # e.g. 2026.3.0
```

### 3. Set up the virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
```

### 4. Install pre-commit hooks

```bash
pre-commit install --hook-type commit-msg
```

### 5. Generate the secrets baseline

```bash
detect-secrets scan > .secrets.baseline
```

### 6. Create the initial git tag

Commitizen needs a tag anchoring the current version before it can compute
future bumps:

```bash
git tag v$(python -c "
import re, pathlib
m = re.search(r'^version = \"(.+?)\"', pathlib.Path('pyproject.toml').read_text(), re.M)
print(m.group(1))
")
```

Or set it manually, e.g. `git tag v2026.3.0`.

### 7. Verify everything works

```bash
pre-commit run --all-files
cz bump --dry-run
```

`pre-commit` should pass. `cz bump --dry-run` will report
`[NO_COMMITS_TO_BUMP]` until you have at least one conventional commit — that
is expected.

## Using the diagnostics package

Add the package reference from [`examples/firstbuild.yaml`](examples/firstbuild.yaml)
to an existing ESPHome device configuration. Set `mixins_ref` to the task branch
while testing and use `mixins_refresh: always` so updates are fetched promptly.
After the branch is merged and a release tag is available, pin `mixins_ref` to
that tag and set `mixins_refresh: 1d`.

The package provides heap free space, maximum heap block, minimum heap free
space, heap fragmentation, loop time, CPU frequency, device info, and reset
reason. `debug_update_interval` defaults to `60s` and can be overridden by the
device configuration.

ESPHome combines the package's `sensor:` and `text_sensor:` entries with lists
already present in the device configuration. Keep device-specific integrations
and secrets in that configuration; in particular, retain any `mqtt:` block
required by the existing bridge component. Do not put `!secret` references in
remote package files.

## Day-to-day workflow

### Committing

Commit messages must follow [Conventional Commits](https://www.conventionalcommits.org/):

```
type(scope): description
```

Valid types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`

The commitizen pre-commit hook enforces this on every commit. Examples:

```
feat(api): add channel listing endpoint
fix(auth): handle expired tokens correctly
docs(readme): update setup instructions
```

### Releasing a new version

```bash
cz bump          # bumps version in pyproject.toml, updates CHANGELOG.md, creates git tag
git push --follow-tags
```

To preview without making changes:

```bash
cz bump --dry-run
```

To regenerate the changelog without bumping the version:

```bash
cz changelog
```

## Code style

- Follow PEP 8; enforced by `flake8` and `black`
- Never hardcode secrets or credentials — use environment variables or a
  `.env` file (already gitignored)
- Store sensitive config in environment variables, not in source files
