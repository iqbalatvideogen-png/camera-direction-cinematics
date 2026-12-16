# Camera Direction & Cinematics

> Motivated camera moves, lens/framing grammar, transitions, lighting moods for 2D and 3D explainers.

Part of the **[AI Video Production Skills](https://github.com/iqbalatvideogen-png/AI-Video-Production-Skills)** library (Visual craft). Version 1.2.0.

Directs the virtual camera for explainer, documentary and Shorts animation: motivated moves (push-in for significance, pull-out for context and scale, crane for reveal, track for journey, orbit for object study, hold for gravity, dolly zoom for unease), shot sizes, lens feel in mm, cut vs blend transitions, match cuts, parallax and multiplane depth, lighting moods with hex palettes, 3D camera rigs (dolly, look-at target, logarithmic distance easing) and an easing-curve table. Ships a runnable Three.js demo of seven moves on one scene in 16:9 and 9:16. Use when the user says "camera move", "make it cinematic", "push in", "dolly", "crane shot", "orbit the model", "parallax", "Ken Burns", "match cut", "the camera feels floaty / random", "lighting mood", "lens", or plans camera work for Canvas, Three.js, Manim or AI-video shots.

## Install

Claude Code (personal skills folder):

```bash
git clone https://github.com/iqbalatvideogen-png/camera-direction-cinematics.git ~/.claude/skills/camera-direction-cinematics
```

Project-only install: clone into `<your-project>/.claude/skills/camera-direction-cinematics` instead.

Claude.ai / Claude Desktop: download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

Check: start Claude Code and ask *"What skills do you have for video?"*. `camera-direction-cinematics` should be listed.

## Use

Just describe what you want; Claude loads the skill when the request matches. You can also name it:

```text
Use the camera-direction-cinematics skill to ...
```

For the full idea-to-video pipeline, also install `video-explainer`, which routes between all skills in the library.

## What's inside

```text
SKILL.md
VERSION
examples/
  water-tower-camera-plan.md
references/
  camera-rigs.md
templates/
  camera-demo.html
```

## Requirements

See the *Inputs* and *Workflow* sections of [SKILL.md](SKILL.md). Typical tools: Python 3.10+, Node 18+, FFmpeg, Playwright (Chromium) for code-rendered styles. Narration uses your own recorded voice or ElevenLabs (API key in the `ELEVENLABS_API_KEY` environment variable, never in chat).

## Credits

Original skill. Technique research drew on the MIT-licensed [DoorlessAI explainer-video](https://github.com/doorlessai/explainer-video) and [stickman-video-director](https://github.com/doorlessai/stickman-video-director) projects; no code or text was copied from them.

## License

MIT. See [LICENSE](LICENSE).
