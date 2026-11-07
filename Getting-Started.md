## Install

<!-- snippets: skip (installs the plugin into Claude Code; not run in the verification, and voicewright is not installed on the machine that ran it) -->
```sh
claude plugin marketplace add m4bwav/voicewright
claude plugin install voicewright@voicewright
```

These two lines come from the README and were **not tested** for this wiki. Then ask for a voice in plain words, for example "design three voices for my colony sim".

## What each feature needs

| feature | needs |
|---|---|
| bible and level checks | Python 3.9 or later |
| pitch and spectrum | numpy |
| identity checks (`cast`, `library`, `line`) | numpy, onnxruntime, and a 27 MB speaker model from `vw.py setup` (WeSpeaker CAM++, CC BY 4.0) |
| `finish`, `review` | ffmpeg |
| generating audio | an engine of your choice; batch runners are included for VoxCPM2, Qwen3-TTS, Chatterbox, IndexTTS-2.5 and Ming-3.0 tiny |

## A first bible by hand

The skill does this for you. By hand, `vw.py` is `skills/voicewright/scripts/vw.py` in the plugin.

```sh
vw.py init voices.json
```

```text
wrote voices.json
```

Describe a voice in a JSON file. Field by field in [The voice bible](The-Voice-Bible).

```json
{"id": "keeper", "character": "keeper", "version": 1, "sheet": {"pitch": "low", "pace": "slow bursts"},
 "refs": [{"file": "voices/keeper.wav", "text": "A fixed test line.", "emotion": "neutral", "source": "designed"}],
 "engine": {"name": "voxcpm2", "model": "VoxCPM2", "model_version": "abc123", "seed": 4100},
 "rights": {"kind": "designed", "licence": "see the engine"}}
```

Add it, which records a hash of each reference, then ask whether it can be rebuilt:

```sh
vw.py add voices.json keeper.json
```

```text
added keeper; 0 errors, 0 warnings
```

```sh
vw.py validate voices.json
```

```text
1 voices, 0 errors, 0 warnings
```

Next: [Commands](Commands).
