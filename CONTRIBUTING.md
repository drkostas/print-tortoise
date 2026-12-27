# Contributing

```bash
pip install -e '.[test]'
pytest -q
```

The tests use whichever engines the machine has. Ghostscript and Apple's engine are compared only where they are present.

Every change reaches `main` through a pull request, the maintainer's own included. Nobody has to approve it, and the checks on it should be green.
