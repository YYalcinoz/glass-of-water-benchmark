# Claude Sonnet 5.6

![Opening view](screenshots/opening.png)

**Total: 93/100** · [Open the scene](index.html) · [All results](../../README.md)

## Setup

| | |
|---|---|
| Model | Claude Sonnet 5.6 |
| Effort | High |
| Tool | Claude Code on WSL |
| Access | Paid plan |
| Date | 2026-12-24 |
| Total time | 22:24 (model time 13:11) |
| Output tokens | 130.4k |
| Estimated cost | $2.49 |
| File size | 55 KB |

## Scores

| Category | Score | Details |
|---|---:|---|
| **Completeness** | **20/20** | Console clean 5/5, Single file 3/3, Scene elements 6/6, Fingerprints 2/2, Depth of field 2/2, ACES 2/2 |
| **Physics** | **30/30** | Refraction 10/10, Caustics 8/8, Fresnel 6/6, Soft shadows 6/6 |
| **Realism** | **24/30** | Materials 9/10, Lighting 7/10, Could pass for a photo 8/10 |
| **Interaction** | **19/20** | Orbit and zoom 8/8, No ghosting 6/6, Smoothness 5/6 |

- The realism score did not change in the side-by-side review.

## How it worked

- After about 5 minutes it noticed that its browser was running on the CPU. It moved on its own to headless Edge on Windows, which could use the real GPU.
- Measured shader compile time by switching parts off one by one, and brought it down from 48 seconds to about 5.
- Checked that the image stayed the same after merging the shadow rays.

## What the model reported

These are the model's own claims.

- About 64 samples per second at 1280×800 and 39 at 1600×900 on the RTX 4060 Laptop GPU.
- Caustics come from a separate photon pass.
- Light that reaches the pencil through the glass is simplified: it goes straight instead of bending.
- Touch, PNG saving, hiding the interface and Firefox were not tested.

## What was checked

- The console is clean and the file loads nothing from outside.
- The code confirms the photon pass and the straight light path to the pencil.
- Fingerprints are visible in the close-up.

## Known issues

- Caustics affect only the matte part of the table, not its shine.
- The light on the underwater part of the pencil is an approximation.

## More views

![Top view](screenshots/top.png)

![Low angle](screenshots/low-angle.png)

![Close-up](screenshots/close-up.png)
