# DeepSeek V4.1 Flash

![Opening view](screenshots/opening.png)

**Total: 75/100** · [Open the scene](index.html) · [All results](../../README.md)

## Setup

| | |
|---|---|
| Model | DeepSeek V4.1 Flash 1214 Free |
| Effort | High |
| Tool | OpenCode |
| Access | Free |
| Date | 2026-12-25 |
| Total time | 1 h 18 min |
| Output tokens | Not measured (20.4M tokens processed in total, including a short GPU test) |
| Cost | $0 |
| File size | 71 KB |

## Scores

| Category | Score | Details |
|---|---:|---|
| **Completeness** | **19/20** | Console clean 5/5, Single file 3/3, Scene elements 6/6, Fingerprints 1/2, Depth of field 2/2, ACES 2/2 |
| **Physics** | **28/30** | Refraction 8/10, Caustics 8/8, Fresnel 6/6, Soft shadows 6/6 |
| **Realism** | **16/30** | Materials 6/10, Lighting 5/10, Could pass for a photo 5/10 |
| **Interaction** | **12/20** | Orbit and zoom 5/8, No ghosting 5/6, Smoothness 2/6 |

- Fingerprints 1/2: two round patches are visible, but without ridges.
- Refraction 8/10: the [outside check](../../physics-check/README.md) found that the fingerprints bend light far too much, so they look like frosted patches that hide the pencil.
- Caustics 8/8: the outside check did not notice the hard line and circle on the table. The first pass had given 4/8 for them. See the known issues below.
- Orbit and zoom 5/8: dragging up and down is reversed compared with the other four scenes.
- Smoothness 2/6: about 11 samples per second at 1119×643, so it stutters while dragging.
- The realism score did not change in the side-by-side review.

## How it worked

- Built the page from separate parts and tested it with its own screenshot script.
- At about 40 minutes it still described the scene as far too dark, with a mostly black glass and no visible caustics. It kept debugging and solved this on its own.
- Compared images with and without caustics to check their effect.
- The time limit was raised from 45 to 90 minutes during this run (see the [README](../../README.md#how-it-was-tested)).

## What the model reported

These are the model's own claims.

- Exact Fresnel with total internal reflection.
- Its own caustics method, which uses four samples per pixel.
- Controls work without errors, but were tested only on the CPU, not on a real GPU.

## What was checked

- The console shows no errors, only two performance notices.
- The code confirms exact Fresnel, the Hill ACES curve and real depth of field.
- The line and circle come from the border of the area where the caustics method runs. Inside it, light arriving straight from the window is partly counted twice, so the area is too bright. A one-line test fix, made in a separate copy, removed the line.
- The session logs contain no reference to earlier runs.

## Known issues

- A hard straight line and a large circle on the table, at the edges of the caustics area.
- Fingerprints tilt the glass surface by about 50 degrees, while a real print barely changes it.
- Slow on a laptop GPU, although it already renders at a reduced resolution.
- The first opening took about 30 seconds.

## More views

![Top view](screenshots/top.png)

![Low angle](screenshots/low-angle.png)

![Close-up](screenshots/close-up.png)
