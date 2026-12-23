voicewright is an agent skill and a small script for making original voices and keeping them: for games, films, narration and stories. It turns the usual failures of generated voices into checks and leaves the final call to a person's ear.

## Hear it

Four short lines, all AI-generated with Qwen3-TTS (Apache-2.0 code and weights): three stock preset speakers and one voice designed from a text prompt. No real person's voice and no clones. Each take passed `vw.py measure` and `vw.py words --transcribe` (WER 0) and was the best of three seeds.

**Game NPC bark**: "Halt! Nobody passes the gate after dark."
Qwen3-TTS CustomVoice, preset `ryan`, instruct "a gruff town guard, firm and loud"

https://github.com/user-attachments/assets/c7b92dec-5e83-49e1-aee4-456b4d49fa64

**Narrator**: "Long before the city rose, the river carved this valley, one patient season at a time."
Qwen3-TTS CustomVoice, preset `aiden`, instruct "a calm documentary narrator, warm and measured"

https://github.com/user-attachments/assets/3828a944-7fe6-40f5-a482-75ba3601ff8a

**Designed character**: "Ah, a customer! Mind the jars. Some of them bite."
Qwen3-TTS VoiceDesign, prompt "an elderly shopkeeper with a thin, raspy, slightly high voice, playful and mischievous"

https://github.com/user-attachments/assets/8f8d55e2-e3c7-41e4-848a-1b3483e76d17

**Emotion control**: "We made it. We actually made it!"
Qwen3-TTS CustomVoice, preset `vivian`, instruct "overjoyed and breathless, close to tears, laughing with relief"

https://github.com/user-attachments/assets/0e4f3c6e-0ea7-4abe-8ab6-49a8b5b60d2a

## What it checks

| failure | command |
|---|---|
| Ten characters collapse into a few voices | `vw.py cast` |
| Last month's narrator, or an engine preset, comes back | `vw.py library` |
| A line drifts into someone else | `vw.py line` |
| Clipping, noise, level jumps, long tails, flat reads | `vw.py measure` |
| A voice cannot be rebuilt a year later | `vw.py validate` |

The type you asked for arriving as a caricature has no command. The skill handles it: it writes a brief as acoustic traits, makes several candidates and asks you to pick by ear.

## Where to go

- [Getting started](Getting-Started): install, and a first bible.
- [Commands](Commands): every `vw.py` command with real output.
- [Command list](Command-List): every command of `vw.py` 0.9.3 with its options, from the tool's own help.
- [The voice bible](The-Voice-Bible): the `voices.json` file other tools read.
- [Reading the numbers](Reading-The-Numbers): what each score was calibrated on, and what it cannot tell you.
- [Errors and edge cases](Errors-And-Edge-Cases): messages and exit codes.
- [FAQ](FAQ): engines, consent, stock voices.
- [Works with](Works-With): the plugins it pairs with and why.
- [Versions and upgrading](Versions-And-Upgrading) and [Development](Development).

## What it will not do

It does not clone a real person without written consent, and it declines imitations of named people, offering a designed voice instead. It does not generate audio itself: engines are separate, and installing one needs your yes.
