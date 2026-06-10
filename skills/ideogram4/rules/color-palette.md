---
name: color-palette
description: Color palette conditioning for brand-accurate Ideogram 4 generations
---

# Color Palette Conditioning

One of Ideogram 4's distinctive features is **color palette control**. By providing a `color_palette` array of hex colors, you can steer the dominant colors of the generated image.

## Limits

| Location | Max colors |
|----------|-----------|
| `style_description.color_palette` | **16** colors (overall image) |
| `compositional_deconstruction.elements[*].color_palette` | **5** colors (per element) |

## Tips for Effective Palettes

### Include Background Colors

If you want a dark background, include the dark hex in the palette. The model uses palette colors for the entire image, not just foreground elements.

### Use Contrast Pairs

Include both your highlight and shadow colors for more controlled lighting.

### Uppercase Hex Only

`#RRGGBB` form, no shorthand. `#FFF` is not valid.

### Palette Size

You don't need 16 colors for every prompt. A well-chosen palette of 3–7 colors often works better than a maximal one.

## Example: Warm Sunset Palette

```json
{
  "high_level_description": "A lone sailboat on calm water at sunset.",
  "style_description": {
    "aesthetics": "serene, warm, golden hour",
    "lighting": "golden hour backlighting, warm atmospheric haze",
    "photo": "wide angle, f/8, long exposure",
    "medium": "photograph",
    "color_palette": ["#FF6B35", "#F7C59F", "#004E89", "#1A659E", "#2B2D42"]
  },
  "compositional_deconstruction": {
    "background": "A calm ocean stretching to a low horizon, sky washed in orange and pink with thin wisps of cloud.",
    "elements": [
      {"type": "obj", "desc": "A single sailboat with a white triangular sail, silhouetted against the setting sun."}
    ]
  }
}
```

Palette breakdown:

| Color | Role |
|-------|------|
| `#FF6B35` | Sunset orange (sky highlight) |
| `#F7C59F` | Warm haze (atmospheric) |
| `#004E89` | Deep water (shadow) |
| `#1A659E` | Mid-tone water |
| `#2B2D42` | Sailboat silhouette (darkest) |

## Example: Corporate Brand Palette

```json
{
  "high_level_description": "A clean, modern business card layout for a tech company.",
  "style_description": {
    "aesthetics": "minimal, professional, geometric",
    "lighting": "even, diffuse studio lighting",
    "medium": "graphic_design",
    "art_style": "flat vector design, generous whitespace, sans-serif typography",
    "color_palette": ["#FFFFFF", "#F0F0F0", "#333333", "#0066FF", "#00CC88"]
  },
  "compositional_deconstruction": {
    "background": "A solid off-white card surface with subtle paper texture.",
    "elements": [
      {"type": "text", "text": "ACME TECH", "desc": "Bold dark grey sans-serif company name across the upper third of the card."},
      {"type": "text", "text": "hello@acme.tech", "desc": "Small blue sans-serif contact email near the bottom of the card."}
    ]
  }
}
```

Palette breakdown:

| Color | Role |
|-------|------|
| `#FFFFFF` | Card background |
| `#F0F0F0` | Subtle texture/shadow |
| `#333333` | Company name text |
| `#0066FF` | Contact email + accent |
| `#00CC88` | Secondary accent |

## Per-Element Color Palettes

You can also constrain individual elements with their own palettes (up to 5 colors each):

```json
"elements": [
  {"type": "obj", "desc": "A red leather wallet", "color_palette": ["#8B0000", "#CC0000", "#FF3333", "#333333", "#FFFFFF"]},
  {"type": "obj", "desc": "A blue ceramic mug", "color_palette": ["#1B3A5C", "#2E5E8A", "#4A90D9", "#FFFFFF", "#F5F5F5"]}
]
```

This is useful when you need elements to stay within specific color ranges without bleeding into each other.
