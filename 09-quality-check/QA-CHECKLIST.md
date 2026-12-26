# Quality Check — Before Every Delivery

## Frames
- [ ] Stills just before / at / just after several word pops (first, middle, last beat)
- [ ] One frame per visual beat; reject green screen, wrong subject, unreadable clips
- [ ] Contact sheet inspected as a sequence
- [ ] No empty look, no cluttered look, no flat code-drawn card/outro
- [ ] Text shaping correct (Bengali conjuncts, no tofu boxes), no clipping
- [ ] Captions inside safe zones, readable over busiest background

## Sync & sound
- [ ] Highlighted word = spoken word at start, middle, end (within ~80ms)
- [ ] Voice audio verified to contain the full script (no loop/repeat bug)
- [ ] Music ducked under voice; SFX on cuts/pops
- [ ] Loudness ≈ −14 to −15 LUFS, true peak < −1.3 dBTP

## File
- [ ] ffprobe: duration, 1080x1920, fps, H.264 + AAC
- [ ] Cover image delivered with the video
- [ ] Outro held 1.5–3s after voice/last beat
- [ ] Honest report: route/tools used, limits hit, credits spent (or none)
- [ ] Nothing posted without owner's explicit approval of the final version
