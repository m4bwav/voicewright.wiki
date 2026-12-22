## Which engine should I use?

By job, licence and hardware, one per project; the table is `references/engines.md`. For local cloning VoxCPM2 is tried first, then Qwen3-TTS, then Chatterbox. That order rests on one listener and one pilot scene: a blind bake-off tied VoxCPM2 and Qwen3 at 2 picks each with Chatterbox at 0, and VoxCPM2 kept the pilot scene with the agent's guess shown first. A later five-engine listen gave VoxCPM2 2, Qwen3-TTS 1, Chatterbox 1, IndexTTS-2.5 0 and Ming-3.0 tiny 0, with the guess shown first on three of four voices. It is a default, not a ranking. Checked again on 2026-12-22: VoxCPM2, Qwen3-TTS, Chatterbox and IndexTTS had no new release, and ZONOS3-Mini is the next one to test.

## Can it clone my own or a relative's voice?

With written consent listing the uses, recorded in `rights.consent`, before any clip is touched. That includes family, and your own voice for others to use.

## Can it make a voice sound like a famous actor?

No. It declines in one sentence and offers a designed voice from neutral traits.

## Can I just use a stock preset?

Yes. It records it in the bible as `library` and tells you other projects use that voice too. See [The voice bible](The-Voice-Bible).

## Are trait prompts better than plain briefs?

Not shown. They tied 2 to 2 in one blind listen, so the skill renders both, unless the brief is a caricature such as a type plus an attitude.

## Should I denoise generated takes?

Not unless `measure` finds noise. On clean takes one listener could not tell `afftdn` from the original; that shows no gain, not harm.

## Can I sell what I make?

It depends on the engine. VoxCPM2, Qwen3-TTS and Kokoro are Apache-2.0, Chatterbox is MIT. F5-TTS and OmniVoice weights allow no commercial use, and Higgs TTS 3 allows it only for creators' own channels. The list with dates is in [engines.md](https://github.com/m4bwav/voicewright/blob/main/skills/voicewright/references/engines.md); read the licence on the day.

## Does it use Hume?

No. Hume's speech API was retired on 2026-11-13; its address answers with that notice.

## Does it work with cinewright and musicwright?

They read the same `voices.json`; none needs another installed. `vw.py migrate` upgrades an old cinewright file. Singing belongs to musicwright.

## Is this legal advice?

No. Licence and law notes are dated, and engine and legal claims are re-checked before use because they age quickly.
