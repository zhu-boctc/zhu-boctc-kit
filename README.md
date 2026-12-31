# zhu-boctc-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m zhu_boctc_kit.cli --help
```

```python
from zhu_boctc_kit.core import ZhuBoctcTool

tool = ZhuBoctcTool()
print(tool)
```

## Layout

```
zhu_boctc_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 zhu-boctc
