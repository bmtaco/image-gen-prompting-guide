---
name: quality-fixes
description: Fixing common artifacts: hands, blur, noise, clutter, watermarks via in-prompt phrasing
---

# Quality Fixes

Traditional negative prompts are often used to remove artifacts: extra fingers, blur, weird eyes, etc. With Z-Image Turbo, embed that logic into the positive prompt.

Add these phrases near the **end** of your prompt, after the main scene description.

## Hands & Limbs

| Problem | Phrase |
|---------|--------|
| Extra fingers | `natural hands and fingers, no extra fingers` |
| Weird hands | `correct human anatomy, well-formed hands` |
| Extra limbs | `no extra limbs or fingers` |

### Example
```
... a woman playing piano, focused expression, correct human anatomy,
natural hands on the keys, no extra limbs or fingers...
```

## Blur & Noise

| Problem | Phrase |
|---------|--------|
| Out-of-focus subject | `sharp focus on the subject` |
| Motion blur | `no motion blur` |
| Grainy/noisy image | `clean detailed image, no grainy noise` |

### Example
```
... portrait photography, sharp focus on the subject, clean detailed image,
no motion blur, no grainy noise...
```

## Background Clutter

| Problem | Phrase |
|---------|--------|
| Busy background | `simple, uncluttered background` |
| Distracting elements | `nothing distracting behind the subject` |
| Too much detail | `plain studio background` |

### Example
```
... environmental portrait, soft blurred background, simple uncluttered
background, nothing distracting behind the subject...
```

## Logos, Watermarks & Stray Text

| Problem | Phrase |
|---------|--------|
| Brand logos | `no logos, no branding, no company logos` |
| Watermarks | `no watermark` |
| Random text | `no text, no UI elements` |

### Example
```
... product photography, 4K resolution look, extremely sharp details,
no hands, no people, no text, no logos, no watermark, plain white background.
```

## Lens Distortion

| Problem | Phrase |
|---------|--------|
| Fisheye effect | `no fisheye effect, no lens distortion` |
| Overly wide distortion | `natural perspective, no barrel distortion` |

## Quick Reference: All Quality Phrases

```
correct human anatomy, natural hands and fingers, no extra limbs or fingers,
sharp focus on the subject, clean detailed image, no motion blur, no grainy
noise, simple uncluttered background, nothing distracting behind the subject,
no text, no watermark, no logos, no lens distortion, no fisheye effect
```

Append these near the end of your prompt. The model's strong instruction-following tends to respect them even without classifier-free guidance.
