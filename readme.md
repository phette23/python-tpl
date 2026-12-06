# Phette23's Python Template

I write many small CLI tools & perform the same handful of setup steps for every project. This template automates those.

A [Copier](https://copier.readthedocs.io/) template for Python projects. Includes:

- `uv` project with `src/` layout & typical dependencies (`ruff` linting with extended rulesets, `click` for CLI, `pytest` for tests)
- `dependabot` monthly updates with a week-long cooldown period
- `mise` with .env file autoloaded
- `example.env` with `.env` gitignored

A design goal is to do a little work as possible, so there are very few setup prompts & my username & email are baked in. If you want to use this template, you'd do better to copy it, edit the files or extend the questions in [`copier.yml`](copier.yml), & use your own version.

## To Do or Not To Do

I haven't decided if these are worthwhile:

- CI unit tests with GitHub Actions
- Python version prompt. For now, it's hard-coded to ">=3.12" in pyproject.toml & "3.15" in mise.toml.

## Setup

```sh
uv tool install copier # Or use homebrew:
brew install copier
```

## Usage

```sh
copier copy --trust gh:phette23/python-tpl project_name
# answer the prompt question(s)
```

## License

[The Unlicense](https://unlicense.org/). Copyright-free and as is.
