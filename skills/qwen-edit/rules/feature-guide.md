---
name: feature-guide
description: All 9 Qwen Image Edit Plus features — when to use each, input requirements, and practical examples
---

# Qwen Edit Feature Guide

Qwen Image Edit Plus provides 9 specialized features, each optimized for specific editing tasks. Choosing the right feature is the first step to good results.

## General Edit

**Input:** 1-3 images | **Complexity:** Medium

The default all-purpose feature. Handles overall style changes, color adjustments, creative transformations, and general enhancements while maintaining semantic consistency.

**Use for:**
- Style transfer (photo to painting, sketch to photo)
- Color and tone adjustments
- Overall scene modifications
- Medium conversion (sketch to realistic, etc.)

**Examples:**

```
Re-render this pencil sketch as a photorealistic photo. Keep pose, perspective, and proportions intact.
```

```
Transform this scene into a Studio Ghibli art style. Preserve character identity, clothing, and layout.
```

```
Change the overall color temperature to warm golden tones, like golden hour sunlight.
```

## Add Background

**Input:** 1-2 images | **Complexity:** Easy

Replace or enhance existing backgrounds with new scenes. The subject is preserved while the environment changes completely.

**Use for:**
- Product photography with clean backgrounds
- Portrait sessions needing new environments
- E-commerce product displays
- Creative scene building

**Example:**

```
Replace the cluttered background with a clean white studio backdrop, maintaining the product positioning and lighting.
```

## Remove Element

**Input:** 1 image | **Complexity:** Easy

Precisely remove unwanted objects, people, text, or distractions while filling the gap naturally.

**Use for:**
- Removing photobombers or distractions
- Cleaning up product photos
- Removing text or logos
- Fixing composition issues

**Example:**

```
Remove the person from the right side of the image. Fill in the background naturally to match the surrounding landscape.
```

```
Remove the logo and text from the white t-shirt, replacing with plain white fabric texture.
```

## Integrate Product

**Input:** 2-3 images | **Complexity:** Medium

Place a product (from a reference image) into an existing scene with correct perspective, lighting, and shadows for seamless blending.

**Use for:**
- Product placement in lifestyle scenes
- Creating product mockups
- E-commerce and advertising content

**Example:**

```
Blend and integrate the product into the background with correct perspective and lighting. Match shadows and color temperature to the scene.
```

## Shirt Design

**Input:** 1-2 images | **Complexity:** Medium

Apply custom designs, patterns, or graphics onto clothing items in the image. The design wraps naturally with the fabric's folds.

**Use for:**
- Custom t-shirt and apparel designs
- Fashion mockups
- Brand merchandise creation
- Pattern testing on clothing

**Example:**

```
Put this design on their shirt, wrapping it naturally with the fabric folds and lighting.
```

## Face to Full Portrait

**Input:** 1 image | **Complexity:** Easy

Transform a face-only photo into a complete portrait by adding a body, clothing, and background.

**Use for:**
- Headshot enhancement
- Profile picture completion
- Professional portrait creation
- Social media content

**Example:**

```
Photography. A young woman wearing a yellow dress stands in a flower field.
```

## Group Photo

**Input:** 2+ images | **Complexity:** Medium

Combine multiple individual portraits into a natural-looking group composition with consistent lighting and perspective.

**Use for:**
- Family photo creation
- Team portraits
- Event photography
- Social media group content

**Example:**

```
Two people standing next to each other outside with a landscape background. Match the lighting and perspective so it looks like a single photo.
```

## Next Scene

**Input:** 1-2 images | **Complexity:** Hard

Generate the next logical frame in a sequence, maintaining character consistency, style, and narrative flow.

**Use for:**
- Storyboard creation
- Comic book panels
- Before/after sequences
- Tutorial illustrations

**Example:**

```
Next Scene: The camera pulls back to reveal the entire landscape.
```

```
Next Scene: Show the person taking a bite of the food, with a satisfied expression.
```

## Remove Lighting

**Input:** 1 image | **Complexity:** Medium

Remove, soften, or modify lighting effects — harsh shadows, unwanted glare, or problematic highlights.

**Use for:**
- Lighting correction
- Shadow removal
- Mood adjustment
- Professional photo enhancement

**Example:**

```
Remove the harsh shadow on the wall behind the subject. Soften the lighting to be more even and professional.
```

## Feature Selection Tips

- **Can't decide?** → Start with General Edit, it covers the most ground
- **Editing text?** → General Edit or Remove Element (to clear first)
- **Changing style?** → General Edit
- **Product work?** → Integrate Product or Add Background
- **People editing?** → Face to Full Portrait, Group Photo, or General Edit
- **Sequence/story work?** → Next Scene
- **Quick cleanup?** → Remove Element or Remove Lighting
