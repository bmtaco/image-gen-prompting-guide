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

### Critical Rules

1. **Use natural language** — Write descriptive prose, not keyword lists
2. **Be specific** — Mention exact colors, materials, positioning, and styles
3. **State what to preserve** — Always specify what should stay unchanged to avoid unwanted drift
4. **One major change at a time** — Chain small edits instead of overloading a single prompt
5. **Front-load importance** — Put the most critical changes first in your prompt
6. **Match existing style** — Reference the source image's style, lighting, and perspective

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
