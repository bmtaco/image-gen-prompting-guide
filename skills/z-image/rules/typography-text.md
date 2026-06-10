---
name: typography-text
description: Text rendering and bilingual (English + Chinese) prompting for Z-Image Turbo
---

# Typography and Text Rendering

Z-Image Turbo is unusually good at **English + Chinese text rendering and instruction following**. Use these strategies for reliable in-image text.

## Language Separation

Keep each chunk of text in **one language**. Mixing languages in the same text element confuses the model.

| Good | Bad |
|------|-----|
| `a movie poster with the title "THE QUIET CITY" at the top in bold English letters` | `a poster with the title 安静的城市 THE QUIET CITY` |
| `Chinese title text "回忆之味" in large characters at the top` | — |

## Describe Placement & Style

Don't just specify the text — describe where it goes and how it looks.

```
large white title at the top
small subtitle line below
Chinese vertical text along the right side
bold English letters centered near the top
```

## Safety for Text

Prevent stray, unwanted text:

- `no additional text except the title`
- `no random numbers or watermarks`
- `no text, no UI elements, no watermark, no branding`

## Example: Bilingual Poster Prompt

```
A minimalist movie poster, dark blue background with subtle city skyline
silhouette at the bottom, big English title text "QUIET STREETS" centered
near the top, small Chinese subtitle text "静谧之城" below it, clean modern
typography, simple layout, no extra text, no logos, no watermark, safe for
work.
```

## Example: Product Label Prompt

```
A ceramic coffee bag standing on a wooden shelf, front-facing, with a
minimalist label. The label reads "MOUNTAIN ROAST" in clean sans-serif
English text at the top, with "精品咖啡" in smaller Chinese characters
below it. Cream background, dark green accent border, no other text,
no watermarks, no logos.
```
