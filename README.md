# sltai_rl

## Installation

Make sure `wildfire-env` is cloned next to this repo:

```text
wildfire/
├── wildfire-env/
└── sltai_rl/
```

Then install dependencies and `firecastrl-env`:

```bash
cd sltai_rl
uv sync
uv pip install -e ../wildfire-env
```

> Run `uv sync` **before** `uv pip install -e ../wildfire-env` (otherwise `uv sync` will uninstall `firecastrl-env`).
> If you re-run `uv sync` later to update dependencies, use `uv sync --inexact` or re-run `uv pip install -e ../wildfire-env`.
