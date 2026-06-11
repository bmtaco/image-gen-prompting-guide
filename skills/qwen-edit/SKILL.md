---
name: qwen-edit
description: Comprehensive guide for Qwen Image Edit models (2509 & 2511). Covers all 9 editing features, prompt patterns, controlled editing, text manipulation, identity preservation, and model-specific best practices for precise image editing.
metadata:
  author: gpeto
  version: "0.1.0"
  tags: qwen-edit, image-editing, i2i, qwen-image-edit-2509, qwen-image-edit-2511
---

# Qwen Image Edit Best Practices

Use this skill when editing images with Qwen Image Edit models (2509 or 2511) to ensure precise, high-quality results.

## When to Use

- Editing existing images with natural language prompts
- Replacing or modifying specific elements in a photo
- Text editing on signs, labels, posters, or packaging
- Style transfer while preserving structure
- Product placement and e-commerce editing
- Portrait and face editing
- Background replacement or scene changes
- Object removal and cleanup
- Apparel and design editing

## Quick Reference

### The 9 Features

| Feature | Input | Best For |
| --- | --- | --- |
| **General Edit** | 1-3 images | Overall changes, style transfer, color correction |
| **Add Background** | 1-2 images | Scene creation, product photography, portraits |
| **Remove Element** | 1 image | Object removal, cleaning photos, composition fixes |
| **Integrate Product** | 2-3 images | Product placement in scenes, e-commerce |
| **Shirt Design** | 1-2 images | Custom apparel, fashion mockups |
| **Face to Full Portrait** | 1 image | Portrait completion, headshots |
| **Group Photo** | 2+ images | Group compositions, family/team photos |
| **Next Scene** | 1-2 images | Storytelling, storyboards, sequential frames |
| **Remove Lighting** | 1 image | Lighting correction, shadow removal |

Default to **General Edit** when unsure — it covers the broadest range of tasks.

### Prompt Structure Formula

```
[What to change] + [Specific details] + [What to preserve]
```

### Model-Specific Rules

1. **Use natural language** — Write descriptive prose, not keyword lists. Qwen Edit understands full sentences and narrative descriptions.
2. **Be specific** — Mention exact colors, materials, positioning, and styles. Vague prompts produce random-looking changes.
3. **Always state what to preserve** — Without explicit preservation cues, Qwen Edit may drift on unintended elements.
4. **One major change at a time** — Each edit step compounds errors. Chain 2-3 smaller edits for complex transformations.
5. **Front-load importance** — Elements that appear earlier in the prompt receive more attention from the model.
6. **Positive descriptions > negative constraints** — Say "fill with wooden texture" not "no distortion". Use negatives only as short additions for delicate edits.
7. **Match existing style** — Reference the source image's style, lighting, and perspective to avoid pasted-in results.

### Prompt Length Guidelines

| Edit Type | Word Count |
|---|---|
| Simple (color swap, object removal) | 10-20 words |
| Moderate (clothing change, text edit) | 20-40 words |
| Complex (style transfer, scene changes) | 30-60 words |
| Too long (70+ words) | Break into steps |

### Feature + Prompt Alignment

| Task | Best Feature | Prompt Focus |
| --- | --- | --- |
| Change one object's color | General Edit | Be specific about the new color and material |
| Remove a person | Remove Element | Describe what to fill the gap with |
| New background | Add Background | Specify the new scene + what to preserve |
| Product in scene | Integrate Product | Mention perspective, lighting match, shadows |
| Design on shirt | Shirt Design | Describe the design + how it should wrap |
| Face to full body | Face to Full Portrait | Describe the complete scene including clothing |
| Multiple people together | Group Photo | Specify arrangement and background |
| Next story frame | Next Scene | Describe the narrative progression |
| Fix harsh shadows | Remove Lighting | Specify the desired lighting mood |

## Related

For API integration and model selection, see the official [Qwen Image documentation](https://qwen-image.org).

## Rules Reference

Read individual rule files for detailed guidance:

- [rules/core-principles.md](rules/core-principles.md) - Universal Qwen Edit prompting principles
- [rules/feature-guide.md](rules/feature-guide.md) - All 9 features: when to use each, examples
- [rules/prompt-patterns.md](rules/prompt-patterns.md) - Text edits, object changes, style transfer, character control
- [rules/controlled-editing.md](rules/controlled-editing.md) - Preservation strategies, scope control, iterative editing
- [rules/common-pitfalls.md](rules/common-pitfalls.md) - What to avoid and how to fix it

## Example Prompts

```
Replace the sign text with "GRAND OPENING". Keep original font, size, color, and perspective. Do not alter background or signboard.
```

```
Remove the coffee cup from the table. Keep shadows, reflections, and table texture consistent.
```

```
Turn the jacket into red leather. Preserve folds, stitching, and lighting.
```

```
Replace the cluttered background with a clean white studio backdrop, maintaining the product positioning and lighting.
```

```
Blend and integrate the product into the background with correct perspective and lighting.
```

```
Within the red box, replace the lower component of the character with "旨". Match stroke thickness and calligraphy style. Leave everything else unchanged.
```

```
Re-render this scene in a Studio Ghibli art style. Preserve character identity, clothing, and layout.
```

```
Relight the scene with a warm key light from the right and cool rim light from the back. Keep pose and background unchanged.
```
