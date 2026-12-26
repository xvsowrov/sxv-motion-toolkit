# Install Guide — Full Process

How to install and use SXV Motion Toolkit with any AI agent.
No coding needed for the easy path.

## What is a "skill" here?
A skill is a folder of instructions (usually `SKILL.md`) that teaches
an AI agent how to do one job well. This toolkit is a set of such
instruction files: captions, outro, visuals, voice, QA and more.

## Path A — Easiest (5 minutes, any AI chat)
1. Open `06-prompts/MASTER-PROMPT.md`.
2. Copy the whole master prompt.
3. Paste it into Claude, Gemini, ChatGPT or your agent as the first
   message.
4. Give your topic/script. The agent now follows toolkit rules.
5. Check the output with `09-quality-check/QA-CHECKLIST.md`.

## Path B — Agent with a skills folder
1. Download/clone this repository.
2. Copy the toolkit folder into your agent's skills directory
   (the folder where it keeps `SKILL.md` files).
3. Restart the agent so it re-reads skills.
4. Ask: "Use SXV Motion Toolkit rules and make a faceless reel
   about ___."
5. Judge frames/contact sheet before accepting the render.

## Path C — No agent, by hand
Follow `15-tutorial/TUTORIAL.md` step by step with FFmpeg recipes
from `07-ffmpeg/FFMPEG-RECIPES.md`.

## Safety check before installing ANY skill (yours or others')
1. Read the `SKILL.md` first — does it ask for API keys, passwords
   or sending your files anywhere? If yes, stop and think.
2. Check for scripts that run automatically. Read them or ask your
   agent to audit before running.
3. Check the licence. No licence = personal use only, do not
   redistribute or sell.
4. Never paste API keys into chat, screenshots or public repos.
   Use secure storage / environment variables.
5. Paid voices/tools: use them yourself, never redistribute them.

## Troubleshooting
- Agent ignores the rules -> paste the master prompt again and say
  "follow these rules exactly, check QA before delivering".
- Captions out of sync -> timing must come from the actual voice
  audio, never proportional guessing (`01-captions/`).
- Output looks like AI slop -> see `14-mistakes/COMMON-MISTAKES.md`.
- 3D render too slow -> shorten the shot, lower resolution for
  preview, or use a GPU machine (`18-tools-skills-map/`).

## Updating
Pull the latest version of this repository, replace the folder,
restart your agent. Your own brand sheet
(`16-consistency/CONSISTENCY-BRAND-GUIDE.md`) stays yours — back it
up before updating.
