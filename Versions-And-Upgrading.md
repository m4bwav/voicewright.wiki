voicewright is not on a package registry: install from the repository. The bible stays at schema 1 in every version, so no upgrade needs a bible change. Old cinewright files go through `vw.py migrate`.

| version | date | what changed |
|---|---|---|
| 0.1.4 | 2026-11-06 | Direction, say-writing, timing, retry notes and a first test by fault, from two books; untested on current engines. |
| 0.1.3 | 2026-11-06 | Runners for IndexTTS-2.5 and Ming-3.0 tiny. VoxCPM2 stays first after a five-engine listen. |
| 0.1.2 | 2026-11-06 | `vw.py --version` tells the truth (it printed 0.1.0 in 0.1.1). VIPBench and Hume notes. Evals in a shape `worth --ab` can grade. |
| 0.1.1 | 2026-11-05 | VoxCPM2 confirmed first for cloning after a pilot listen. Denoise note. |
| 0.1.0 | 2026-11-05 | First release. Design step renders traits and briefs. A low score on a generated line means listen. |

The full list: [changelog](https://github.com/m4bwav/voicewright/blob/main/skills/voicewright/CHANGELOG.md).
