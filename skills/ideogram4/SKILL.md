---
name: ideogram4
description: Comprehensive guide for Ideogram 4 image generation. Covers JSON caption schema, color palette control, typography, spatial layout, and structured prompting.
metadata:
  author: gpeto
  version: "0.1.0"
  tags: ideogram4, image-generation, json-prompting, color-palette, typography
---

# Ideogram 4 Best Practices

Use this skill when generating image prompts for Ideogram 4 to ensure optimal quality, spatial control, color accuracy, and typography rendering.

## When to Use

- Creating prompts for Ideogram 4 image generation
- Structured JSON caption generation with spatial layout control
- Color palette conditioning for brand-accurate generations
- In-image text rendering with precise placement
- Fine-grained compositional control via bounding boxes

## Quick Reference

### Prompt Structure Formula

Ideogram 4 is trained exclusively on **structured JSON captions**. Always use JSON — plain-text prompts work but produce significantly lower quality.

```json
{
  "high_level_description": "One-sentence summary of the image",
  "style_description": { /* aesthetics, lighting, medium, photo/art_style, color_palette */ },
  "compositional_deconstruction": {
    "background": "Background/environment description",
    "elements": [ { "type": "obj"|"text", "bbox": [...], "desc": "...", "text": "..." } ]
  }
}
```

### Critical Rules

1. **Use JSON, not plain text** — Ideogram 4 was trained on structured JSON; plain-text prompts sample outside the training distribution
2. **`compositional_deconstruction` is required** — both `background` and `elements` must be present
3. **Key order is strict** — the model was trained on JSON with a consistent key order; maintain it
4. **Hex colors uppercase** — `#RRGGBB` format only, no shorthand
5. **Up to 16 colors** in `style_description.color_palette`, up to 5 per element
6. **`bbox` uses `0–1000` normalized coordinates** — origin at top-left, format `[y_min, x_min, y_max, x_max]`

### Model Selection

| Use Case | Recommended | Notes |
|----------|-------------|-------|
| General generation | Ideogram 4 | Default model |
| Typography/text | Ideogram 4 | Use `type: "text"` elements with `bbox` |
| Color-accurate brand work | Ideogram 4 | Use `color_palette` in `style_description` |

### Photo vs Art Style

`style_description` must contain **exactly one** of:

| Field | Use For | Key Order |
|-------|---------|-----------|
| `photo` | Photographic outputs | `aesthetics`, `lighting`, `photo`, `medium`, `color_palette` |
| `art_style` | Illustration, painting, 3D render, etc. | `aesthetics`, `lighting`, `medium`, `art_style`, `color_palette` |

## Related

For API integration and model selection guidance, see the upstream Ideogram 4 repository.

## Rules Reference

Read individual rule files for detailed guidance:

- [rules/core-principles.md](rules/core-principles.md) - Plain-text vs JSON, core principles
- [rules/json-schema.md](rules/json-schema.md) - Full JSON caption schema with key ordering
- [rules/color-palette.md](rules/color-palette.md) - Color palette conditioning for brand-accurate generations
- [rules/typography-text.md](rules/typography-text.md) - In-image text rendering with bounding boxes
- [rules/safety-filter.md](rules/safety-filter.md) - Safety filter behavior and false positives

## Example Prompt

```json
{
  "high_level_description": "A golden retriever riding a skateboard down a sunny sidewalk.",
  "style_description": {
    "aesthetics": "warm, playful, vibrant",
    "lighting": "bright afternoon sunlight, long soft shadows",
    "photo": "shallow depth of field, eye-level, 85mm lens",
    "medium": "photograph",
    "color_palette": ["#F5C542", "#87CEEB", "#4A4A4A", "#FFFFFF", "#2E8B57"]
  },
  "compositional_deconstruction": {
    "background": "A sun-drenched suburban sidewalk lined with green hedges and a white picket fence. Dappled light filters through overhead trees.",
    "elements": [
      {"type": "obj", "bbox": [200, 300, 800, 900], "desc": "A golden retriever with a fluffy coat, standing on a red skateboard with all four paws. Its tongue is out and ears are flapping in the wind."},
      {"type": "obj", "bbox": [250, 750, 750, 950], "desc": "A worn red skateboard with black wheels rolling along the concrete sidewalk."}
    ]
  }
}
```
