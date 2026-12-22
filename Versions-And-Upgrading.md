voicewright is not on a package registry: install from the repository. The bible stays at schema 1 in every version, so no upgrade needs a bible change. Old cinewright files go through `vw.py migrate`.

Coming from 0.8.0 or earlier, two things change for scripts that read the output:

- `vw.py line` exits 1 for a nearer voice or a score under the limit, and no longer for the lowest line of a batch. Its last line ends with "compared with N other voice(s)".
- `vw.py words` prints `NO-LINE` and exits 1 for a clip whose name fits no id in the script.

| version | date | what changed |
|---|---|---|
| 0.9.1 | 2026-12-22 | `words` and `takes` find a clip's line by its id and never by a guess. CSV and TSV line lists. |
| 0.9.0 | 2026-12-22 | `line` asks which voice is nearest before it looks at a limit. Identity numbers measured on the whole set. Engines, licences and law checked again. |
| 0.8.0 | 2026-12-21 | `words --model cohere-nano`: an accurate recogniser on the CPU. |
| 0.7.0 | 2026-12-17 | `words --model cohere`: an accurate recogniser on the GPU. |
| 0.6.0 | 2026-12-16 | Critical words: a wrong number, negation or listed name fails a take whatever the error rate. |
| 0.5.0 to 0.5.3 | 2026-12-05 to 12-12 | `say` turns notation into words. Fixes for its `--check`, ratios and unit plurals. |
| 0.4.0 | 2026-12-03 | A CPU runner for KittenTTS, for timing drafts. |
| 0.3.0 | 2026-11-28 | `words --transcribe` runs faster-whisper itself and names skipped, repeated and inserted words. |
| 0.2.0 | 2026-11-27 | New commands `words`, `takes` and `splice`. |
| 0.1.5 to 0.1.11 | 2026-11-06 to 11-20 | Direction and sheet notes from three books, `formants_hz` in `measure`, an optional VoxMel runner, the reference transcript in VoxCPM2 clones. |
| 0.1.4 | 2026-11-06 | Direction, say-writing, timing, retry notes and a first test by fault, from two books; untested on current engines. |
| 0.1.3 | 2026-11-06 | Runners for IndexTTS-2.5 and Ming-3.0 tiny. VoxCPM2 stays first after a five-engine listen. |
| 0.1.2 | 2026-11-06 | `vw.py --version` tells the truth (it printed 0.1.0 in 0.1.1). VIPBench and Hume notes. Evals in a shape `worth --ab` can grade. |
| 0.1.1 | 2026-11-05 | VoxCPM2 confirmed first for cloning after a pilot listen. Denoise note. |
| 0.1.0 | 2026-11-05 | First release. Design step renders traits and briefs. A low score on a generated line means listen. |

The full list: [changelog](https://github.com/m4bwav/voicewright/blob/main/skills/voicewright/CHANGELOG.md).
