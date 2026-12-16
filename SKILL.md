---
name: camera-direction-cinematics
description: >-
  Directs the virtual camera for explainer, documentary and Shorts animation: motivated moves (push-in for
  significance, pull-out for context and scale, crane for reveal, track for journey, orbit for object study,
  hold for gravity, dolly zoom for unease), shot sizes, lens feel in mm, cut vs blend transitions, match cuts,
  parallax and multiplane depth, lighting moods with hex palettes, 3D camera rigs (dolly, look-at target,
  logarithmic distance easing) and an easing-curve table. Ships a runnable Three.js demo of seven moves on one
  scene in 16:9 and 9:16. Use when the user says "camera move", "make it cinematic", "push in", "dolly",
  "crane shot", "orbit the model", "parallax", "Ken Burns", "match cut", "the camera feels floaty / random",
  "lighting mood", "lens", or plans camera work for Canvas, Three.js, Manim or AI-video shots.
---

# Camera Direction and Cinematics

Every camera move must answer "why now?". This skill turns a shot's purpose into a concrete move, lens, easing curve, duration and transition, and gives code rigs that execute it deterministically in 2D (multiplane) and 3D (Three.js).

## When to use

- Planning camera work for any shot in `storyboard/shots.json` (the `camera` field).
- A scene feels static, or the opposite: the camera drifts without purpose.
- Building a 3D camera rig: dolly with look-at target, orbit, crane, dolly zoom.
- Choosing transitions (cut, blend, match cut, whip) and lighting moods.
- Writing camera language for AI video prompts.

## When not to use

- Deciding what each shot shows and how long: `storyboard-shot-planning` (this skill fills its camera column).
- Character locomotion the camera follows: `walk-cycle-character-motion`.
- Type animation: `kinetic-typography-style`.
- Render mechanics: `deterministic-canvas-engine`, `video-assembly-render`.
- Model-specific prompt syntax: `ai-video-model-prompting`.

## Inputs

Ask once for what is missing:

1. The shot list (`storyboard/shots.json`) or the beat and its purpose in one line.
2. Engine: Canvas2D / multiplane, Three.js, Manim, or AI video.
3. Aspect(s) and fps.
4. Style skill in use (its palette and pacing override generic defaults).
5. Emotional arc: where the film should feel calm, tense, revealing, intimate.

## Workflow

1. **Name the purpose of each shot** in one word: establish, explain, emphasise, reveal, compare, travel, inspect, unsettle, conclude.
2. **Pick the move from purpose** (Method table). One move per shot. Default to a hold; a move must earn its place.
3. **Set size, lens, duration, easing.** Use the lens and easing tables. Moves need at least 2.0 s (Shorts) or 3.0 s (explainers) to read; holds need at least 1.2 s after the last element lands.
4. **Choose the transition into the next shot**: cut by default; blend only when space or time is continuous; match cut when two ideas share a shape.
5. **Fill the `camera` field** of each shot, for example `"push-in 35->50mm, log-distance, inOutCubic, 3.2s, enter: cut"`.
   **Approval gate:** show the camera column plus one rendered test move (or `templates/camera-demo.html` frames) and ask: "Do these moves support the story beats?" Record it in `brief.md` under `## Decisions`.
6. **Implement** with the rigs in `references/camera-rigs.md`. Every camera value is a function of t.
7. **Review** a contact sheet at the start, middle and end of each move in both aspects; check the subject never leaves the safe area and text never sits on a moving busy background without a scrim.

## Method

### Motivated moves

| Move | Meaning | Typical use | Duration | Easing |
|---|---|---|---|---|
| Hold (locked) | gravity, let it sink in | key statement, data reveal, emotional beat | 1.5-4 s | none, or 0.5 % breathing drift |
| Push-in (dolly in) | significance, focus | "this is the part that matters" | 2.5-5 s | inOutCubic on log distance |
| Pull-out (dolly out) | context, scale, isolation | "and it is one of millions" | 3-6 s | inOutCubic on log distance |
| Crane / pedestal up | reveal, hope, scope | rising over an obstacle to show the whole | 3-5 s | inOutSine |
| Crane down | arrival, grounding | from sky to the subject | 3-5 s | outQuart |
| Track / truck | journey, process, comparison along a line | following a boat, a timeline, a pipeline | matches subject speed | linear (subject-locked) |
| Orbit / arc | object study, 3D understanding | rotating around a model or machine | 4-8 s for 60-120 deg | inOutSine |
| Pan / tilt | connect two things in one space | cause to effect, A to B | 1.5-3 s | inOutCubic |
| Dolly zoom | unease, realisation | "the ground shifted" moment, use once per film | 2.5-4 s | inOutCubic |
| Whip pan | energy, time jump | Shorts transitions | 0.25-0.4 s | inExpo then outExpo with motion blur |
| Handheld / shake | urgency, documentary realism | impact, alarm | short bursts | seeded noise, 0.3-1.0 % frame |

Rules: never move without a motivation; never combine more than two axes at once (for example push + tilt); let the subject lead and the camera follow 4-6 frames later; end moves on a composed frame and hold it at least 0.8 s.

### Shot sizes and lens feel

| Size | Subject fills | Use |
|---|---|---|
| Extreme wide | < 10 % of height | place, scale, isolation |
| Wide | whole subject, lots of space | context, action |
| Medium | half the subject | explanation, gesture |
| Close-up | detail fills 60-80 % | emotion, the key part |
| Extreme close-up | a fragment | texture, tension, the single number |

| Lens (full-frame equiv.) | Vertical FOV | Feel |
|---|---|---|
| 18-24 mm | 67-53 deg | expansive, dynamic, distorted near edges; architecture and crane reveals |
| 28-35 mm | 46-38 deg | natural documentary wide |
| 40-55 mm | 33-25 deg | neutral "eye", explanation |
| 85-135 mm | 16-10 deg | compressed, intimate, isolates subject from background |
| 200 mm+ | < 7 deg | flattening, surveillance, heat-shimmer distance |

Vertical FOV = 2 x atan(12 / mm). In 9:16, widen the vertical FOV (factor about 2.2 on tan(fov/2)) so the subject keeps a sensible horizontal margin instead of being cropped.

### Transitions

| Transition | Use when | Timing |
|---|---|---|
| Hard cut | default; new idea, new place | on the first syllable of the new idea, or 2-4 frames before a stressed word |
| Blend (continuous move) | the same space continues (push-in then pull-out) | no visible seam |
| Dissolve | time passes, memory | 0.5-1.0 s |
| Match cut | two ideas share a shape, motion or position | align the shape centre within 2 % of frame |
| Wipe / shutter | Shorts energy, list items | 0.2-0.35 s |
| Dip to black | chapter end | 0.4 s out, 0.3 s hold, 0.4 s in |

Match-cut recipes: circle to circle (planet to cell), line to line (horizon to graph axis), motion to motion (thrown ball to rising curve). Keep scale and screen position identical across the cut.

### Parallax and multiplane (2D)

Place layers at depths z (distance from camera). A camera move of dx shifts a layer by `dx * f / z` and scales by `f / z`. Practical depth set: foreground 0.6, subject 1.0, midground 2.0, background 6.0, sky infinity (no shift). Foreground elements should be dark and soft-edged and cross the frame quickly; they sell depth more than anything else. Limit to 4-6 layers.

### Lighting moods

| Mood | Key / fill / background | Palette (hex) | Use |
|---|---|---|---|
| Golden hour | warm low key, cool fill | `#F6C27A` `#E58A5C` `#5B4E86` `#1F2550` | nostalgia, beginnings |
| Clinical daylight | high soft key | `#F4F6F8` `#D9E2EC` `#2F80ED` `#102A43` | science, clarity |
| Noir | hard side key, deep shadow | `#0B0C10` `#1F2833` `#C5C6C7` `#E0B04A` | mystery, investigation |
| Night city | coloured practicals | `#0D1321` `#1D2D44` `#F72585` `#4CC9F0` | tech, tension |
| Overcast documentary | flat, low contrast | `#C9CCD1` `#8D99AE` `#2B2D42` `#EF233C` | serious news, history |
| Blueprint | emissive lines on dark | `#0A2342` `#2CA6A4` `#F5F1E3` `#F29E4C` | engineering, systems |

Change mood only at chapter boundaries; within a chapter, motivate light changes with a source (a lamp, a screen, sunrise).

### Easing table

| Curve | Formula sketch | Camera use |
|---|---|---|
| linear | k | tracking locked to a moving subject; never for start/stop moves |
| inOutSine | (1 - cos(pi k)) / 2 | gentle cranes, orbits |
| inOutCubic | piecewise cubic | default push/pull |
| inOutQuint | piecewise quintic | dramatic reveals with a long hold at the end |
| outQuart | 1 - (1 - k)^4 | arriving moves, crane down, snap-to-subject |
| inExpo / outExpo | 2^(10k-10) | whip pans |
| log-distance | d = d0 * (d1/d0)^e(k) | any zoom or dolly covering more than 3x distance: equal ratios per time feel steady |
| critically damped spring | x'' = -w^2 (x - x*) - 2w x' | follow-cams, look-at targets lagging a subject |

### 3D rig essentials

- Separate **position** and **look-at target**, animate both, and ease the target slightly earlier (4-6 frames) than the position: the eye leads.
- Dolly in log space for large distance changes.
- Orbit around the target with fixed height; 60-120 deg per shot is plenty.
- Dolly zoom: keep `tan(fov/2) x distance` constant.
- Keep the horizon level unless the roll is the point (max 3 deg for unease).
- Code: `references/camera-rigs.md`; demo: `templates/camera-demo.html` (Three.js, `?aspect=9:16`, `?hud=0` for a clean plate).

### AI video camera language

Name one move, its direction, its speed and its end frame: "slow push-in from a wide shot to a close-up of the lighthouse lamp over 4 seconds, camera level, ends centred". Avoid stacking moves; models blend them into drift. Add "locked-off camera" when you need a hold.

## Quality checklist

- [ ] Every move has a written motivation in the shot list.
- [ ] No two consecutive shots use the same move unless it is a deliberate pattern.
- [ ] Moves start and end on composed frames; end frames hold at least 0.8 s.
- [ ] Subject stays inside the safe area in both aspects for the whole move.
- [ ] Log-distance easing used for zooms over 3x.
- [ ] Cuts land on speech onsets or beats (within 2 frames).
- [ ] No more than one dolly zoom and one whip-pan cluster per film unless the style calls for it.
- [ ] Camera values are pure functions of t (no unseeded noise).
- [ ] Text over moving backgrounds has a scrim or a locked area.

## Common mistakes

- Constant slow zoom on everything ("Ken Burns fatigue"): viewers stop noticing, and holds lose power.
- Linear easing on start/stop moves (mechanical jolts).
- Zooming the FOV when the story needs a dolly: FOV zoom flattens; dolly changes perspective.
- Orbiting text or flat 2D objects (they collapse edge-on).
- Moving the camera and the subject in the same direction at the same speed (nothing appears to move).
- Reusing the 16:9 camera for 9:16 and cropping the subject.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Push-in feels slow then sudden | use log-distance easing |
| Move feels floaty | shorten by 20 %, use outQuart arrival, add a hold |
| Seasick orbit | reduce angle to 60-90 deg, raise duration, keep horizon level |
| Parallax looks like sliding cards | add a dark foreground layer, increase depth spread |
| Subject cropped in 9:16 | widen vertical FOV (about 2.2x tan) or pull the camera back 30-40 % |
| Cut feels jumpy | cut on action or on the first syllable; match screen position of the subject |
| Three.js page renders black in headless capture | the WebGL context needs SwiftShader or a GPU; pass ANGLE/SwiftShader flags, run outside a restrictive sandbox |

## Works with

- `storyboard-shot-planning`: receives the shot list; returns the filled camera column.
- `walk-cycle-character-motion`: gait speed drives track speed.
- `deterministic-canvas-engine`, `video-assembly-render`: render and assemble.
- `kinetic-typography-style`: camera punches synced to type hits.
- `ai-video-model-prompting`: camera language for model prompts.
- `fern-style`, `branch-education-cutaway-style`, `astrum-space-cinematic-style`, `scale-comparison-3d-style`, `history-3d-reconstruction-style`, `apple-keynote-product-style`, `vox-style`, `johnny-harris-style`, `cinematic-documentary-playbook`: style and playbook skills that apply these moves.
