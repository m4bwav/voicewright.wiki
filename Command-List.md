<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `vw.py` 0.9.3, printed from the tool's own help.

| command | what it does |
|---|---|
| [`setup`](#setup) | download the speaker model |
| [`init`](#init) | new bible |
| [`add`](#add) | add a voice from a JSON file, hashing its references |
| [`validate`](#validate) | can every voice be rebuilt from disk |
| [`migrate`](#migrate) | upgrade a cinewright voices.json in place |
| [`card`](#card) | print one voice |
| [`measure`](#measure) | level, noise, clipping, jumps, tail, sibilance, tones, pitch |
| [`cast`](#cast) | every pair in a cast |
| [`library`](#library) | a new voice against other bibles and stock folders |
| [`line`](#line) | new lines against a voice's references |
| [`finish`](#finish) | trim and level for a destination |
| [`say`](#say) | spoken form of notation (O(n), 8:1, 5 kg, 26x, v2.1) for the say field |
| [`words`](#words) | WER or CER of ASR transcripts against the script, and pace |
| [`takes`](#takes) | gate and rank takes of each line, keep the best for a listen |
| [`splice`](#splice) | patch a span of a take with a regenerated phrase |
| [`review`](#review) | join a batch into one review clip |

## setup

Download the speaker model

<details><summary>Usage and options</summary>

```text
usage: vw.py setup [-h] [--asr [ASR]]

options:
  -h, --help   show this help message and exit
  --asr [ASR]  also fetch a faster-whisper model (default small)
```

</details>

## init

New bible

<details><summary>Usage and options</summary>

```text
usage: vw.py init [-h] path

positional arguments:
  path

options:
  -h, --help  show this help message and exit
```

</details>

## add

Add a voice from a JSON file, hashing its references

<details><summary>Usage and options</summary>

```text
usage: vw.py add [-h] bible voice_json

positional arguments:
  bible
  voice_json

options:
  -h, --help  show this help message and exit
```

</details>

## validate

Can every voice be rebuilt from disk

<details><summary>Usage and options</summary>

```text
usage: vw.py validate [-h] bible

positional arguments:
  bible

options:
  -h, --help  show this help message and exit
```

</details>

## migrate

Upgrade a cinewright voices.json in place

<details><summary>Usage and options</summary>

```text
usage: vw.py migrate [-h] [--dry-run] bible

positional arguments:
  bible

options:
  -h, --help  show this help message and exit
  --dry-run
```

</details>

## card

Print one voice

<details><summary>Usage and options</summary>

```text
usage: vw.py card [-h] bible voice

positional arguments:
  bible
  voice

options:
  -h, --help  show this help message and exit
```

</details>

## measure

Level, noise, clipping, jumps, tail, sibilance, tones, pitch

<details><summary>Usage and options</summary>

```text
usage: vw.py measure [-h] [--json] files [files ...]

positional arguments:
  files

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## cast

Every pair in a cast

<details><summary>Usage and options</summary>

```text
usage: vw.py cast [-h] [--clips CLIPS [CLIPS ...]] [bible]

positional arguments:
  bible

options:
  -h, --help            show this help message and exit
  --clips CLIPS [CLIPS ...]
```

</details>

## library

A new voice against other bibles and stock folders

<details><summary>Usage and options</summary>

```text
usage: vw.py library [-h] --against AGAINST [AGAINST ...] [--top TOP] clip [clip ...]

positional arguments:
  clip

options:
  -h, --help            show this help message and exit
  --against AGAINST [AGAINST ...]
  --top TOP
```

</details>

## line

New lines against a voice's references

<details><summary>Usage and options</summary>

```text
usage: vw.py line [-h] bible voice lines [lines ...]

positional arguments:
  bible
  voice
  lines

options:
  -h, --help  show this help message and exit
```

</details>

## finish

Trim and level for a destination

<details><summary>Usage and options</summary>

```text
usage: vw.py finish [-h] --dest DEST [--short] input out

positional arguments:
  input
  out

options:
  -h, --help   show this help message and exit
  --dest DEST
  --short      for clips under about 3 s
```

</details>

## say

Spoken form of notation (O(n), 8:1, 5 kg, 26x, v2.1) for the say field

<details><summary>Usage and options</summary>

```text
usage: vw.py say [-h] [--lines LINES] [--force] [--check] [text ...]

positional arguments:
  text

options:
  -h, --help     show this help message and exit
  --lines LINES  line list JSON: fill each missing `say` from `text`
  --force        with --lines, rewrite `say` even where set
  --check        only report notation left; exit 1 if any
```

</details>

## words

WER or CER of ASR transcripts against the script, and pace

<details><summary>Usage and options</summary>

```text
usage: vw.py words [-h] --text TEXT [TEXT ...] [--asr ASR] [--max MAX] [--cer] [--transcribe]
                   [--model MODEL] [--lang LANG] [--critical TERM [TERM ...]] [--no-critical]
                   [--json]
                   clips [clips ...]

positional arguments:
  clips

options:
  -h, --help            show this help message and exit
  --text TEXT [TEXT ...]
                        lines, a text file, or a line list (.json, .csv, .tsv)
  --asr ASR             transcripts.json: clip name -> transcript
  --max MAX             error cap for PASS (default wer_warn 0.15, starter value)
  --cer                 characters instead of words (automatic for CJK text)
  --transcribe          transcribe with faster-whisper or --model cohere-nano or cohere (optional
                        dependencies)
  --model MODEL         faster-whisper model: tiny, base, small, ...; cohere-nano (Cohere
                        Transcribe 2 Nano, CPU, 14 languages); or cohere (the 2.1B model, GPU)
  --lang LANG           expected language code, e.g. en; another detected language is WRONGLANG
  --critical TERM [TERM ...]
                        names or terms that must be heard as often as written, in every line (per
                        line: a `critical` list in the line list)
  --no-critical         WER only: a wrong number, negation or listed term under the cap stays PASS
  --json
```

</details>

## takes

Gate and rank takes of each line, keep the best for a listen

<details><summary>Usage and options</summary>

```text
usage: vw.py takes [-h] [--text TEXT [TEXT ...]] [--asr ASR] [--max MAX] [--band BAND]
                   [--no-critical] [--target-s TARGET_S] [--targets TARGETS] [--tol TOL]
                   [--keep KEEP] [--no-sim] [--json]
                   bible voice takes [takes ...]

positional arguments:
  bible
  voice
  takes

options:
  -h, --help            show this help message and exit
  --text TEXT [TEXT ...]
                        lines, a text file, or a line list (.json, .csv, .tsv)
  --asr ASR
  --max MAX
  --band BAND           pace band around the median without transcripts
  --no-critical         do not drop a take for a wrong number, negation or listed term
  --target-s TARGET_S   target length in seconds for every line
  --targets TARGETS     line list with id and target_s
  --tol TOL
  --keep KEEP
  --no-sim              skip speaker similarity
  --json
```

</details>

## splice

Patch a span of a take with a regenerated phrase

<details><summary>Usage and options</summary>

```text
usage: vw.py splice [-h] --at AT [--patch-at PATCH_AT] [--fade-ms FADE_MS] --out OUT take patch

positional arguments:
  take
  patch

options:
  -h, --help           show this help message and exit
  --at AT              seconds in the take, start-end
  --patch-at PATCH_AT  seconds in the patch, start-end (default: all of it)
  --fade-ms FADE_MS
  --out OUT
```

</details>

## review

Join a batch into one review clip

<details><summary>Usage and options</summary>

```text
usage: vw.py review [-h] [--takes TAKES] --out OUT [files ...]

positional arguments:
  files

options:
  -h, --help     show this help message and exit
  --takes TAKES  a `takes --json` file: add its kept takes
  --out OUT
```

</details>
