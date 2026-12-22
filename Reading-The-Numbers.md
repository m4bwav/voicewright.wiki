Every number is a heuristic. Speaker scores measure sameness, never quality, and a score cannot prove a voice is good or free of stereotype. The full table is [thresholds.md](https://github.com/m4bwav/voicewright/blob/main/skills/voicewright/references/thresholds.md).

## Identity scores

The score is the cosine between two clips in the CAM++ speaker model. It was measured on all 1,089 clips of Mini LibriSpeech dev-clean-2: 26 real speakers, clean read speech.

| | at 0.45 | at 0.55 |
|---|---|---|
| two clips of one speaker | 0.5% score lower | 2.7% score lower |
| clips of two speakers | 1.1% score as high | 0.1% score as high |

Versions before 0.9.0 said that no two clips of one speaker fall under 0.55. That came from four clips a speaker and was too kind.

Short lines score low by themselves. The right speaker falls under 0.55 in 15% of lines under 2 seconds, and in 0.5% or less of lines over 4 seconds.

## Which voice is nearest

A speaker model is good at saying which of a few voices is nearest, and poor at saying yes or no at a limit. In the [SpeakerSleuth](https://arxiv.org/abs/2601.04029) benchmark such models picked the right one of three clips in 83 to 99% of cases. At a fixed limit they told consistent from inconsistent dialogues in 52 to 65%.

So `line` asks for the nearest voice first and keeps a low limit for voices that are not in the bible. On the clips above, with four voices in the bible:

| | limit only (to 0.8.0) | nearest voice first |
|---|---|---|
| good lines flagged | 2.7% | 0.5% |
| lines of another cast voice missed | 0.1% | under 0.01% |
| lines of a voice outside the bible missed | 0.1% | 1% |
| good batches of 10 lines that fail | 47% | 4% |

The more of your cast the bible holds, the better this works. A bible with one voice keeps the limit of 0.55.

## Generated voices

Between lines of one generated voice the median was 0.736 and 11% scored under 0.55 (three engines, 66 short clips, one measurement). In one test, a line at 0.350 was heard as the same person. So DRIFT on a generated line means listen.

## Why an ear still decides

VIPBench (Tang and Groh, [arXiv 2611.05638](https://arxiv.org/abs/2611.05638)) collected 124,876 same-or-different judgments from 1,290 listeners. They said "different" to 41% of real-against-clone pairs of one speaker, and also to 31% of real-against-real ones. So one listener saying "not the same" is weak evidence alone: ask more than once.

## Clip faults

Clipping is arithmetic. The -60 dB noise warning is the ACX limit. The -40 dB noise failure, phrase level jump, tail, sibilance and flat read marks are starter values, uncalibrated. The steady-tone check runs only on 30 s or more, since it falsely flagged nearly every short take.

Nothing validated detects metallic sound. `flatness_4_8k`, `hf_cutoff_hz` and `formants_hz` are for comparing takes and have no pass mark.

## Words

The limits of 15% word errors in `words` and 5% in `takes` are starter values. They depend on the recogniser, so compare takes within one. One wrong word in a line of four is already 25%. A wrong number, a lost "not" or a missing listed name counts whatever the percentage.

Measure a dry line, never a mix.
