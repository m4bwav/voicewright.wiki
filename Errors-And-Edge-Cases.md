## Messages

Each of these was printed by `vw.py` and exits with code 2.

```text
ERROR voices.json exists
```

`init` will not overwrite a bible.

```text
ERROR keeper already in the bible; edit it and raise its version
```

`add` refuses a known id.

```text
ERROR no voice nobody
```

`card` or `line` was given an id that is not in the bible.

```text
ERROR unknown destination radio; one of acx, audiobook, narration, film, game, web
```

`finish` needs one of those names.

## Messages read from the source

These were not triggered for this page.

| message | when | exit |
|---|---|---|
| `identity checks need numpy and onnxruntime: pip install numpy onnxruntime` | identity command without them | 3 |
| ``speaker model missing: run `vw.py setup` (downloads 27 MB, WeSpeaker CAM++, CC BY 4.0)`` | identity command before setup | 3 |
| `finish needs ffmpeg`, `review needs ffmpeg` | ffmpeg not on the path | 2 |

## Edge cases

- `measure` and `line` exit 1 on a finding. FAIL and DRIFT are not verdicts until heard, but do not deliver them unheard.
- A `cast` warning between 0.45 and 0.55 exits 0.
- `line` also prints `LISTEN:` warnings that never change the exit code: pitch over 4 semitones from the reference, or under 1.5 or over 4.5 words per second, using `text` from the `.json` beside the clip. These are uncalibrated.
