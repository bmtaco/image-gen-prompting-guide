---
name: json-schema
description: Full JSON caption schema with strict key ordering for Ideogram 4
---

# JSON Caption Schema

The full caption schema has three top-level fields. `compositional_deconstruction` must always be present; both `background` and `elements` within it are required.

## `high_level_description`

A one- or two-sentence summary of the entire image. Strongly recommended in every prompt.

```json
"high_level_description": "A medium-shot photograph of a barista pouring latte art in a cozy cafe."
```

## `style_description`

Controls the visual style, lighting, medium, and color palette.

### Must Contain Exactly One

`style_description` must contain **exactly one** of:

- `photo` — for photographic outputs (paired with `medium: "photograph"`)
- `art_style` — for non-photographic outputs (illustration, painting, 3D render, etc.)

### Required Fields

When `style_description` is present, the following are also required:

| Field | Type | Description |
|-------|------|-------------|
| `aesthetics` | string | Aesthetic keywords (e.g. "moody, cinematic, desaturated") |
| `lighting` | string | Lighting description (e.g. "golden hour, rim light, dramatic shadows") |
| `medium` | string | Medium type: `"photograph"`, `"illustration"`, `"3d_render"`, `"painting"`, `"graphic_design"`, etc. |

### Key Order Is Strict

| Caption type | Required key order |
| :----------- | :----------------- |
| **Photo** (uses `photo`) | `aesthetics`, `lighting`, `photo`, `medium`, `color_palette` |
| **Non-photo** (uses `art_style`) | `aesthetics`, `lighting`, `medium`, `art_style`, `color_palette` |

`color_palette` is the only field that may be omitted; if included it must remain in the **final position**.

### Field Descriptions

| Field | Type | Description |
|-------|------|-------------|
| `photo` | string | Camera/lens details for photographic outputs (e.g. "35mm, f/1.4, bokeh"). Use this **OR** `art_style`, not both. |
| `art_style` | string | Art style description for non-photo captions (e.g. "flat vector illustration, bold outlines"). Use this **OR** `photo`, not both. |
| `color_palette` | list[str] | Hex color codes that steer the image's dominant colors. Up to 16 entries. Optional. |

### Photo Example

```json
"style_description": {
  "aesthetics": "saturated primary colors, rule of thirds, joyful and triumphant",
  "lighting": "overcast daylight, diffused, soft subtle shadows",
  "photo": "shallow depth of field, sharp focus, eye-level, telephoto",
  "medium": "photograph"
}
```

### Non-Photo Example

```json
"style_description": {
  "aesthetics": "minimal, professional, geometric",
  "lighting": "even, diffuse studio lighting",
  "medium": "graphic_design",
  "art_style": "flat vector design, generous whitespace, sans-serif typography",
  "color_palette": ["#FFFFFF", "#F0F0F0", "#333333", "#0066FF", "#00CC88"]
}
```

## `compositional_deconstruction`

Provides fine-grained spatial control using bounding boxes and per-element descriptions.

### Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `background` | string | Description of the background/environment |
| `elements` | list[dict] | List of elements with optional bounding boxes |

`background` must come **before** `elements`.

### Element Types

Each element in `elements` must follow a fixed **key order** depending on its type.

| Type | Required key order |
| :--- | :----------------- |
| `"obj"` | `type`, `bbox`, `desc`, `color_palette` |
| `"text"` | `type`, `bbox`, `text`, `desc`, `color_palette` |

### Field Descriptions

| Field | Type | Description |
|-------|------|-------------|
| `type` | string | `"obj"` for objects/subjects, `"text"` for in-image text |
| `bbox` | list[int] | `[y_min, x_min, y_max, x_max]` in normalized `0–1000` coordinates (origin at top-left). Optional. |
| `desc` | string | Detailed description of the element |
| `text` | string | (only for `type: "text"`) The literal text to render |
| `color_palette` | list[str] | Optional per-element palette. Up to 5 hex entries. |

### Bounding Box Coordinates

- Format: `[y_min, x_min, y_max, x_max]`
- Range: `0–1000` (normalized)
- Origin: top-left corner
- Example: `[200, 300, 800, 900]` means y from 200–800, x from 300–900

### Object Element Example

```json
{"type": "obj", "bbox": [200, 300, 800, 900], "desc": "A golden retriever with a fluffy coat, standing on a red skateboard with all four paws."}
```

### Text Element Example

```json
{"type": "text", "bbox": [657, 0, 755, 142], "text": "F1", "desc": "Large, stylized red logo on a black and purple background in the lower left."}
```
