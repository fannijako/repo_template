# test/ conventions

- The directory is `test/` (singular) — `pyproject.toml` sets `testpaths = ["test"]`. Don't create `tests/`.
- Files are `test_*.py` with plain pytest functions, Arrange-Act-Assert structure.
- Every `make test` run reports coverage of `src/` (`--cov=src --cov-report=term-missing`); a new module without tests shows up immediately.
- `test_fake.py` only keeps CI green while the project has no real code — delete it when the first real test lands.
- No network in unit tests. For integration tests, prefer real engines or local emulators over mocking the client library.
