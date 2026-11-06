## Layout

| path | holds |
|---|---|
| `skills/voicewright/SKILL.md` | the workflow |
| `skills/voicewright/references/` | engines, design, bible, generate, thresholds, finish, rights |
| `skills/voicewright/scripts/vw.py` | the command line |
| `skills/voicewright/scripts/engines/` | batch runners |
| `tests/` | offline unit tests |
| `evals/` | agent evals |

## Tests

<!-- snippets: skip (the repository's own commands, run as written while making this page) -->
```sh
python -m pytest -q tests
```

## Evals

`evals/build_cases.py` writes the action cases. `evals/run_local.py` runs the suite through `claude -p`, and `evals/build_fixtures.py` lays out fixtures for `evergreen.py worth --ab`. Both need `VW_EVAL_AUDIO`, a folder of invented-voice clips that is not in the repository until cleared, so these do not run from a fresh clone. See `skills/voicewright/TESTS.md`.

## Rules

Thresholds change only with a calibration note. Samples published with the plugin must be voices with clear rights.
