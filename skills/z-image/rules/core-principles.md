---
name: core-principles
description: Universal prompting principles that apply to all Z-Image Turbo generations
---

# Core Z-Image Turbo Prompting Principles

These principles apply to all Z-Image Turbo generations and form the foundation of effective prompting.

## 1. Positive Descriptions Only

Z-Image Turbo does NOT support negative prompts. The official pipeline ignores `negative_prompt` and uses `guidance_scale = 0`. Always describe what you WANT.

### Wrong Approach
```
a portrait of a woman, no glasses, no hat, no makeup, plain background
```

### Correct Approach
```
a portrait of a woman with a bare head, visible eyes, clear face,
plain studio background
```

All constraints — clothing, safety, artifacts, style — must be encoded in the positive prompt.

## 2. The Model Thinks Differently

Z-Image Turbo is a 6B single-stream diffusion transformer (S3-DiT) with few-step distillation (~8 actual steps). Key implications:

- Text and image tokens are processed together in one sequence
- It is optimized for fast, instruction-following generation
- It responds strongly to structured, camera-style prompts
- Classifier-free guidance is not used at inference

Think of it as a very obedient camera crew: **if you don't say it, it's allowed. If you say it vaguely, it will improvise.**

## 3. Prompt Structure Formula

Build prompts using this four-part structure:

```
[Subject + Context] + [Lighting + Time of Day] + [Camera + Composition] + [Film Stock + Color Grade] + [Safety/Quality Constraints]
```

### Example

```
A bearded man in his 50s wearing a vintage leather apron, working at a
wooden workbench (subject + context)

Soft natural light streams through large windows, creating long shadows
across the workspace (lighting + time)

Shot on a 50mm lens with medium depth of field, wide shot framing the
man and his environment (camera + composition)

Shot on Fujifilm Superia with warm color grading and rich shadow detail
(film stock + color grade)

No logos, no text, no watermark, safe for work (constraints)
```

## 4. Specificity Over Adjectives

Z-Image doesn't need cheerleading. It needs specifics.

### Vague (Poor Results)
```
a beautiful, gorgeous, stunning woman in an incredible setting with
spectacular lighting
```

### Specific (Excellent Results)
```
A woman with striking features, wearing a tailored suit, shot in studio
lighting with shallow depth of field
```

"Striking" describes visible characteristics. "Tailored suit" beats "incredible clothing."

## 5. Word Order Matters

Z-Image prioritizes elements that appear earlier in the prompt. Front-load important elements.

### Less Effective
```
A forest background with soft lighting where a knight in shining armor stands
```

### More Effective
```
A knight in shining armor stands in a forest, soft dappled lighting filtering
through the canopy
```

## 6. Prompt Length

Z-Image Turbo handles fairly long, detailed prompts (default max 512 tokens, up to 1024).

- **Sweet spot:** 80–250 words of clear, structured description
- **Long + precise = good**
- **Long + poetic/novelistic = often worse**

You can run brief ideas through an LLM prompt-enhancer, but always read and edit the result to remove flourish and add safety constraints.

## 7. Photorealism is the Default

Z-Image is built for photorealism. It is not designed for illustration, concept art, or stylized output. It rewards photographic terminology: lighting direction, material descriptions, lens choices, film stocks.

When you're vague, you're working against the model's strengths.

## 8. Iterative Refinement

Build prompts iteratively:

1. Start with core subject and context
2. Add lighting and time of day
3. Specify camera and composition
4. Include film stock and color grade
5. Append safety/quality constraints
6. Refine based on results — change one element at a time
