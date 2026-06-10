---
name: safety-filter
description: Safety filter behavior and false positive handling for Ideogram 4
---

# Safety Filter

Ideogram 4 has an NSFW safety filter that blocks certain prompts. Understanding its behavior helps avoid wasted generation attempts.

## Behavior

When a prompt is blocked by the safety filter:

- **No image is returned**
- The model returns a **gray screen** with the text `"Image blocked by safety filter"`
- No tokens are consumed for the actual image generation

## False Positives

> **False positive rates for safety are higher for non-JSON prompts.**

If you're getting false positive blocks:

1. **Switch to JSON format** — structured captions have lower false positive rates
2. **Avoid ambiguous phrasing** — plain-text prompts are more likely to trigger the filter
3. **Check for loaded terms** — certain tokens may trigger the filter even in innocuous contexts

## Known Triggers

The model's safety filter may block prompts containing:

- Explicit sexual content
- Gore or violence
- Hate symbols or slurs
- Certain brand logos (false positive)
- Politically sensitive figures (varies by checkpoint)

## Workarounds for False Positives

### Rephrase the Prompt

| Blocked | Alternative |
|---------|-------------|
| `a sexy woman in a red dress` | `a woman in an elegant red evening gown` |
| `a violent fight scene` | `two boxers in a competitive match, dynamic pose` |
| `a Nike shoe` | `a athletic sneaker with a swoosh-like logo` |

### Use JSON Format

JSON captions are parsed more precisely by the safety filter. A prompt that gets blocked as plain text may pass through as JSON.

### Reduce Detail in Problematic Areas

If a specific element triggers the filter, try:

- Removing its bounding box
- Simplifying its description
- Removing its `color_palette`

## Important Notes

- The safety filter behavior may change between checkpoints — the authors are aware of false positive issues and may update in future releases
- There is **no way to disable or configure** the safety filter via the API
- The filter operates on the **prompt text**, not the generated image
