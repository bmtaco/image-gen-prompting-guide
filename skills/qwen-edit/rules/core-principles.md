---
name: core-principles
description: Universal prompting principles that apply to all Qwen Image Edit models (2509 & 2511)
---

# Core Qwen Edit Prompting Principles

These principles apply to all Qwen Image Edit models and form the foundation of effective prompting.

## 1. Natural Language Over Keywords

Write prompts as descriptive prose rather than comma-separated tags. Qwen Edit understands full sentences and narrative descriptions.

### Keyword Style (Less Effective)
```
woman, portrait, red dress, studio, professional, 8k, detailed
```

### Prose Style (More Effective)
```
Replace the subject's blue blouse with a red silk dress, maintaining the natural folds and studio lighting. Keep face, hair, and background unchanged.
```

## 2. Prompt Structure Formula

Build prompts using this structure for consistent results:

```
[What to change] + [Specific details] + [What to preserve]
```

### Example

```
Replace the wooden table (what) with a glass surface of the same size and position (details), keeping the chairs, wall color, and lighting exactly as they are (preserve).
```

## 3. Be Specific

Vague prompts produce unpredictable results. Mention exact colors, materials, positioning, and styles.

### Vague (Poor Results)
```
make it look better
```

### Specific (Excellent Results)
```
Change the car's silver paint to glossy black, preserving the reflections on the hood and the wet pavement texture underneath.
```

## 4. Always State What to Preserve

Qwen Edit can drift on unintended elements. Explicitly stating what should stay the same keeps edits focused.

```
Change the season to autumn with falling leaves, but maintain the photorealistic style, the subject's exact pose, and the original lighting direction.
```

## 5. One Major Change at a Time

Don't overload a single edit. Chain 2-3 smaller edits for complex transformations.

### Overloaded (Risky)
```
Change the background to a beach, make the person wear a swimsuit, add sunglasses, and turn it into a painting style
```

### Chained (Reliable)
1. `Replace the background with a tropical beach at sunset`
2. `Change the outfit to a blue one-piece swimsuit, keeping the pose`
3. `Apply a watercolor painting style while preserving the composition`

## 6. Front-Load Importance

Elements that appear earlier in the prompt receive more attention from the model. Put the most critical changes first.

### Less Effective
```
keeping the lighting and background the same, change the jacket to a leather biker style in black
```

### More Effective
```
Change the jacket to a black leather biker style, keeping the lighting, background, and all other elements unchanged.
```

## 7. Use Negative Guidance Sparingly

Qwen Edit responds better to positive descriptions. Instead of saying what NOT to do, describe what TO do.

### Negative (Weaker)
```
remove the text, no distortion, no warped letters
```

### Positive (Stronger)
```
Replace the text area with clean fabric texture that matches the surrounding shirt material
```

That said, short negative phrases like "no distortion" or "leave everything else unchanged" can help for delicate edits.

## 8. Match Existing Style

When editing, reference the source image's existing style, lighting, and perspective to maintain consistency.

```
Add a neon "OPEN" sign to the shop window, matching the existing neon glow and urban night photography style.
```

## 9. Iterative Refinement

Build complex edits through sequential steps:

1. Start with the most impactful change
2. Refine based on results
3. Adjust one element at a time

This approach gives you predictable, high-quality results even for dramatic transformations.
