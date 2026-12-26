# Compatible Tools & Skills Map

How this toolkit works with 3D and motion tools. This is a map written
in our own words — it does not copy or redistribute anyone else's skill
files, software or paid assets. Always check each tool's own licence.

## The map

| Tool / skill type | What it is good for | How it fits this toolkit |
|---|---|---|
| Orbital-style 3D remix | Remixing a ready 3D short film: change text/camera, re-render | Use for a premium 3D opening or brand moment; keep captions and outro from this toolkit |
| 3D Animator (code 3D) | Cinematic 3D scenes made in code, no Blender needed | Use for logo/product hero shots when Blender is too slow |
| Blender | Real 3D: logo, product, scene, camera moves | Short hero shots only on CPU (slow); long renders need a GPU. Export, then caption/outro in FFmpeg |
| Blender MCP / agent control | Letting an AI agent drive Blender | Disable telemetry, review every render by frames (QA checklist) |
| GSAP / code animation | Kinetic type, spring-pop captions, UI motion | Caption system (`01-captions/`) and scene motion |
| FFmpeg | Cut, join, ducking, loudness, QA frames | Final assembly (`07-ffmpeg/`) |
| Stock libraries | Realistic backgrounds from second 0 | Visual system (`04-visuals/`), free-licence only |
| TTS / voice clone (your own) | Faceless voiceover | Voice guide (`05-voice/`); never redistribute paid voices |

## Choosing the right tool

- Need a real 3D product/logo moment? -> Blender (short) or code 3D.
- Need a ready 3D film remixed fast? -> Orbital-style remix.
- Need words to bounce exactly with the voice? -> GSAP/code captions
  timed from the actual audio.
- Need the final file assembled and checked? -> FFmpeg + QA checklist.

## Not included, on purpose

- Other creators' skill files (their work, their licence).
- Paid voices, paid plugins, cracked premium tools.
- AI gateways/proxies that route your prompts to outside providers —
  they are not motion-design tools and carry privacy risk. If you use
  one, use only your own keys and never send personal data.

## Agent instruction

Before rendering, state which tool you will use for each scene and why.
After rendering, run the QA checklist (`09-quality-check/`) on frames
from every scene, including 3D scenes.
