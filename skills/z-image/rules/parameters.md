---
name: parameters
description: Steps, resolution, seed, and CFG settings for Z-Image Turbo
---

# Z-Image Turbo Parameters

Z-Image Turbo is a few-step distilled model with specific parameter defaults. Understanding these prevents wasted effort on sliders that don't help.

## Guidance Scale (CFG)

**Set to 0.** Z-Image Turbo does not use classifier-free guidance at inference.

- `guidance_scale = 0.0` is the official recommendation for best quality
- CFG sliders above 0 won't help in the official pipeline
- Some third-party workflows (custom ComfyUI graphs) may re-introduce guidance, but assume it has no effect unless you know the workflow does something custom

## Negative Prompts

**Ignored entirely.** The official pipeline does not use `negative_prompt`.

> "Unlike traditional diffusion models, this model does not use negative prompts at all." – Z-Image authors

When your UI shows a "negative prompt" box for Z-Image Turbo, that box is cosplay — it won't change the image unless the UI is doing some custom hack.

**Put all important constraints in the positive prompt.**

## Steps

The official example uses 9 steps (8 effective). Turbo is designed to work well with very few steps.

| Steps | When to Use |
|-------|-------------|
| 8–12 | Default range, good quality/speed balance |
| 13–20 | Only if you see obvious noise |
| 20+ | Rarely needed, diminishing returns |

## Resolution

| Resolution | When to Use |
|------------|-------------|
| 1024x1024 | Native demo size, best quality |
| 768x768 | Good quality, faster |
| 512x512 | Drafts, iteration |

## Seed

| Strategy | When to Use |
|----------|-------------|
| Fix a seed | Iterating your prompt — you see prompt differences instead of random noise |
| Randomize seed | Exploring variety with the same prompt |

## Text Length

- Default max text length: **512 tokens**
- Can be raised to **1024 tokens** for very long prompts
- Practical sweet spot: **80–250 words** of clear, structured description
