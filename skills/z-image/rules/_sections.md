# Sections

This file defines all sections, their ordering, impact levels, and descriptions.
The section ID (in parentheses) is the filename prefix used to group rules.

---

## 1. Core Principles (core)

**Impact:** CRITICAL
**Description:** Universal prompting principles that apply to all Z-Image Turbo generations. Master these before diving into specific techniques.

## 2. Prompt Structure (structure)

**Impact:** HIGH
**Description:** The four-part prompt structure for Z-Image: subject, lighting, camera, aesthetic. Includes reusable templates.

## 3. Parameters (parameters)

**Impact:** HIGH
**Description:** Steps, resolution, seed, and CFG settings. Z-Image Turbo uses `guidance_scale = 0` and ~8 steps by design.

## 4. Positive Constraints (constraints)

**Impact:** HIGH
**Description:** Encoding "what not to generate" as positive constraints since Z-Image Turbo ignores negative prompts entirely.

## 5. Safety Guardrails (safety)

**Impact:** HIGH
**Description:** Controlling nudity, stereotypes, unwanted traits, and "baggage" tokens. Explicit age, clothing, and SFW clauses.

## 6. Typography and Text (typography)

**Impact:** MEDIUM
**Description:** Text rendering and bilingual (English + Chinese) prompt strategies. Placement, style, and language separation.

## 7. Quality Fixes (quality)

**Impact:** MEDIUM
**Description:** Fixing common artifacts: hands, blur, noise, background clutter, watermarks, and logos — all via in-prompt phrasing.

## 8. Prompt Templates (templates)

**Impact:** MEDIUM
**Description:** Drop-in prompt templates for common use cases: headshots, group shots, product photography, illustration, manga, food.
