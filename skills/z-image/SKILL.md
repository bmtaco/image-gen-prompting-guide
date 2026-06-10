---
name: z-image
description: Comprehensive guide for Z-Image Turbo image generation. Covers prompting, positive-only constraints, safety guardrails, typography, bilingual prompts, photorealism, and parameter tuning.
metadata:
  author: gpeto
  version: "0.1.0"
  tags: z-image, image-generation, prompting, photorealism, turbo
---

# Z-Image Turbo Best Practices

Use this skill when generating image prompts for Z-Image Turbo to ensure optimal photorealistic quality, safety guardrails, and accurate prompt interpretation.

## When to Use

- Creating prompts for Z-Image Turbo image generation
- Photorealistic portrait, product, architectural, or food photography
- Bilingual (English + Chinese) text rendering
- Safety-constrained generations (modest clothing, no nudity, no stereotypes)
- Quality control (hands, anatomy, artifacts, watermarks)

## Quick Reference

### Prompt Structure Formula

```
[Subject + Context] + [Lighting + Time of Day] + [Camera + Composition] + [Film Stock + Color Grade] + [Safety/Quality Constraints]
```

### Critical Rules

1. **NO negative prompts** - Z-Image Turbo ignores `negative_prompt` and uses `guidance_scale = 0`; encode all constraints in the positive prompt
2. **Be specific** - Vague prompts produce mediocre results; the model rewards specificity and penalizes vagueness
3. **Use natural language** - Descriptive prose with photographic terminology works best
4. **Specify lighting** - Direction, quality, and time of day have the biggest impact
5. **Quote text** - Use quoted strings for in-image text rendering
6. **State safety constraints** - Explicitly specify age, clothing, and SFW clauses since there is no negative prompt to fall back on

## Related

For API integration and model selection guidance, see the upstream model documentation.

## Rules Reference

Read individual rule files for detailed guidance:

- [rules/core-principles.md](rules/core-principles.md) - Universal Z-Image Turbo prompting principles
- [rules/prompt-structure.md](rules/prompt-structure.md) - Four-part prompt structure and templates
- [rules/parameters.md](rules/parameters.md) - Steps, resolution, seed, and CFG
- [rules/positive-constraints.md](rules/positive-constraints.md) - Encoding "what not to generate" as positive constraints
- [rules/safety-guardrails.md](rules/safety-guardrails.md) - Controlling nudity, stereotypes, and unwanted traits
- [rules/typography-text.md](rules/typography-text.md) - Text rendering and bilingual (EN + ZH) prompts
- [rules/quality-fixes.md](rules/quality-fixes.md) - Fixing hands, blur, artifacts, and clutter
- [rules/templates.md](rules/templates.md) - Drop-in prompt templates for common use cases

## Example Prompt

```
A medium-shot portrait of an adult woman in her 30s with medium-length brown hair,
wearing a dark business suit and shirt, fully clothed, modest professional outfit.
Soft diffused daylight from the left, calm confident expression.
Shot on 50mm lens with shallow depth of field, 4K quality.
Plain background, no logos, no text, no watermark, safe for work.
```
