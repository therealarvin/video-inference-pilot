# Five-second text-to-video pilot

[Watch the harbor and pottery comparisons](https://therealarvin.github.io/video-inference-pilot/).

On one NVIDIA A100 80 GB, our implementation of FastVideo’s published three-step FastWan generated 121 frames at 1280 × 704 in a median of 36.31 seconds across two prompts. The full 50-step Wan 2.2 TI2V-5B reference took 377.12 seconds. That is a 10.39× speedup for switching model weights and inference procedure together. The incremental speedup of our serving implementation over stock FastWan remains unmeasured.

| Prompt | Seed | FastWan, 3 transformer calls | Full Wan, 100 transformer calls |
|---|---:|---:|---:|
| Sailboat passing a buoy | 5290 | 36.36 s | 377.07 s |
| Potter shaping a bowl | 62413 | 36.27 s | 377.17 s |

Each pair used the same initial noise, dimensions, prompt and seed. Each arm ran once per prompt after warmup, with the order reversed for pottery. The clock includes prompt encoding, denoising, video decoding and the return of RGB frames to CPU. Model loading, queueing, MP4 encoding and download fall outside the reported times.

In the harbor comparison, FastWan renders a visible wake and water reflections, with a cropped sail and shifting buoys. The potter prompt asks for a bowl that grows taller as the hands shape it. Both clips struggle with that change. These two cases are a pilot and have no independent leaderboard score.

FastVideo trained the distilled checkpoint on the Wan team’s base. Both checkpoints list Apache 2.0. [FastWan model card](https://huggingface.co/FastVideo/FastWan2.2-TI2V-5B-FullAttn-Diffusers) · [Wan 2.2 model card](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B-Diffusers)
