# Tutorial — One Faceless Reel, Start to Finish

Time: about 1-2 hours the first time, much less once templated.

## Step 1 — Idea and script (10 min)
One idea, one sentence. Write hook -> stakes -> 3 beats -> payoff -> CTA
using `12-scripts/SCRIPT-LIBRARY.md`. Read it aloud; cut every slow line.

## Step 2 — Voice (10 min)
Record or generate the voiceover (see `05-voice/VOICE-GUIDE.md`).
One sentence per chunk. Save chunks separately.

## Step 3 — Word timestamps (5 min)
Transcribe with Faster-Whisper, word_timestamps on, language set to the
narration language. Snap word starts to waveform onsets. This file drives
every caption and scene cut.

## Step 4 — Visuals (15 min)
One realistic stock/AI scene per beat, matched to the spoken word.
Add floating 3D icons with varied motion. Grade dark/cinematic so type
stays readable.

## Step 5 — Captions and kinetic type (20 min)
Pop each word at its timestamp (180ms ease-out-back). Keyword larger /
accent colour. Keep inside safe zones. Check Bengali shaping in frames.

## Step 6 — Sound (10 min)
Music bed sidechain-ducked under voice. Whoosh on scene cuts, pop on
hero words. Loudness -14 to -15 LUFS, true peak below -1.3 dBTP.

## Step 7 — Outro (5 min)
Standard premium outro, held 2.7s: stock, glass card, metallic brand,
gradient CTA pill, handle, tagline. See `02-outro/STANDARD-OUTRO.md`.

## Step 8 — QA and delivery (10 min)
Contact sheet of frames (start/middle/end beats). Check sync within
~80ms, no tofu/clipping, cover readable. Export 1080x1920, 30fps,
H.264+AAC, plus cover jpg. See `09-quality-check/QA-CHECKLIST.md`.

## Using an AI agent instead
Paste `06-prompts/MASTER-PROMPT.md` into your agent, give it the topic
and script, and make it follow Steps 1-8 in order. Judge the contact
sheet before you accept the render.
