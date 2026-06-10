---
name: common-pitfalls
description: Common mistakes when using Qwen Image Edit and how to fix them
---

# Common Pitfalls with Qwen Edit

## Vague Instructions

**Bad:**
```
make it look better
```

**Good:**
```
Increase contrast, add warm color grading, and sharpen the details on the subject's face.
```

**Why it matters:** Qwen Edit needs specific direction. Vague prompts produce random-looking changes.

## Overloading a Single Prompt

**Bad:**
```
Change the background to a beach, make the person wear a swimsuit, add sunglasses, add a palm tree, and turn it into a cartoon
```

**Good (chained):**
1. `Replace the background with a tropical beach at sunset`
2. `Change the outfit to a blue swimsuit, keeping the pose`
3. `Add sunglasses to the subject`
4. `Apply a clean cartoon illustration style while preserving the composition`

**Why it matters:** Each edit step compounds errors. Smaller, focused edits produce cleaner results.

## Forgetting to Specify What to Preserve

**Bad:**
```
Change the jacket to red leather
```

**Good:**
```
Change the jacket to red leather. Preserve the subject's face, hairstyle, pose, pants, background, and lighting.
```

**Why it matters:** Without explicit preservation cues, Qwen Edit may drift on unintended elements.

## Using Negative Prompts as Primary Guidance

**Bad:**
```
remove the cup, no distortion, no weird artifacts, don't change anything else
```

**Good:**
```
Remove the coffee cup from the table. Fill the space with the table's wooden surface texture, preserving the surrounding shadows and reflections.
```

**Why it matters:** Positive descriptions ("fill with wooden texture") are more effective than negative constraints ("no distortion"). Use negatives only as short additions for delicate edits.

## Wrong Feature Choice

**Bad (using General Edit for product placement):**
```
Put this product into the scene on the shelf
```

**Good (using Integrate Product):**
```
Blend and integrate the product onto the kitchen shelf with correct perspective, lighting, and shadows matching the scene.
```

**Why it matters:** Each feature is optimized for specific tasks. Using the right feature gives noticeably better results.

## Ignoring Existing Style and Lighting

**Bad:**
```
Add a dog to the image
```

**Good:**
```
Add a golden retriever sitting next to the subject on the couch, matching the warm indoor lighting and photograph style.
```

**Why it matters:** Qwen Edit can generate elements that look pasted in if they don't match the source image's visual language.

## Not Matching Text Style

**Bad:**
```
Change the sign to say "Welcome"
```

**Good:**
```
Change the sign text to "Welcome" in the same hand-painted white font on the dark wood background, keeping the same size and centered alignment.
```

**Why it matters:** Text edits fail when the model doesn't know which font, size, color, and perspective to match.

## Writing Too Long Prompts

**Bad (80+ words with repetitive constraints):**
```
Change the jacket to red leather and keep everything else the same, don't change the face, don't change the hair, don't change the background, don't change the lighting, don't change the pose, don't change the pants, don't change the shoes, keep everything identical except the jacket
```

**Good (30 words):**
```
Change the jacket to red leather. Preserve face, hair, pose, background, lighting, and all other elements.
```

**Why it matters:** Repetitive negatives don't help and can confuse the model. Be concise and specific.

## Trying to Do Too Much in One Shot

**Bad:**
```
Turn this daytime office photo into a nighttime cyberpunk scene with neon lights, change the furniture to futuristic style, add rain on the windows, and make it look like an anime
```

**Good (4 steps):**
1. `Transform the scene to nighttime with city lights visible through the windows`
2. `Add rain streaks on the window glass`
3. `Change the office furniture to sleek futuristic designs with subtle glow accents`
4. `Apply an anime illustration style while preserving the composition`

**Why it matters:** Complex transformations benefit from step-by-step control. Each chained edit builds on the previous result.

## Quick Fix Reference

| Problem | Fix |
| --- | --- |
| Unwanted elements changed | Add explicit "preserve" statement |
| Edits look pasted in | Reference existing style, lighting, perspective |
| Text looks wrong | Specify font family, size, color, alignment |
| Result is chaotic | Break into smaller, sequential edits |
| Wrong style applied | Name the exact style and what to preserve |
| Product looks fake | Mention perspective, shadows, color matching |
| Subject identity changes | Describe face, hair, and clothing to keep |
