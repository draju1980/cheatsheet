# Python packages

[Back to Build tools](README.md)

## Virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt    # python -m pip always uses the active Python
deactivate
```

## Daily commands

| Command | Use |
|---|---|
| `python -m pip list --outdated` | List newer versions |
| `python -m pip show PACKAGE` | Version, location, what needs it |
| `python -m pip check` | Find packages that do not fit together |
| `pipdeptree` | Show the dependency tree |
| `pipdeptree -r -p PACKAGE` | Show who uses a package |
| `python -m pip download -r requirements.txt -d wheels/` | Save packages for an offline install |
| `pip-audit -r requirements.txt` | Check for known vulnerabilities |

## Pin everything, with hashes

`requests` or `requests>=2` in `requirements.txt` gives a different build every week. Keep two files:

| File | Written by | Holds |
|---|---|---|
| `requirements.in` | you | the few packages you use directly |
| `requirements.txt` | `pip-compile` | the whole tree with `==` and hashes |

```bash
python -m pip install pip-tools
pip-compile --generate-hashes requirements.in                    # create requirements.txt
pip-compile --generate-hashes --upgrade-package requests requirements.in   # update one package
python -m pip install --require-hashes -r requirements.txt       # CI: refuse any changed file
```

`pip freeze` also pins versions, but it lists everything in the environment and does not show what you chose.

## Poetry and uv

| Job | Poetry | uv |
|---|---|---|
| Add a package | `poetry add requests` | `uv add requests` |
| Add a dev package | `poetry add --group dev pytest` | `uv add --dev pytest` |
| Install from the lock file | `poetry sync` | `uv sync --locked` |
| Runtime packages only | `poetry sync --only main` | `uv sync --locked --no-dev` |
| Check the lock file is current | `poetry check --lock` | `uv lock --check` |
| Run a command | `poetry run pytest` | `uv run pytest` |

Commit `poetry.lock` or `uv.lock`.

## Build a package

```bash
python -m pip install build twine
python -m build                       # creates dist/*.whl and dist/*.tar.gz
twine check dist/*
twine upload --repository-url https://nexus.example.com/repository/pypi-hosted/ dist/*
```

| Format | Is |
|---|---|
| Wheel (`.whl`) | Ready to install. Fast, needs no compiler |
| Source (`.tar.gz`) | Built on your machine. Can run code during install and may need a compiler |

`--only-binary :all:` refuses source packages. This is faster and safer.

## Use Nexus

```bash
export PIP_INDEX_URL="https://nexus.example.com/repository/pypi-group/simple"
```

Avoid `--extra-index-url` for private packages. pip looks in **both** places and takes the highest version, so a public package with the same name can win. Use one group repository as the only index.

## In a container

```dockerfile
FROM python:3.14-slim AS build
WORKDIR /app
RUN python -m venv /venv
COPY requirements.txt .
RUN /venv/bin/pip install --no-cache-dir --require-hashes -r requirements.txt

FROM python:3.14-slim
RUN useradd --uid 10001 --no-create-home app
COPY --from=build /venv /venv
WORKDIR /app
COPY . .
USER 10001
CMD ["/venv/bin/gunicorn", "--bind", "0.0.0.0:8000", "app:app"]
```

Do not run the Flask or Django development server in production. Use `gunicorn` (WSGI) or `uvicorn` (ASGI, such as FastAPI).

## Problem to fix

| Message | Cause | Fix |
|---|---|---|
| `ModuleNotFoundError` | Not installed, or another Python is running | `python -c "import sys; print(sys.executable)"` |
| `ModuleNotFoundError: yaml` after installing `yaml` | Install name and import name differ | Install `PyYAML` |
| `error: externally-managed-environment` | You are using the system Python | Create a virtual environment |
| `gcc: command not found`, `pg_config not found` | A source package needs a compiler | Use the wheel (`psycopg[binary]`), or compile in a build stage |
| No matching wheel on Alpine | Alpine uses musl, not glibc | Use a `-slim` image |
| `THESE PACKAGES DO NOT MATCH THE HASHES` | The file changed | **Stop.** Find out why before you update the hash |
| `ResolutionImpossible` | Two packages need different versions | Relax your pin, or upgrade the parent |
