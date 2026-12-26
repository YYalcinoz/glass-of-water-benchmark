# Outside Physics Check

The first physics scores were given with the help of Claude Opus 5.6, which is also one of the models tested. To remove that conflict, a model from a company outside the benchmark scored the physics again. **Its scores are the official ones.**

| Scene | Model | Refraction /10 | Caustics /8 | Fresnel /6 | Soft shadows /6 | **Official /30** | First pass (Claude) |
|---|---|---:|---:|---:|---:|---:|---:|
| [scene-1](scene-1/answer.md) | Claude Opus 5.6 | 10 | 8 | 6 | 6 | **30** | 30 |
| [scene-2](scene-2/answer.md) | GPT-6.3 Astra | 10 | 8 | 6 | 6 | **30** | 30 |
| [scene-3](scene-3/answer.md) | Gemini Helium | 10 | 8 | 6 | 6 | **30** | 29 |
| [scene-4](scene-4/answer.md) | DeepSeek V4.1 Flash | 8 | 8 | 6 | 6 | **28** | 26 |
| [scene-5](scene-5/answer.md) | Claude Sonnet 5.6 | 10 | 8 | 6 | 6 | **30** | 30 |

## How it was done

- **Reviewer:** Qwen4-Max in Qwen Chat, with thinking turned on, on 26–27 December 2026.
- Each scene was sent in a new chat with the same prompt, [`PROMPT.txt`](PROMPT.txt), and three files: the code and two images.
- Model names, page titles, styles and code comments were removed from the code first. The images were cropped to hide the interface.
- Only the first answer counts. The answers are stored unedited in each `answer.md`.
- The files and the prompt were prepared with the help of Claude Opus 5.6.

**The rule:** the reviewer's score stands, even where the first pass disagrees. It would be corrected only if points were taken off for an error that is not in the code. That did not happen. The rule was proposed before the first answer and confirmed after the third.

## What the reviewer found

- **Fingerprints in scene-4 bend light far too much.** This was new, and it cost 2 points. A separate calculation agrees: the prints tilt the glass surface by about 50 degrees, while a real print barely changes it.
- **The missing pencil body in scene-3.** It pointed to the same line of code as the first pass. This is not a lighting error, so it did not affect the physics score.
- **The shortcuts in scene-2,** such as shadows that come from a formula.

## What the reviewer missed

These errors did not lower the official score. They are listed as known issues in the reports.

- **scene-4:** a hard straight line and a circle on the table. A one-line test fix removed the line, so the error is real, but the reviewer wrote "No visible caustic artifact". The first pass had taken off 4 points for it.
- **scene-3:** red and green noise in the caustics that never clears. The first pass had taken off 1 point for it.
