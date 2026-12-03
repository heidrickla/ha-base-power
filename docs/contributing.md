# Contributing

Issues and pull requests are welcome on GitHub.

## Checks

| Check | Command |
|---|---|
| Parsing layer, in an environment with no Home Assistant installed | `python -m pytest tests -q` |
| Home Assistant layer, Python 3.14 with `pytest-homeassistant-custom-component` 0.13.365 | `python -m pytest tests -q --cov=custom_components/base_power --cov-fail-under=95` |
| Types, all modules | `python -m mypy --config-file mypy-full.ini custom_components/base_power` |
| Lint and format | `python -m ruff check .` and `python -m ruff format --check .` |
| Offline Home Assistant and HACS rules | `python tools/validate_local.py` |

`api.py` and `clerk.py` import neither Home Assistant nor a third-party runtime package; the parsing-layer run catches an import that breaks that.

## Commits

Commit messages follow Conventional Commits: `type(scope): description`, with the type one of feat, fix, refactor, perf, style, test, docs, build, ops or chore, and the description in the imperative, lowercase, without a final period.

## Pull requests

- Add or update tests with the change.
- Add an entry to `CHANGELOG.md` for anything a user of the integration would notice.
- Keep the README current with the change.
- Do not commit Base's application or anything derived straight from it; the repository holds the recovered contract in `proto/` and `docs/`.
