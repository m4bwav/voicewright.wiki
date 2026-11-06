`voices.json`, schema 1, in a project root or `bibles/`. It is the contract between plugins: cinewright and musicwright read this file, and no plugin imports another.

<!-- snippets: skip (schema example copied from references/bible.md in the plugin) -->
```json
{"schema": 1, "voices": [{
  "id": "keeper", "character": "keeper", "version": 1,
  "sheet": {"age": "elderly", "pitch": "low", "resonance": "chest", "texture": "slightly breathy", "pace": "slow bursts", "pitch_movement": "narrow", "attitude": "dry, patient"},
  "refs": [{"file": "voices/keeper/neutral.wav", "text": "exact words", "emotion": "neutral", "source": "designed", "sha256": "written by VW add"}],
  "engine": {"name": "qwen3-tts", "model": "Qwen/Qwen3-TTS-12Hz-1.7B-Base", "model_version": "hub commit", "seed": 4100, "settings": {}, "design_prompt": "the traits prompt"},
  "pronunciation": {"Tharsis": "THAR-sis"},
  "rights": {"kind": "designed", "licence": "Apache-2.0 engine", "consent": null, "provenance": "designed from text, no real reference"},
  "used_by": ["project-name"]
}]}
```

## Rules

- `rights.kind` is `designed`, `real-person`, `library` or `self`. `real-person` needs `consent`: who, date, uses, and where the signed copy is.
- To change a voice, raise `version` and keep the old clips. `add` refuses an id already in the bible.
- Never edit a reference in place. The hash catches it:

```sh
vw.py validate voices.json
```

```text
ERROR keeper: reference voices/keeper.wav changed (sha256 differs)
1 voices, 1 errors, 0 warnings
```

- A voice with no engine, model version, seed or reference is not locked. A model update is a recast: re-test against the locked clips.
- Pin the model revision and record device and dtype. A CPU and a GPU render can differ, so check with `vw.py line`.

## Stock presets

An engine preset goes in with `rights.kind` `library`, the engine and preset name, and empty `refs`. It is a voice other projects also use, and it is not locked until a reference clip is rendered.
