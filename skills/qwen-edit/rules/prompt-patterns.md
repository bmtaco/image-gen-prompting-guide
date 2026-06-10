---
name: prompt-patterns
description: Specific prompt patterns for text edits, object changes, style transfer, character control, and specialized edits
---

# Qwen Edit Prompt Patterns

Proven prompt templates for common editing scenarios.

## Text Edits

Replacing or correcting text while preserving font, style, and perspective.

### Replace text on a sign
```
Replace the sign text with "GRAND OPENING". Keep original font, size, color, and perspective. Do not alter background or signboard.
```

### Fix a typo on packaging
```
Correct spelling of the blue label to "Nitrogen". Preserve font family, color, and alignment.
```

### Add new headline
```
Add headline "Future Expo 2025" at the top. Match font style and color to existing design. Do not overlap the subject.
```

### Remove text
```
Remove the text "SALE" from the red banner. Replace with the underlying fabric/paper texture.
```

### Change text on a product
```
Update the product label to read "Organic Coffee" in the same dark brown serif font on a cream background.
```

## Local Object Edits

Surgical changes to specific elements without affecting the rest of the image.

### Remove unwanted item
```
Remove the coffee cup from the table. Keep shadows, reflections, and table texture consistent.
```

### Change clothing
```
Turn the jacket into red leather. Preserve folds, stitching, and lighting.
```

### Swap color or material
```
Make the car glossy black instead of silver. Preserve reflections and background.
```

### Swap small objects
```
Swap the apple in the child's hand with a pear, keeping hand pose and shadows unchanged.
```

### Change accessories
```
Add round wire-frame glasses to the subject. Keep face, lighting, and hairstyle unchanged.
```

## Style Transfer

Change the artistic style while preserving structure and identity.

### Art style transfer
```
Re-render this scene in a Studio Ghibli art style. Preserve character identity, clothing, and layout.
```

### Photo from sketch
```
Render this pencil sketch scene as a photorealistic photo. Keep pose, perspective, and proportions intact.
```

### Medium conversion
```
Convert this photograph into an oil painting with visible brushstrokes and rich, warm colors. Maintain the exact composition and subject positions.
```

### Anime/manga style
```
Transform this photo into a clean anime/manga illustration style. Preserve the character's pose, outfit colors, and background layout.
```

## Character & Identity Control

Preserve or modify character features with precision.

### Swap subject
```
Replace the subject with a man in sunglasses, keeping pose, outfit colors, and background unchanged.
```

### Preserve identity in new scene
```
Place the same character in a desert environment. Keep hairstyle, clothing, and facial features identical.
```

### Minor facial tweak
```
Add a subtle smile to the subject. Keep face shape, lighting, and hairstyle unchanged.
```

### Age modification
```
Age the subject by about 20 years. Add grey hair and wrinkles while keeping the same facial structure and clothing.
```

## Poster & Composite Design

Structured graphic design edits.

### Add slogan
```
Add slogan "Comfy Creating in Qwen" under the logo. Match typography, spacing, and style to the existing design.
```

### Refine sketch to final
```
Refine this sketched poster layout into a clean finished design. Preserve layout, text boxes, and logo positions.
```

### Change poster colors
```
Change the poster's color scheme from blue to orange tones, keeping all text, layout, and graphic elements in the same positions.
```

## Camera & Lighting Controls

Direct the visual atmosphere like a photographer.

### Change lighting setup
```
Relight the scene with a warm key light from the right and cool rim light from the back. Keep pose and background unchanged.
```

### Simulate lens effect
```
Render with a 35mm lens, shallow depth of field, focus on subject's face. Preserve environment blur.
```

### Time of day
```
Convert this daytime photo to golden hour with warm sunlight streaming from the side and long shadows.
```

### Add atmospheric effects
```
Add light fog to the scene for a moody atmosphere. Maintain the existing composition and color palette.
```

## Environmental Changes

### Season change
```
Transform to winter with snow covering the ground and bare trees, cold blue color cast. Keep the building and subject identical.
```

### Weather effects
```
Add rain with wet reflections on the ground and a dark overcast sky. Keep the subject and composition unchanged.
```

### Background swap
```
Replace the office background with a tropical beach at sunset, maintaining the subject's exact position, pose, and lighting direction.
```

## Negative Patterns for Delicate Edits

For edits where you want to prevent specific failures, add short negative cues:

```
Replace the text with "OPEN". Match the hand-painted style. No distortion, no warped letters, leave everything else unchanged.
```

```
Change the shirt to a navy blue polo. Preserve the face, lighting, and background. No extra objects, no style drift.
```
