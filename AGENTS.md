# media-extract-skill

Agent skill for media metadata, captions, local transcription, and still frames. `SKILL.md` is the skill entry point.

## Layout

- `SKILL.md`: skill definition. `references/`: material the skill loads on demand.
- `scripts/`: helpers plus `documentation.py` docs checker. `tests/`: pytest suites.

## Verify

Matches CI (`.github/workflows/ci.yml`):

- `pip install pytest`
- `python -m compileall scripts tests`
- `python scripts/documentation.py --check`
- `python -m pytest tests/ -q`
