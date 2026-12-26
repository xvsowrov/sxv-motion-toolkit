# Standard Outro — Premium End Card Recipe

Use the **same outro on every video** for brand consistency. Do not redesign
per video unless the owner asks.

## Recipe (2.7s hold after voice/last beat)
- Background: designer-laptop (or similar creator) **stock footage**, slow
  push-in, darkened/blurred, purple ambient glow, film grain, vignette.
- **Glass card** rises in: metallic brand name, services line
  (e.g. GRAPHICS • UX MOTION • CAPTIONS), gradient CTA pill
  (e.g. DM "MOTION", spring pop), handle (@XV_SOWROV).
- Four real **3D icons**, each with its own bob/sway, staggered spring-in.
- Tagline below card ("Clean Craft. Intentional Motion."), light sweep across card.
- 0.45s crossfade in from the host video's last main frame.
- Sound: whoosh at outro start, pop at pill, sparkle after; host music bed
  continues under outro, fading out.

## Anti-patterns
- Flat code-drawn outro card — reads as AI-generated, "pokes the eye".
- Cutting away on the last spoken word; plain text end screen.
- New outro design every video (kills brand recall).

## Implementation note
Render the outro as its own segment; extract the host video's last pre-outro
frame for the crossfade so it blends from *that* video. FFmpeg/Python+PIL
frame rendering works when no browser render engine is available.
