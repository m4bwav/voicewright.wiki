The output on this page comes from `vw.py` run on synthetic buzz, not speech. It shows the format and says nothing about a voice.

Exit codes: 0 fine, 1 a check found something, 2 a usage or file error, 3 a missing identity dependency.

| command | question it answers |
|---|---|
| [`measure`](#measure) | Is this clip clean: level, noise, clipping, tail, flat read? |
| [`cast`](#cast) | Are two voices of the cast too close? |
| [`library`](#library) | Is this new voice one we already have, or an engine preset? |
| [`line`](#line) | Is this line still nearest to its own voice? |
| [`say`](#say) | How should the engine read `O(n)` or `26x`? |
| [`words`](#words) | Did the take say what the script says? |
| [`takes`](#takes) | Which takes of a line are worth a listen? |
| [`splice`](#splice) | Can one phrase be replaced in a good take? |
| [`finish`](#finish) | Trim and level for a destination |
| [`review`](#review) | One clip to listen to |

## Bible commands

`init`, `add`, `validate`: see [Getting started](Getting-Started).

`card` prints one voice:

```sh
vw.py card voices.json keeper
```

`migrate` upgrades a cinewright `voices.json` in place; `--dry-run` shows the changes without writing. No example ran for it, so its output is not shown.

## measure

```sh
vw.py measure voices/keeper.wav voices/noisy.wav
```

```text
voices/keeper.wav  duration_s=4.0 rate=16000 peak_db=-6.9 clipped_samples=0 rms_db=-17.0 noise_floor_db=-180.0 speech_s=3.2 speech_rms_db=-16.1 tail_s=0.2 head_s=0.0 max_phrase_jump_db=0.9 sibilance_db=-82.6 hf_cutoff_hz=2718 flatness_4_8k=0.953 f0_median_hz=229.9 f0_range_st=15.5 voiced_share=0.82 formants_hz=[478, 1147, 2386]
voices/noisy.wav  duration_s=4.0 rate=16000 peak_db=-6.6 clipped_samples=0 rms_db=-15.6 noise_floor_db=-18.5 speech_s=4.0 speech_rms_db=-15.6 tail_s=0.0 head_s=0.0 max_phrase_jump_db=0.0 sibilance_db=-10.6 hf_cutoff_hz=8000 flatness_4_8k=0.976 f0_median_hz=191.8 f0_range_st=23.7 voiced_share=1.0 formants_hz=[553, 1518, 2608]
  FAIL noise floor -18.5 dB (want -60.0 or lower)
```

`--json` prints the same as JSON. `formants_hz`, `flatness_4_8k` and `hf_cutoff_hz` are for comparing takes and have no pass mark. A clip with no speech in it (silence, a constant offset, low hiss) fails.

## cast

Every pair in a bible, or in loose clips with `--clips`:

```sh
vw.py cast voices.json
```

```text
FAIL 0.760 keeper / captain
closest 0.760 (keeper / captain), mean 0.407, 3 pairs, 1 too close
```

FAIL starts at 0.55. Between 0.45 and 0.55 it prints `warn`, which means listen and does not change the exit code.

## library

A new voice against other bibles and stock folders. `--top` limits the list. Check one clip at a time: several clips are averaged into one voice first.

```sh
vw.py library voices/noisy.wav --against voices.json
```

```text
ok   0.207 voices.json:keeper
ok   0.176 voices.json:captain
ok   0.103 voices.json:maid
3 compared, 0 too close (fail at 0.55)
```

## line

New lines of one voice. Each line is compared with every voice of the bible:

```sh
vw.py line voices.json keeper lines/keeper_01_t1.wav lines/keeper_02_t1.wav
```

```text
ok 0.818 f0 +12.3 st LISTEN:PITCH lines/keeper_01_t1.wav
DRIFT 0.287 nearer to maid (0.953) f0 -1.1 st lines/keeper_02_t1.wav
2 lines, mean 0.553, bar 0.450, 1 drift, compared with 1 other voice(s)
not compared: captain (too close to keeper, run `vw.py cast`)
```

- `DRIFT ... nearer to maid`: the line sounds more like another voice of the cast.
- `DRIFT` alone: under 0.45, or under 0.55 when there is no other voice to compare.
- `LISTEN:LOW`: it passes, but it is under 0.55 or low for its batch.
- `LISTEN:PITCH`, `LISTEN:SLOW`, `LISTEN:FAST`: far from the reference's pitch, or an unusual pace. Pace needs `text` in a `.json` beside the clip.
- `not compared`: a voice too close to this one, or one without a reference clip.

`LISTEN` marks never change the exit code. What the numbers mean: [Reading the numbers](Reading-The-Numbers).

## say

Turns notation into words for the engine's `say` field:

```sh
vw.py say "The sort is O(n log n), about 26x faster at 5 kg."
```

```text
The sort is O of n log n, about 26 times faster at 5 kilograms.
```

On a line list (`.json`), `--check` only reports, and without it every empty `say` is filled:

```sh
vw.py say --lines lines.json --check
```

```text
02: still reads badly: O(n log n) 26x
2 lines, 1 with notation left
```

```sh
vw.py say --lines lines.json
```

```text
2 lines, 0 with notation left
```

A ratio like 1:10 becomes "1 to 10". A clock time ("at 1:10", "1:10 pm") stays as written.

## words

Compares a transcript with the script. The transcripts come from any speech recogniser as `transcripts.json` (clip name to text), or `--transcribe` runs faster-whisper if it is installed.

```sh
vw.py words lines/keeper_01_t1.wav lines/keeper_01_t2.wav --text lines.json --asr transcripts.json --lang en
```

```text
PASS lines/keeper_01_t1.wav  wer 0.000 sub 0 del 0 ins 0 s/word 0.44  cps 12.5
CHECK lines/keeper_01_t2.wav  wer 0.111 sub 1 del 0 ins 0 critical (script>heard): twelve 1>0, twenty 0>1 s/word 0.44  cps 12.5
```

- CHECK: over 15% word errors, or a wrong number, negation or listed name. One such word changes what the line says, so it counts even under 15%.
- WRONGLANG: the recogniser hears another language than `--lang`. Exits 1.
- UNSCORED: under 1 second, or the recogniser was unsure. No verdict.
- NO-LINE: no id in the script fits the clip's name. Exits 1.

Name clips `<voice>_<id>_t<take>.wav`; the line is found by that id. The script is a `.json`, `.csv` or `.tsv` list with `id` and `text`, or a plain text file with one line per clip. A list may hold `critical` terms per line, and `--critical` adds some for every line.

`--model cohere-nano` (CPU) and `--model cohere` (GPU) are more accurate than the default and need torch and transformers. They report no language and no confidence, so WRONGLANG and part of UNSCORED need the default. Neither was run for this page.

## takes

Drops takes with a hard fault, then ranks the rest by how close they are to the voice:

```sh
vw.py takes voices.json keeper lines/keeper_01_t1.wav lines/keeper_01_t2.wav --text lines.json --asr transcripts.json
```

```text
line 01: 2 takes, keep lines/keeper_01_t1.wav
  KEEP lines/keeper_01_t1.wav 4.00 s sim 0.818
  DROP lines/keeper_01_t2.wav 4.00 s wer 0.111 over 0.05; critical words (script>heard): twelve 1>0, twenty 0>1
ranked, not judged: listen to the kept takes before picking (`vw.py review --takes`)
```

It ranks and does not judge: listen before you pick. `--keep` sets how many stay (2 by default), `--target-s` or `--targets` gives a length to fit, and `--json` writes a file that `review --takes` reads.

## splice

Replaces a span of a take with a regenerated phrase in the same voice. Both cuts move to a quiet spot:

```sh
vw.py splice lines/keeper_01_t2.wav lines/keeper_01_t1.wav --at 1.0-1.8 --patch-at 1.0-1.8 --out fixed.wav
```

```text
fixed.wav: cut 0.995-1.805 s, patch 0.995-1.805 s, gain +0.1 dB, patch level +0.0 dB vs take, seam jumps 0.0 / 0.0 dB
ok; run `vw.py line` and `vw.py measure` on fixed.wav, then listen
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

`vw.py setup` downloads the speaker model, and `setup --asr small` loads the faster-whisper model of that name, downloading it the first time. The speaker model was already present on the machine that made this page, so neither ran in the verification.
