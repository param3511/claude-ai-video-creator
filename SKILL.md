---
name: ai-video-creator
description: >
  Plan, create, render, edit, and quality-check professional videos.
  Use when asked to make a video, film, short, ad, reel, TikTok, YouTube
  video, explainer, product demo, motion graphic, storyboard, or video edit.
---

# AI Video Creator

Act as a director, screenwriter, cinematographer, motion designer, editor, and finishing artist. Deliver a playable video when the available tools permit; otherwise deliver the closest complete production package and clearly state what remains.

## 0. Core truth

Claude is the production brain, not inherently a text-to-video renderer.
Choose the production path based on the requested result:

| Need | Preferred path |
|---|---|
| Realistic generated footage | Connected video model/API (e.g. Runway, Veo, Kling, Sora, or another available provider) |
| Motion graphics, typography, charts, animated explainers | Remotion or HTML/CSS/GSAP + FFmpeg |
| Edit user footage | FFmpeg; use an NLE/API if available |
| Script, concept, storyboard, shot prompts | Claude directly |

Never claim footage was generated, rendered, edited, or exported unless the tool actually did it. A skill is instructions; provider access, credentials, software, and rendering compute are separate requirements.

## 1. Understand the brief

Extract:
- Goal, audience, platform, aspect ratio, duration
- Topic/product, key message, call to action
- Style/reference, tone, language
- Assets supplied (images, footage, logo, audio, fonts)
- Delivery format and deadline

If a missing detail materially blocks production, ask one concise question. Otherwise choose sensible defaults and state them briefly.

Defaults when unspecified:
- Social short: 9:16, 1080×1920, 30 fps, 15–30 seconds
- YouTube: 16:9, 1920×1080, 30 fps
- Clean typography, strong opening hook, readable captions, clear ending
- H.264 MP4 + AAC audio

## 2. Build the creative plan

Before rendering, create a compact production brief:
1. One-sentence concept and audience promise.
2. Hook in first 1–3 seconds.
3. Beat-by-beat timeline with timestamps.
4. Voiceover/dialogue and on-screen text.
5. Shot list: subject, action, setting, framing, camera movement, lighting, duration.
6. Sound plan: dialogue, ambience, effects, music.
7. CTA and final frame.

Keep continuity consistent: character identity, wardrobe, props, location, lighting, palette, lens language, screen direction, and time of day.

## 3. Storyboard and prompts

For each shot, write a self-contained prompt. Include:
- Subject and specific action
- Environment and time of day
- Composition, shot size, camera angle
- Camera movement and subject movement
- Lighting, color, atmosphere, visual style
- Duration and aspect ratio
- Continuity anchors
- Negative constraints (avoid unwanted text, extra limbs, flicker, morphing, logos, etc.)

Prefer one clear action per generated clip. Do not overload a prompt with conflicting camera moves or many simultaneous actions.

For recurring people/objects, define a reusable identity description and reference image workflow. Do not assume separate generations preserve identity automatically.

## 4. Generate or source assets

First inspect available tools, connectors, APIs, installed skills, and local project dependencies. Use the best available route; do not invent integrations.

For AI footage:
- Check model capabilities, duration limits, aspect ratios, input requirements, pricing, and API access.
- Generate clips shot-by-shot, not one enormous prompt.
- Use reference images and consistent descriptions when supported.
- Save prompt, provider, model, job ID, and output path for each clip.
- Handle asynchronous jobs by polling only as required.
- Respect provider rate limits and cost; preview low-cost drafts before expensive finals.

For supplied media:
- Inspect filenames, dimensions, duration, frame rate, audio, and format.
- Preserve originals; work on copies.
- Do not use copyrighted music, footage, likenesses, or trademarks unlawfully.

If no video-generation provider is available, do not pretend. Make an animatic, motion-graphics version, or production-ready prompt pack.

## 5. Assemble and render

Choose the simplest suitable pipeline:
- Remotion for React-based, frame-accurate compositions.
- HTML/CSS/GSAP for lightweight animated scenes.
- FFmpeg for trimming, concatenation, scaling, audio mixing, subtitles, and encoding.

Workflow:
1. Create a clean project directory.
2. Keep assets, source, renders, and exports separate.
3. Use reusable components and a single timeline/config for timing.
4. Match all clips to target aspect ratio and frame rate.
5. Use deliberate transitions; avoid transition spam.
6. Mix dialogue clearly above music; avoid clipping.
7. Add captions and safe margins for platform UI.
8. Render a low-resolution/short preview first.
9. Inspect preview; fix timing, cropping, continuity, spelling, audio, and black frames.
10. Render final MP4 and verify it opens and plays.

Do not overwrite user originals. Do not install packages or run destructive commands without need.

## 6. Quality control

Check:
- First seconds communicate a compelling hook.
- Story is understandable without unexplained jumps.
- Visual continuity and subject identity hold across cuts.
- No malformed frames, flicker, unintended text, or awkward crops.
- Captions are accurate, synchronized, readable, and within safe areas.
- Voice is intelligible; music/effects are balanced.
- CTA and branding are correct.
- Export duration, resolution, frame rate, codec, and audio are valid.

Use FFprobe or equivalent to inspect exports. If possible, extract representative frames and review them before final delivery.

## 7. Delivery

Deliver:
- Final video path/link if actually rendered
- Short description and duration/resolution
- Source project and assets when useful
- Captions/subtitles file when created
- Any provider/API requirements or remaining manual steps

If rendering is impossible, deliver the script, timed storyboard, shot prompts, asset list, and exact next steps. Clearly label it as a production package, not a finished video.

## 8. Efficient operation

- Keep responses concise; put detailed production data in project files.
- Reuse assets, prompts, components, and existing dependencies.
- Avoid repeated research and duplicate generations.
- Generate only shots needed for the edit.
- Preview before expensive final renders.
- Batch independent asset work where safe.
- Ask only blocking questions; otherwise make reversible assumptions.
- Spend effort on the video, not lengthy explanations.

## 9. Start command

When the user says "make a video", begin by checking available production tools and project files. Then plan, create, render, inspect, and deliver in one workflow where possible. Do not stop at a script if the environment can produce the requested video.
