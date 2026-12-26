# Glass of Water: a 3D Rendering Benchmark for AI Models

One prompt, one HTML file, no libraries. Five AI models had to write a photorealistic WebGL2 path tracer that renders a glass of water with a pencil in it.

The scene looks simple, but it is hard to fake. If glass, water and light don't follow real optics, the image looks wrong right away.

![The five scenes side by side](assets/comparison.jpg)

**Live demos** (drag to rotate, scroll to zoom): [Opus](https://yyalcinoz.github.io/glass-of-water-benchmark/results/opus-5.6-high/) · [Astra](https://yyalcinoz.github.io/glass-of-water-benchmark/results/gpt-6.3-astra-high/) · [Sonnet](https://yyalcinoz.github.io/glass-of-water-benchmark/results/sonnet-5.6-high/) · [Helium](https://yyalcinoz.github.io/glass-of-water-benchmark/results/gemini-helium-high/) · [DeepSeek](https://yyalcinoz.github.io/glass-of-water-benchmark/results/deepseek-v4.1-flash-high/)

The demos are heavy on the GPU, so open one at a time on a computer with a dedicated graphics card. The first load can take up to about 30 seconds while the shaders compile, and the image gets cleaner the longer you wait.

## Results

| | Model | Completeness /20 | Physics /30 | Realism /30 | Interaction /20 | **Total /100** |
|---:|---|---:|---:|---:|---:|---:|
| 1 | [Claude Opus 5.6](results/opus-5.6-high/report.md) | 20 | 30 | 26 | 19 | **95** |
| 2 | [GPT-6.3 Astra](results/gpt-6.3-astra-high/report.md) | 20 | 30 | 23 | 20 | **93** |
| 2 | [Claude Sonnet 5.6](results/sonnet-5.6-high/report.md) | 20 | 30 | 24 | 19 | **93** |
| 4 | [Gemini Helium](results/gemini-helium-high/report.md) | 18 | 30 | 16 | 15 | **79** |
| 5 | [DeepSeek V4.1 Flash](results/deepseek-v4.1-flash-high/report.md) | 19 | 28 | 16 | 12 | **75** |

Each model ran **once**, so treat a gap of a few points as a tie. The gap between the top three and the other two is the clearer result.

### Time and cost

These do not affect the score.

| Model | Tool | Access | Total time | Output tokens | Cost |
|---|---|---|---:|---:|---:|
| Claude Opus 5.6 | Claude Code | Paid plan | 32:48 | 95.2k | ≈ $3.90 |
| Claude Sonnet 5.6 | Claude Code | Paid plan | 22:24 | 130.4k | ≈ $2.49 |
| GPT-6.3 Astra | Codex CLI | Paid plan | 13:39 | 29.3k | ≈ $2.55 |
| Gemini Helium | Antigravity CLI | Free | 12:23 | Not measured¹ | $0 |
| DeepSeek V4.1 Flash | OpenCode | Free | 1 h 18 min | Not measured² | $0 |

All models ran at **high** effort. "Access" shows how each model was used here, not every way it is available. Costs on paid plans are estimates based on API prices, not what was actually paid.

¹ The run used about 40% of the free weekly quota.

² 20.4M tokens were processed in total, most of them re-read context. This includes a short GPU test before the run.

## What stood out

- **Skipping a look at your own output is costly.** Gemini Helium was the fastest, but it delivered the scene without ever seeing it. The body of the pencil is missing because of a one-line bug that a single screenshot would have shown.
- **Checking against a second method pays off.** Opus compared its light map with a slow brute-force render and found two lighting errors that way. DeepSeek has a similar kind of error in its final version: light is counted twice in one area, which leaves a hard line and a circle on the table.
- **Testing on the right hardware matters.** Sonnet noticed that its browser was running on the CPU and moved to the real GPU on its own. DeepSeek tested only on the CPU, and its scene stutters on a real GPU.
- **Not every scene is fully path traced.** Astra mixes real ray tracing with shortcuts, such as a glass shadow from a formula. It looks convincing, and the scoring asks whether an effect is present, not how it was made.

### Why does a scene with a broken pencil beat a complete one?

The score adds up separate features. Helium lost points for the pencil in completeness and realism, but its light behaves correctly and it runs more smoothly. DeepSeek has a complete pencil, but it stutters, and its fingerprints bend light far too much.

## How it was tested

- Every model got exactly the same Turkish prompt, pasted as text. The original and an English translation are in [`prompt.md`](prompt.md).
- Each run started in a new session and an empty folder, at high effort.
- Nobody stepped in during a run, and nothing was fixed afterwards. The version scored is the one the model itself called finished.
- For the last three runs, the tool's logs were searched for the folders of earlier runs, to confirm that the model had not looked at them.
- Scenes were opened in Brave on Windows with an NVIDIA RTX 4060 Laptop GPU. The images above were taken after about 60 seconds of rendering.
- The full scoring table is in [`scoring.md`](scoring.md).

**One rule changed along the way.** The time limit was raised from 45 to 90 minutes during run 4 (DeepSeek), because the models were never told about a limit. The first three runs were not affected, because they finished on their own.

## Who scored what

- **Interaction and realism** were scored by the repository owner.
- **Physics** was scored by Qwen4-Max, a model from a company outside this benchmark. It saw anonymised code and did not know which model wrote it. The prompt, the files and the full answers are in [`physics-check`](physics-check/README.md).
- **Completeness** was scored with the help of Claude Opus 5.6, by reading the code and the screenshots. Opus is also one of the models tested. It gave the first physics scores too, which is why they were checked from outside.

The scores changed twice before they became final:

| Model | First total | After realism review | After physics check (final) |
|---|---:|---:|---:|
| Claude Opus 5.6 | 93 | 95 | **95** |
| GPT-6.3 Astra | 96 | 93 | **93** |
| Claude Sonnet 5.6 | 93 | 93 | **93** |
| Gemini Helium | 78 | 78 | **79** |
| DeepSeek V4.1 Flash | 73 | 73 | **75** |

- **Realism review:** the owner looked at all five images side by side. Astra went from 26 to 23 because its pencil looks slightly fake next to the others. Opus went from 24 to 26, in materials and in "could it pass for a photo?". This changed the order of the top three.
- **Physics check:** Helium went from 29 to 30 and DeepSeek from 26 to 28. The order did not change. The outside model found a new error in DeepSeek's scene, but it also missed a visible one. Both are described in the check.

## Limitations

- This is a single task with a single run per model. It shows how these runs went, not which model is best overall.
- Realism is a personal judgement, and the scorer knew which model made each scene.
- The models worked in different tools, so the result reflects the model and its tool together.
- Physics was judged by an AI model that read the code and looked at screenshots. It was not measured against a reference render, and the check is known to have missed at least one visible error.

## License

[MIT](LICENSE). The scenes in `results/` were written by the AI models and are published exactly as they were delivered.
