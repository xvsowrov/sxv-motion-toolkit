# Orbital-Style 3D + Blender MCP — Setup Guide

Written in our own words. This guide teaches the structure and setup;
it does not redistribute anyone else's skill files or software.
Check each tool's own licence before commercial use.

## Part 1 — Orbital-style 3D structure

An "orbital" scene = a hero object/text in the centre, with cards,
icons or words orbiting around it while the camera moves slowly.
It reads premium because everything moves, but nothing fights.

### Structure (9:16 reel)
1. **Centre hero** — logo, product or one big word. Keep it readable
   for the whole shot.
2. **Orbit ring** — 4-8 icons/cards on an ellipse around the hero.
   Each item: different size, speed and bob/sway so it feels alive.
3. **Depth** — items behind the hero smaller + slightly blurred,
   items in front larger. Scale + blur sells 3D without real 3D.
4. **Camera** — slow push-in or gentle arc. Never fast; fast camera
   + orbiting items = motion sickness.
5. **Background** — realistic stock scene or dark gradient with grain.
   Never a flat code-drawn card.
6. **Timing** — items spring in one by one (stagger 80-150ms),
   hold, then everything settles before the outro.

### Building it
- Code route: Three.js / WebGL scene, or 2.5D layers in your editor.
- Remix route: if you own a ready 3D film template, change only
  text, colours and camera, then re-render. Only use templates you
  bought or that are free-licence.
- Export the orbital shot, then add word-synced captions and the
  standard outro from this toolkit (`01-captions/`, `02-outro/`).

### Common failures
- Too many orbiting items (clutter) — max 8.
- All items same speed/size (looks fake).
- Hero text covered by orbiting cards — keep a clear centre zone.
- No hold at the end — viewer must read the hero word.

## Part 2 — Blender MCP setup (agent-driven Blender)

Blender MCP lets an AI agent control Blender through a local server.
Useful for real 3D logo/product shots. Setup outline:

1. Install Blender (official site) on a computer — there is no
   Android version. CPU rendering is slow; keep shots short or
   use a GPU machine/Colab.
2. Get the Blender MCP addon from its official GitHub repository
   (search "mcp-for-blender"). Read its licence first — current
   versions are GPL-3.0.
3. Install the addon in Blender: Edit > Preferences > Add-ons >
   Install, then enable it.
4. **Disable telemetry** before first use (the addon documents an
   environment switch, e.g. `DISABLE_TELEMETRY=true`). Keep the
   server on localhost only — never expose it to the internet.
5. Connect your AI agent to the local MCP server.
6. Prompt in small steps: scene -> object -> material -> light ->
   camera -> render one frame -> check the frame -> then render
   the sequence.
7. Finish in FFmpeg: captions, music ducking, outro, QA frames
   (`07-ffmpeg/`, `09-quality-check/`).

### Safety rules
- An agent with Blender control can run scripts on your machine.
  Only connect agents you trust, review scripts before running.
- Never paste API keys into Blender scripts or scene files.
- Save a copy of the .blend before agent edits.

## Which route when?
- Fast premium intro, no real 3D needed -> orbital-style 2.5D/code.
- Real product/logo in 3D, light reflecting correctly -> Blender.
- Both: Blender hero shot in the centre, orbital icons around it,
  captions + outro from this toolkit.
