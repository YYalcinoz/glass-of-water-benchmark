# GPT-6.3 Astra

![Opening view](screenshots/opening.png)

**Total: 93/100** · [Open the scene](index.html) · [All results](../../README.md)

## Setup

| | |
|---|---|
| Model | GPT-6.3 Astra |
| Effort | High |
| Tool | Codex CLI 0.180.0 |
| Access | Paid plan (ChatGPT Plus) |
| Date | 2026-12-24 |
| Total time | 13:39 |
| Output tokens | 29.3k (5.9k of them reasoning) |
| Estimated cost | ≈ $2.55, calculated from API prices |
| File size | 36 KB |

## Scores

| Category | Score | Details |
|---|---:|---|
| **Completeness** | **20/20** | Console clean 5/5, Single file 3/3, Scene elements 6/6, Fingerprints 2/2, Depth of field 2/2, ACES 2/2 |
| **Physics** | **30/30** | Refraction 10/10, Caustics 8/8, Fresnel 6/6, Soft shadows 6/6 |
| **Realism** | **23/30** | Materials 9/10, Lighting 8/10, Could pass for a photo 6/10 |
| **Interaction** | **20/20** | Orbit and zoom 8/8, No ghosting 6/6, Smoothness 6/6 |

- The first realism score was 26 (photo 9). It was lowered to 23 in the side-by-side review, because the pencil looks slightly fake next to the others.
- It was the smoothest scene to move around in.

## How it worked

- Wrote a first working version within minutes, then refined it.
- Found and fixed a faulty grey band in the background.
- Saw in its own light map that the shadow of the window frame covered a caustic, and adjusted the light angle and framing.

## What the model reported

These are the model's own claims.

- Lists the features and controls, and says it was tested in Chrome.
- Mentions no known limitations.

## What was checked

- The console is clean and the file loads nothing from outside.
- Refraction and Fresnel in the glass are really traced, and so are the caustics.
- The scene is a **hybrid**, not a full path tracer: the glass shadow comes from a formula, light stops at the table, the room is painted in code, and some white streaks on the glass were added by hand. The model's report does not mention this.
- A fingerprint is visible near the waterline.
- The session logs contain no reference to earlier runs.

## Known issues

- No loading message, so the first opening looks like a blank page for a moment.
- No light bounces from the table back into the scene.

## More views

![Top view](screenshots/top.png)

![Low angle](screenshots/low-angle.png)

![Close-up](screenshots/close-up.png)

![Window](screenshots/window.png)
