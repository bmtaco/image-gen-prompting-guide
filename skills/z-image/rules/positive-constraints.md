---
name: positive-constraints
description: Encoding "what not to generate" as positive constraints since Z-Image ignores negative prompts
---

# Positive Prompt Constraints

Since Z-Image Turbo ignores negative prompts, we use **in-prompt constraints** instead. The goal is to say both what must be there and what must not be there, encoded as positive constraints or "without/avoid" phrases.

## General Pattern

Append a constraint clause at the **end** of your prompt, after you've established the main scene:

```
... realistic photography, 85mm lens, shallow depth of field,
plain studio background, no text, no watermark, no logos, no extra people.
```

Even though the model isn't doing classifier-free guidance, modern text encoders learn that phrases like "no watermark" carry meaning, and Turbo's strong instruction-following tends to respect them.

## Constraint Patterns by Category

### Background & Clutter
- `plain background, not busy or cluttered`
- `simple, uncluttered background`
- `nothing distracting behind the subject`
- `soft blurred background`

### Text & Watermarks
- `no text, no watermark, no logos`
- `no additional text except the title`
- `no random numbers or watermarks`
- `no UI elements, no branding, no company logos`

### Anatomy & Limbs
- `correct human anatomy`
- `natural hands and fingers`
- `no extra limbs or fingers`

### Image Quality
- `sharp focus on the subject`
- `clean detailed image`
- `no motion blur, no grainy noise`
- `no lens distortion, no fisheye effect`

## Where to Place Constraints

Constraints go at the **end** of the prompt. The structure should be:

```
[Main scene description with subject, lighting, camera, style] + [Constraint clauses]
```

The model processes the prompt sequentially, so constraints at the end act as a final polish layer.

## Example: Full Prompt with Constraints

```
A professional woman in her 30s with dark hair, wearing a charcoal gray
blazer and subtle gold jewelry, looking directly at the camera with a
confident expression. Shot during soft studio lighting with a key light
from the left and subtle fill light. Shot on an 85mm portrait lens with
shallow depth of field, close framing of the face and shoulders. Shot on
Kodak Portra 400 with warm, neutral color grading and soft shadows.
Fully clothed, modest professional outfit, no jewelry except a small
necklace, no logos, no text, no watermark, safe for work.
```
