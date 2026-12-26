# Gemini Helium

![Opening view](screenshots/opening.png)

**Total: 79/100** · [Open the scene](index.html) · [All results](../../README.md)

## Setup

| | |
|---|---|
| Model | Gemini Helium |
| Effort | High |
| Tool | Antigravity CLI |
| Access | Free |
| Date | 2026-12-26 |
| Total time | 12:23 |
| Output tokens | Not measured (about 40% of the free weekly quota) |
| Cost | $0 |
| File size | 95 KB |

## Scores

| Category | Score | Details |
|---|---:|---|
| **Completeness** | **18/20** | Console clean 5/5, Single file 3/3, Scene elements 4/6, Fingerprints 2/2, Depth of field 2/2, ACES 2/2 |
| **Physics** | **30/30** | Refraction 10/10, Caustics 8/8, Fresnel 6/6, Soft shadows 6/6 |
| **Realism** | **16/30** | Materials 7/10, Lighting 6/10, Could pass for a photo 3/10 |
| **Interaction** | **15/20** | Orbit and zoom 6/8, No ghosting 6/6, Smoothness 3/6 |

- Scene elements 4/6: the body of the pencil is missing. Only the tip and the floating eraser are visible.
- Physics 30/30: the first pass had given 29, taking off 1 point for red and green noise on the table that never clears. The [outside check](../../physics-check/README.md) did not count it as an error.
- Smoothness 3/6: about 20 frames per second.
- The realism score did not change in the side-by-side review.

## How it worked

- Reported that it had no browser or GPU, so it **never saw its own scene**. Chrome on Windows was available: in a short test before the run, the same model had used it when told to.
- Checked the code statically and simulated the geometry with numbers instead.
- That simulation led it to fix the pencil's position, the framing, and light that was lost at the base of the glass.

## What the model reported

These are the model's own claims.

- Caustics from a photon map with 8,192 photons per frame.
- Slight colour dispersion in glass and water.
- The pencil touches the base and the rim of the glass correctly.

## What was checked

- The console is clean and the file loads nothing from outside.
- The missing pencil is a one-line bug: the cone of the sharpened tip is never cut off, so it keeps widening, and the code treats almost the whole body as being inside the cone and skips it. A one-line test fix, made in a separate copy, brought the pencil back.
- Photons stop after 8.39 million. Each one carries a single colour, so the remaining coloured noise stays.
- Fingerprint ridges are visible in the low-angle view.
- The session logs contain no reference to earlier runs.

## Known issues

- The body of the pencil is missing.
- Permanent coloured noise in the caustics.
- The first opening took about 20 seconds.

## More views

![Top view](screenshots/top.png)

![Low angle](screenshots/low-angle.png)

![Close-up](screenshots/close-up.png)
