# Caption System — Word-Synced Kinetic Captions

## The law
- **Never** static subtitle blocks on a narrated social video.
- **Never** proportional/estimated timing (chunk duration ÷ word count).
  The highlight will land early or late and viewers notice instantly.
- Time every word from the **actual voice audio**.

## How to time words
1. Generate voiceover one sentence per chunk; save chunks separately.
2. Transcribe the final voice with word timestamps
   (Faster-Whisper / whisper-cli, `word_timestamps=True`, language = narration language).
3. Caption wording comes from the **approved script**, not the transcript
   (small models misspell Bengali conjuncts). Align transcript words to script
   words by order; interpolate by syllable share when merged/split.
4. Snap each word start to the waveform energy onset: Whisper often assigns
   the pause before a word to the word itself. Use 10ms RMS frames;
   silence <9% of peak then rise >28% = true onset. Skip snap if energy at
   transcribed start is already high.
5. Target: highlight within ~80ms of the spoken word.

## Animation
- Each word **pops in at its spoken timestamp**: spring ease-out-back ~180ms,
  gentle rise, active word ~16% bigger.
- Highlight starts at onset, max 20ms anticipation.
- Current word lit, completed words stay lit, upcoming dimmed.
- Keyword of a beat: bigger and/or accent colour (huge yellow-orange works
  for cumulative style).
- 1–3 words per beat, max 2 lines (cumulative variant excepted).
- Drive all motion from frame time + word timestamps. No timers, no real clock.
- Keep captions inside platform safe zones; check contrast over busiest frame area.
- Proofread Bengali shaping/clipping in rendered frames, not only in code.
  (Latin glyphs in some Bengali fonts render as tofu boxes — test first.)

## Two premium styles
1. **AE-glow**: layered blur glow + halo + tight bright core, spring-pop rise,
   smooth chunk transitions. Widen padding so glow never clips.
2. **Cumulative**: words rise and stay, sentence accumulates over 2–4 lines,
   keywords huge bold italic yellow-orange, no glow/box.
   Entrance variants: plain rise, or bounce/sway.

## Deliverable
Burned-in kinetic captions always. An SRT file may accompany, never replace.
