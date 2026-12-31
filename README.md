# mollygibbsvnts-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m mollygibbsvnts_kit.cli --help
```

```python
from mollygibbsvnts_kit.core import MollygibbsvntsTool

tool = MollygibbsvntsTool()
print(tool)
```

## Layout

```
mollygibbsvnts_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 mollygibbsvnts
