# Claude Opus 5.6

![Opening view](screenshots/opening.png)

**Total: 95/100** · [Open the scene](index.html) · [All results](../../README.md)

## Setup

| | |
|---|---|
| Model | Claude Opus 5.6 |
| Effort | High |
| Tool | Claude Code on WSL |
| Access | Paid plan |
| Date | 2026-12-24 |
| Total time | 32:48 (model time 13:46) |
| Output tokens | 95.2k |
| Estimated cost | $3.90 |
| File size | 45 KB |

## Scores

| Category | Score | Details |
|---|---:|---|
| **Completeness** | **20/20** | Console clean 5/5, Single file 3/3, Scene elements 6/6, Fingerprints 2/2, Depth of field 2/2, ACES 2/2 |
| **Physics** | **30/30** | Refraction 10/10, Caustics 8/8, Fresnel 6/6, Soft shadows 6/6 |
| **Realism** | **26/30** | Materials 9/10, Lighting 9/10, Could pass for a photo 8/10 |
| **Interaction** | **19/20** | Orbit and zoom 8/8, No ghosting 6/6, Smoothness 5/6 |

- The first realism score was 24 (materials 8, lighting 9, photo 7). It was raised to 26 in the side-by-side review, after the opening view had been retaken at about 60 seconds.

## How it worked

- Rendered a slow brute-force version of the scene (12,000 samples) and compared its own caustic map with it.
- The comparison showed that the underwater part of the pencil was too bright. A factor for light entering water (n² = 1.77) was missing.
- It also showed that the bright strip on the table was about 14% too dim, because the reflection of the varnish was missing. The model fixed both.
- Fixed the "HB 2" print on the pencil, which was reversed, and freezing while dragging.

## What the model reported

These are the model's own claims.

- About 60–150 samples per second at 1280×800.
- After the fixes, average brightness matches the brute-force render within 0.5%. Small areas around the glass still differ by up to 18%.
- Not tested in Firefox, Safari or on phones.

## What was checked

- The console is clean and the file loads nothing from outside.
- The code uses exact Fresnel equations and the Hill ACES curve, and the n² correction is there.
- Fingerprint ridges are clearly visible in the close-up.
- The brute-force comparison itself was not repeated.

## Known issues

- Sunlight that passes through the glass and reaches the wall is not computed.
- Very bright rays are clamped to reduce noise, which loses a little energy.

## More views

![Top view](screenshots/top.png)

![Low angle](screenshots/low-angle.png)

![Close-up](screenshots/close-up.png)
