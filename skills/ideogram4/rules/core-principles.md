---
name: core-principles
description: Plain-text vs JSON prompting for Ideogram 4 and universal principles
---

# Core Ideogram 4 Principles

Ideogram 4 is trained exclusively on **structured JSON captions**. This is the single most important thing to understand about prompting this model.

## JSON vs Plain-Text Prompts

### Plain-Text Prompts Work (But Are Suboptimal)

You can pass plain-text prompts directly to the model and it will generate images:

```
a golden retriever on a skateboard
```

However, providing a JSON object that follows the caption schema gives **significantly better results**, especially for:

- Controllability
- Spatial layout
- Style fidelity
- Color accuracy
- Typography rendering

### JSON Prompts Are the Training Distribution

Ideogram 4 was trained on structured JSON captions. Using plain text means the model samples **outside its training distribution** — you're asking it to do something it wasn't optimized for.

> Treat the schema in this skill as the format the [`CaptionVerifier`](../src/ideogram4/caption_verifier.py) checks against. Deviating from the schema is allowed, but you're sampling outside the training distribution.

## The Three-Part JSON Structure

Every Ideogram 4 prompt has three top-level fields:

```json
{
  "high_level_description": "...",
  "style_description": { ... },
  "compositional_deconstruction": { ... }
}
```

| Field | Required | Purpose |
|-------|----------|---------|
| `high_level_description` | Optional (strongly recommended) | One- or two-sentence summary of the entire image |
| `style_description` | Optional | Controls visual style, lighting, medium, and color palette |
| `compositional_deconstruction` | **Required** | Fine-grained spatial control with bounding boxes and per-element descriptions |

## Key Order Is Strict

The model was trained on JSON with a **consistent key order**. Maintaining it improves generation quality. The `CaptionVerifier` emits warnings for:

- Unknown keys
- Missing required keys
- **Out-of-order keys**

When serializing with Python's `json` module, use:

```python
json.dumps(caption, separators=(",", ":"), ensure_ascii=False)
```

## Hex Color Format

Colors in `color_palette` must be uppercase `#RRGGBB` strings:

| Correct | Incorrect |
|---------|-----------|
| `#1B1B2F` | `#1b1b2f` |
| `#F5C542` | `#FF0` |
| `#0066FF` | `rgb(0, 102, 255)` |

## Encoding Warning

`CaptionVerifier` warns when it detects `\uXXXX` escapes with no literal non-ASCII characters in the raw text. Always use `ensure_ascii=False` when serializing.
