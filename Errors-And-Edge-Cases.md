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

- `measure`, `line`, `words` and `takes` exit 1 on a finding. FAIL, DRIFT and CHECK are not verdicts until heard, but do not deliver them unheard.
- A `cast` warning between 0.45 and 0.55 exits 0.
- `LISTEN:` marks in `line` never change the exit code.
- A voice of the bible whose reference file is gone is named and left out of the comparison:

```sh
vw.py line voices.json keeper lines/keeper_01_t1.wav
```

```text
ok 0.818 f0 +12.3 st LISTEN:PITCH lines/keeper_01_t1.wav
1 lines, mean 0.818, bar 0.450, 0 drift, compared with 1 other voice(s)
not compared: captain (no reference clip)
```

- `NO-LINE` in `words` means that no id in the script fits the clip's name. Before 0.9.1 such a clip was scored against the line at the same position, so a correct read could fail.
- `say --lines` rewrites a `.json` line list only. `words` and `takes` also read `.csv` and `.tsv`.
