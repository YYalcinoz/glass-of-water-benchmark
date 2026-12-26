# Scoring

| Category | What is checked | Points |
|---|---|---:|
| **Completeness (20)** | Opens without console errors | 5 |
| | Single file, no external assets | 3 |
| | Glass, water, pencil, table and window light match the prompt | 6 |
| | Fingerprints on the glass | 2 |
| | Depth of field | 2 |
| | ACES tone mapping | 2 |
| **Physics (30)** | Refraction: the pencil bends at the waterline | 10 |
| | Caustics: the glass focuses light on the table | 8 |
| | Fresnel: reflections get stronger towards the edges of the glass | 6 |
| | Soft shadows | 6 |
| **Realism (30)** | Materials: glass, water, wood, pencil | 10 |
| | Lighting | 10 |
| | Could it pass for a photo? | 10 |
| **Interaction (20)** | Orbit and zoom | 8 |
| | No ghost of the old view after the camera moves | 6 |
| | Smoothness | 6 |
| **Total** | | **100** |

## Notes

- **Physics** asks whether an effect is present and free of visible errors. It does not reward one method over another. The official scores come from an [outside model](physics-check/README.md).
- **Realism** uses this scale: 3 = "immediately computer graphics", 5 = "good game graphics", 8 = "looked like a photo at first glance", 10 = "can't tell even when looking carefully".
- Extras that the prompt did not ask for earn no points.
- Time and cost are reported separately and do not affect the score.
- What a model says about its own work is kept apart from what was checked.
