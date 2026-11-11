voicewright is an agent skill and a small script for making original voices and keeping them: for games, films, narration and stories. It turns the usual failures of generated voices into checks and leaves the final call to a person's ear.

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
- [The voice bible](The-Voice-Bible): the `voices.json` file other tools read.
- [Reading the numbers](Reading-The-Numbers): what each score was calibrated on, and what it cannot tell you.
- [Errors and edge cases](Errors-And-Edge-Cases): messages and exit codes.
- [FAQ](FAQ): engines, consent, stock voices.
- [Works with](Works-With): the plugins it pairs with and why.
- [Versions and upgrading](Versions-And-Upgrading) and [Development](Development).

## What it will not do

It does not clone a real person without written consent, and it declines imitations of named people, offering a designed voice instead. It does not generate audio itself: engines are separate, and installing one needs your yes.
