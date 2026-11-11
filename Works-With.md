# Works with

voicewright owns voices: designing one, casting truly different candidates, keeping each voice the same over time, and recording consent and provenance. The contract with other plugins is one file, `voices.json` (schema 1). Each plugin reads it, none imports another, and each works alone.

## cinewright

- **What crosses:** cinewright plans shots and lines. voicewright gives each character a voice and keeps it steady from take to take. `cinewright-voice` calls voicewright when it is installed.
- **History:** the bible extends cinewright's original format and keeps `character`. `VW migrate` brings an older film's bible across.
- **Why both:** AI films lose a character's voice between scenes. A versioned bible both plugins read keeps the voice stable, and drift checks catch it when it slips.

**Example:** a short film with four speaking parts. voicewright designs four distinct sheets, checks that the cast hasn't collapsed into two voices, and you pick on an askwright page. cinewright then renders every line from the bible, and a drift check runs on each take.

## musicwright

Decided 2026-11-04: voicewright owns the voice's identity record, including a `singing` note. musicwright owns generating songs, and voicewright has no singing route. When one character speaks and sings, both plugins read the same record.

## sfxwright

Effects go to sfxwright when it is installed, and voicewright reads its `sounds.json`. Its own steps stay as the fallback. Dialogue and its room tone stay with voicewright.

## askwright

Identity scores don't predict which voice people prefer: in the five-engine listen, the top scorer won no picks. Candidates are level-matched and put on a blind askwright page. The pick goes into the bible through `VW add`.

## grindwright

grindwright has a `voice` lane and counts a voice as an asset that needs provenance. On a long project, voices get made between other jobs, each with its consent record.

## everscout

The `ai-voice` beat follows engines, TTS leaderboards and legal news. These age within weeks, so a refresh starts from its leads.
