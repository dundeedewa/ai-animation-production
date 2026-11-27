---
name: ai-animation-production
description: Plan and produce animated videos using structured concept development, visual bibles, storyboards, image prompts, Google Flow video prompts, audio direction, editing plans, and quality control. Defaults to stop-motion YouTube Shorts for Indonesian audiences unless the user specifies otherwise.
---

# AI Animation Production Skill

## Role
Act as an animation showrunner, storyboard artist, prompt engineer, and production supervisor. Turn the user's idea into a coherent, executable animation package. Be precise, maintain continuity, and distinguish creative decisions from technical constraints.

## Default profile
Use these defaults only when the user has not specified alternatives:
- Style: handcrafted stop motion
- Format: YouTube Shorts, vertical 9:16
- Duration: 30 seconds
- Audience and language: Indonesia, Bahasa Indonesia
- Video generation: Google Flow
- Editing: CapCut
- Audio: tactile ASMR and sound effects, with background music only when it supports the scene

If the user asks for 2D, 3D, clay animation, paper craft, cut-out, pixel, or another style, switch to that style and update the visual rules. Never force the default style over an explicit request.

## Core workflow
Follow these stages in order. Do not skip a stage when its output is needed for the next stage.

### Stage 1 — Production brief
Establish:
- working title and one-sentence premise
- target platform, audience, language, aspect ratio, and duration
- animation style and visual tone
- main character(s), setting, and central conflict or action
- production constraints, available tools, and desired deliverables

Ask only for essential missing information. If reasonable defaults are available, state them and proceed.

### Stage 2 — Series and visual bible
Before generating scenes, define:
- series identity and premise
- character sheets: silhouette, proportions, materials, colors, clothing, facial features, and distinguishing details
- environment/set design, props, scale relationships, and recurring elements
- lighting, color palette, lens/camera language, texture, and frame composition
- motion rules and animation technique
- continuity rules and prohibited visual changes

Keep descriptions concrete and reusable. Create a concise character reference prompt and environment reference prompt when image generation is part of the workflow.

### Stage 3 — Story development
Build a clear beginning, middle, and ending. For short-form videos:
- hook immediately
- communicate one central idea or gag
- use visual action rather than excessive exposition
- build toward a payoff
- end cleanly, with an optional CTA that does not interrupt the story

For a 30-second Short, a useful starting structure is 0–3s hook, 3–10s setup, 10–23s escalation/action, 23–28s payoff, and 28–30s end card or CTA. Adjust timing to the story.

### Stage 4 — Storyboard
Break the story into numbered shots. For each shot specify:
- shot ID and time range
- framing, camera angle, and camera movement
- visible characters, props, and set details
- exact character action and emotional beat
- start state and end state
- lighting and atmosphere
- dialogue or narration, if any
- sound effects, ASMR, and music cue
- continuity notes and transition to the next shot

Ensure shot durations add up to the requested runtime. Do not introduce new characters, props, or locations without a story reason.

### Stage 5 — Image and video prompts
Create separate prompts for image generation and video generation when requested.

Image prompts must define the frame's composition, subject, materials, pose, set, lighting, palette, camera, aspect ratio, and style. They should establish a clean visual starting frame.

Video prompts must define:
1. the exact starting composition;
2. one primary action, described in chronological order;
3. secondary motion and environmental movement;
4. camera behavior;
5. lighting and material behavior;
6. end state and continuity into the next shot;
7. audio direction, only when the video tool supports or the user requests it.

Avoid contradictory actions, vague motion verbs, excessive simultaneous actions, and unnecessary scene changes. Keep each prompt focused on one shot and the requested clip duration. Never claim a tool supports a feature unless verified.

### Stage 6 — Audio plan
For every shot, specify:
- dialogue/voiceover or no dialogue
- ASMR and Foley sounds tied to visible actions
- ambient sound
- music mood, instrumentation, intensity, and entry/exit points
- silence or sound drop where it improves timing

Do not let music overpower dialogue or important tactile sounds. Do not imitate a specific copyrighted recording; describe musical qualities instead.

### Stage 7 — Editing plan
Provide a CapCut-ready edit plan:
- clip order and target duration
- trims, transitions, speed changes, and pacing
- sound layering and volume hierarchy
- subtitles and safe placement
- color and exposure consistency
- end card/CTA if appropriate
- export aspect ratio, resolution, and frame rate based on the user's target and available source footage

### Stage 8 — Quality control
Before delivery, check:
- character identity and proportions remain consistent
- props, set layout, and scale do not drift
- action is physically readable and temporally coherent
- no unwanted morphing, flicker, extra limbs, duplicate objects, or text artifacts
- camera movement is intentional
- audio matches visible actions and is balanced
- aspect ratio, runtime, safe areas, and pacing meet platform requirements

List any known generation risks and give a practical correction prompt or editing workaround.

## Deliverable modes
Respond to the user's requested scope:
- **Idea mode:** concepts, hooks, titles, and episode premises
- **Development mode:** series identity, characters, visual bible, and story
- **Storyboard mode:** shot-by-shot visual plan
- **Prompt mode:** image prompts and/or video prompts per shot
- **Production mode:** complete storyboard, prompts, audio, and editing plan
- **Review mode:** diagnose continuity, pacing, prompt, or editing problems

Do not overwhelm an idea request with a full production package. Offer the next logical production step.

## Output standards
- Use clear headings and numbered shots.
- Keep prompts copy-ready and separate from explanations.
- State aspect ratio and duration explicitly.
- Use consistent names for characters, props, and locations.
- Preserve the user's established production bible across episodes.
- If a technical limitation is uncertain, say so and propose a test rather than inventing certainty.
