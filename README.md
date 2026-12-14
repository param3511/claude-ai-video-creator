# AI Video Creator — Claude Skill

A production workflow skill for Claude: concept → script → storyboard → shot prompts → asset generation → edit → render → quality check → delivery.

## What it does
- Plans short-form, YouTube, ads, explainers, product videos and films.
- Writes timed scripts, shot lists and model-ready prompts.
- Uses available video-generation providers for realistic footage.
- Uses Remotion / HTML+GSAP / FFmpeg for motion graphics and editing.
- Checks exports and reports honestly what was or was not completed.

## Important
The skill does not itself provide a video model, API key, editing application, or render machine. Claude needs the relevant connected provider or local tools. Without them, it creates a complete production package rather than pretending to export a video.

## Install
1. Download and unzip this repository.
2. Upload the `ai-video-creator` folder as a skill in Claude's Skills settings, or place it in the skills directory used by your Claude Code setup.
3. Enable the skill and ensure code execution / local tool access is available where needed.
4. For generated footage, connect a supported video provider and configure its credentials securely.

## Example prompts
- Make a 20-second cinematic product launch video in 9:16.
- Turn these clips into a 60-second YouTube edit with subtitles.
- Create a 30-second animated explainer with charts and voiceover.
- Produce a storyboard and consistent shot prompts for a short film.

## Structure
- `SKILL.md` — main workflow
- `references/production-checklist.md` — compact delivery checklist

## License
MIT.
# claude-ai-video-creator
# claude-ai-video-creator
