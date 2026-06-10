---
name: controlled-editing
description: Strategies for preserving elements, controlling edit scope, and iterative editing workflows
---

# Controlled Editing with Qwen Edit

Techniques for keeping edits focused and preventing unwanted changes.

## Explicit Preservation

Always state what should stay unchanged, especially for targeted edits.

### What to Preserve Checklist

| Element | How to reference it |
| --- | --- |
| Subject identity | "Keep face, hair, and facial features identical" |
| Pose | "Maintain the exact pose and body position" |
| Clothing (non-edited parts) | "Keep the pants and shoes unchanged" |
| Background | "Do not alter the background" |
| Lighting | "Preserve the original lighting direction and intensity" |
| Perspective | "Keep the same camera angle and perspective" |
| Style | "Maintain the photorealistic / painting / illustration style" |
| Colors | "Keep the color palette identical except for the specified change" |

### Example

```
Change the jacket to a red leather biker style. Preserve the subject's face, hairstyle, pose, the pants, the background, and the golden hour lighting exactly as they are.
```

## Scope Control

Be explicit about the boundaries of your edit.

### Narrow Scope (Single Element)
```
Remove only the coffee cup from the table. Leave everything else including the books and pen unchanged.
```

### Medium Scope (Related Elements)
```
Change the entire outfit to a formal black suit with white shirt and red tie. Keep the face, background, and lighting the same.
```

### Broad Scope (Full Transformation)
```
Transform this entire scene to nighttime. Add city lights, dark sky, and artificial street lighting. Keep the building structure and subject positions identical.
```

## Iterative Editing

For complex changes, break them into sequential steps rather than one massive prompt.

### Step-by-Step Approach

**Instead of one overloaded prompt:**
```
Change the background to a forest, make it autumn, add the person a red coat, and turn it into a watercolor painting
```

**Do sequential edits:**
1. `Replace the background with a dense forest in autumn with orange and red leaves`
2. `Change the person's outfit to a red wool coat, keeping the pose`
3. `Apply a watercolor painting style while preserving the composition and colors`

### When to Chain

Chain edits when:
- Changing 3+ unrelated elements
- Combining style transfer with object changes
- The edit involves both local and global changes
- Previous attempts produced unwanted side effects

### When a Single Prompt Is Fine

A single prompt works for:
- Changing one element (color, object, text)
- Style transfer (affects everything but is one coherent change)
- Background replacement (one coordinated change)
- Lighting adjustments (one atmospheric change)

## Prompt Length Guidelines

Qwen Edit handles prompts well in the 15-60 word range for most edits.

- **Simple edits** (color swap, object removal): 10-20 words
- **Moderate edits** (clothing change, text edit): 20-40 words
- **Complex edits** (style transfer, scene changes): 30-60 words
- **Overly long** (70+ words): Often unfocused, break into steps

## Feature + Prompt Alignment

Using the right feature amplifies prompt quality:

| Task | Best Feature | Prompt Focus |
| --- | --- | --- |
| Change one object's color | General Edit | Be specific about the new color and material |
| Remove a person | Remove Element | Describe what to fill the gap with |
| New background | Add Background | Specify the new scene + what to preserve |
| Product in scene | Integrate Product | Mention perspective, lighting match, shadows |
| Design on shirt | Shirt Design | Describe the design + how it should wrap |
| Face to full body | Face to Full Portrait | Describe the complete scene including clothing |
| Multiple people together | Group Photo | Specify arrangement and background |
| Next story frame | Next Scene | Describe the narrative progression |
| Fix harsh shadows | Remove Lighting | Specify the desired lighting mood |
