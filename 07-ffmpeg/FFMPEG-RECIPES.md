# FFmpeg Recipes

Probe a file:
```bash
ffprobe -hide_banner -i input.mp4
```

Trim (re-encode, frame-accurate):
```bash
ffmpeg -ss 00:00:02 -to 00:00:15 -i input.mp4 -c:v libx264 -crf 18 -c:a aac output.mp4
```

Join clips (same codec/size, concat list):
```bash
ffmpeg -f concat -safe 0 -i list.txt -c copy joined.mp4
```

Crossfade two clips (0.45s, outro blend):
```bash
ffmpeg -i main.mp4 -i outro.mp4 -filter_complex \
"[0:v][1:v]xfade=transition=fade:duration=0.45:offset=13.1[v];\
 [0:a][1:a]acrossfade=d=0.45[a]" -map "[v]" -map "[a]" final.mp4
```

Scale/pad to 1080x1920:
```bash
ffmpeg -i input.mp4 -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920" -c:a copy vertical.mp4
```

Music under voice (sidechain duck):
```bash
ffmpeg -i voice.mp3 -i music.mp3 -filter_complex \
"[1:a][0:a]sidechaincompress=threshold=0.02:ratio=8:attack=5:release=300[ducked];\
 [0:a][ducked]amix=inputs=2:duration=first[a]" -map "[a]" mix.mp3
```

Loudness normalise for social (−15 LUFS, TP −1.5):
```bash
ffmpeg -i input.mp4 -af loudnorm=I=-15:TP=-1.5:LRA=11 -c:v copy output.mp4
```

Extract QA frames:
```bash
ffmpeg -i final.mp4 -vf fps=1 qa/frame_%03d.jpg
```

Cover frame at 1s:
```bash
ffmpeg -ss 1 -i final.mp4 -frames:v 1 cover.jpg
```

Rules: verify render engine with a 2s test before a full build; keep
composition source so another engine can re-render later; never promise a
model/tool works here until a smallest-allowed test proves it (region/plan
limits are real — no VPN bypass advice).
