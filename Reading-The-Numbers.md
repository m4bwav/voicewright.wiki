Every number is a heuristic. Speaker scores measure sameness, never quality, and a score cannot prove a voice is good or free of stereotype. The full table is `skills/voicewright/references/thresholds.md`.

## Identity scores

CAM++ cosine, calibrated on Mini LibriSpeech: 26 real speakers, clean read speech.

| setting | value | meaning |
|---|---|---|
| `cast_fail`, `library_fail` | 0.55 | no same-speaker pair fell below it; 0.06% of different-speaker pairs reached it |
| `cast_warn` | 0.45 | 1.4% of different-speaker pairs reach it; listen |
| `line_floor` | 0.55 | with 5 or more lines, the bar rises to the batch's mean minus 2 SD |

On generated voices (three engines, 66 short clips, one measurement) `cast_fail` held, and `line_floor` over-flagged by engine: 0% of same-voice pairs under it for Chatterbox, 21% and 38% for VoxCPM2. So compare a generated line within its engine and listen. In one test, a Qwen3 line at 0.350 was heard as the same person.

## Why an ear still decides

VIPBench (Tang and Groh, [arXiv 2611.05638](https://arxiv.org/abs/2611.05638)) collected 124,876 same-or-different judgments from 1,290 listeners. They said "different" to 41% of real-against-clone same-speaker responses, and also to 31% of real-against-real ones. So one listener saying "not the same" is weak evidence alone: ask more than once. No model it tested matched listeners fully, and CAM++ was not among them.

## Clip faults

Clipping is arithmetic. The -60 dB noise warning is the ACX limit. The -40 dB noise failure, phrase level jump, tail, sibilance and flat read marks are starter values, uncalibrated. The steady-tone check runs only on 30 s or more, since it falsely flagged nearly every short take.

Nothing validated detects metallic sound. `flatness_4_8k` and `hf_cutoff_hz` are for comparing takes and have no pass mark; in one blind test the widest `hf_cutoff_hz` matched the listener's pick 2 times in 4.

Measure a dry line, never a mix.
