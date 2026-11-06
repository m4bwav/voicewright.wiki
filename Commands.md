Output here comes from `vw.py` run on synthetic buzz, not speech, so the scores show the format and say nothing about a voice. That is also why `measure` fails the noise floor on both clips: the buzz never goes quiet.

Exit codes: 0 fine, 1 a check found something, 2 a usage or file error, 3 a missing identity dependency.

## Bible commands

`init`, `add`, `validate`: see [Getting started](Getting-Started).

`card` prints one voice:

```sh
vw.py card voices.json keeper
```

`migrate` upgrades a cinewright `voices.json` in place; `--dry-run` shows the changes without writing. Its output is **not shown here**, as no example ran for this page.

## measure

```sh
vw.py measure voices/keeper.wav voices/noisy.wav
```

```text
voices/keeper.wav  duration_s=4.0 rate=16000 peak_db=-6.9 clipped_samples=0 rms_db=-16.0 noise_floor_db=-19.3 speech_rms_db=-16.0 tail_s=0.0 head_s=0.0 max_phrase_jump_db=0.0 sibilance_db=-83.7 hf_cutoff_hz=2609 flatness_4_8k=0.97 f0_median_hz=229.2 f0_range_st=18.2 voiced_share=1.0
  FAIL noise floor -19.3 dB (want -60.0 or lower)
voices/noisy.wav  duration_s=4.0 rate=16000 peak_db=-6.6 clipped_samples=0 rms_db=-15.6 noise_floor_db=-18.5 speech_rms_db=-15.6 tail_s=0.0 head_s=0.0 max_phrase_jump_db=0.0 sibilance_db=-10.6 hf_cutoff_hz=8000 flatness_4_8k=0.976 f0_median_hz=191.8 f0_range_st=23.7 voiced_share=1.0
  FAIL noise floor -18.5 dB (want -60.0 or lower)
```

`--json` prints the same as JSON.

## cast

Every pair in a bible, or in loose clips with `--clips`:

```sh
vw.py cast --clips voices/keeper.wav voices/maid.wav
```

```text
warn 0.527 keeper / maid
closest 0.527 (keeper / maid), mean 0.527, 1 pairs, 0 too close
```

A warning does not change the exit code: it means listen.

## library

A new voice against other bibles and stock folders. `--top` limits the list.

```sh
vw.py library voices/maid.wav --against voices.json
```

```text
ok   0.527 voices.json:keeper
1 compared, 0 too close (fail at 0.55)
```

## line

New lines against a voice's references:

```sh
vw.py line voices.json keeper voices/keeper.wav voices/maid.wav
```

```text
ok 1.000 f0 +0.0 st voices/keeper.wav
DRIFT 0.527 f0 -0.6 st voices/maid.wav
2 lines, mean 0.764, bar 0.550, 1 drift
```

## finish

Trim and level for `acx`, `audiobook`, `narration`, `film`, `game` or `web`. `--short` is in the command's help; no example ran for it.

```sh
vw.py finish voices/keeper.wav keeper_game.wav --dest game
```

```text
keeper_game.wav: game (-24 console, -18 mobile apply to the mix; lines stay consistent with each other)
```

## review

Joins a batch into one clip to listen to, with a timing file beside it:

```sh
vw.py review voices/keeper.wav voices/maid.wav --out review.wav
```

```text
review.wav: 2 clips, 9.4 s; timing in review.wav.txt
```

## setup

`vw.py setup` downloads the speaker model. It was already present on the machine that made this page, so it did not run in the verification.
