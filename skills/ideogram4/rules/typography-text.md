---
name: typography-text
description: In-image text rendering with bounding boxes for Ideogram 4
---

# Typography and Text Rendering

Ideogram 4 supports in-image text via `type: "text"` elements in `compositional_deconstruction.elements`. This gives you precise control over what text appears, where it appears, and how it looks.

## Text Element Schema

```json
{
  "type": "text",
  "bbox": [y_min, x_min, y_max, x_max],
  "text": "The literal text to render",
  "desc": "Detailed description of the element's appearance",
  "color_palette": ["#RRGGBB"]
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `type` | Yes | Must be `"text"` |
| `bbox` | No | Bounding box in `0–1000` normalized coordinates |
| `text` | Yes | The literal string to render in the image |
| `desc` | Yes | Visual description (font style, size, color, weight) |
| `color_palette` | No | Up to 5 hex colors for this text element |

## Key Order for Text Elements

```
type → bbox → text → desc → color_palette
```

Maintaining this order is important — the model was trained on JSON with consistent key ordering.

## Positioning Text with Bounding Boxes

The `bbox` field uses `[y_min, x_min, y_max, x_max]` in `0–1000` coordinates (origin at top-left).

### Position Reference

```
        0         500        1000 (x)
      +---------------------------------
    0 |---------------------------------|
      |          TOP CENTER             |
      |    [200, 400, 300, 600]         |
      |                                 |
      |                                 |
  500 |                                 |
      |                                 |
      |                                 |
      |    BOTTOM LEFT                  |
      |    [700, 100, 800, 300]         |
      |                                 |
      |                                 |
 1000 |---------------------------------|
```

### Text Positioning Examples

| Position | Bbox | Description |
|----------|------|-------------|
| Top center | `[100, 350, 200, 650]` | Narrow vertical slice near the top |
| Bottom right | `[800, 600, 900, 900]` | Bottom-right corner |
| Full-width banner | `[50, 0, 150, 1000]` | Wide strip across the top |
| Small label | `[450, 400, 480, 520]` | Small box near center |

## Describing Text Appearance

The `desc` field should describe how the text **looks**, not just what it says. Include:

- **Font style**: `bold`, `sans-serif`, `serif`, `handwritten`, `italic`
- **Size**: `large`, `small`, `oversized`, `subtle`
- **Color**: `white`, `dark grey`, `gold` (also specify in `color_palette`)
- **Weight**: `light`, `medium`, `bold`, `heavy`

### Good Descriptions

```json
{"type": "text", "text": "ACME TECH", "desc": "Bold dark grey sans-serif company name across the upper third of the card."}
```

```json
{"type": "text", "text": "F1", "desc": "Large, stylized red logo on a black and purple background in the lower left."}
```

```json
{"type": "text", "text": "hello@acme.tech", "desc": "Small blue sans-serif contact email near the bottom of the card."}
```

### Bad Descriptions

```json
// Too vague
{"type": "text", "text": "ACME TECH", "desc": "The company name."}

// Missing visual detail
{"type": "text", "text": "SUMMER SALE", "desc": "Sale text."}
```

## Multi-Line Text

Use `\n` for line breaks within the `text` field:

```json
{"type": "text", "text": "Formula 1\nWorld Championship™", "desc": "Small white sans-serif text stacked in two lines below the F1 logo."}
```

## Complete Text-Heavy Example

```json
{
  "high_level_description": "A minimalist movie poster for a film called Quiet Streets.",
  "style_description": {
    "aesthetics": "minimalist, moody, cinematic",
    "lighting": "low-key, deep shadows",
    "photo": "flat composition, no depth",
    "medium": "photograph",
    "color_palette": ["#1B1B2F", "#162447", "#1F4068", "#E43F5A", "#F5F5F5"]
  },
  "compositional_deconstruction": {
    "background": "Dark blue gradient background fading from near-black at the bottom to deep navy at the top.",
    "elements": [
      {"type": "text", "bbox": [100, 300, 200, 700], "text": "QUIET STREETS", "desc": "Large white sans-serif title centered near the top, bold weight."},
      {"type": "text", "bbox": [250, 400, 300, 550], "text": "A Film by J. Doe", "desc": "Small white serif subtitle below the title, light weight."},
      {"type": "text", "bbox": [850, 400, 900, 600], "text": "COMING SOON", "desc": "Medium blue sans-serif text in the bottom center."}
    ]
  }
}
```

## Tips

- **Start with `bbox` for important text** — the model follows bounding boxes more faithfully than position descriptions in `desc`
- **Use `desc` for font/style details** — the model uses this for typography aesthetics
- **Small text needs tight bounding boxes** — loose bboxes for small text can cause rendering artifacts
- **Combine text elements with object elements** — you can mix `type: "text"` and `type: "obj"` in the same elements array
