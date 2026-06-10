# Sections

This file defines all sections, their ordering, impact levels, and descriptions.
The section ID (in parentheses) is the filename prefix used to group rules.

---

## 1. Core Principles (core)

**Impact:** CRITICAL
**Description:** Plain-text vs JSON prompting, why JSON matters, and universal Ideogram 4 principles.

## 2. JSON Caption Schema (json)

**Impact:** HIGH
**Description:** The full JSON caption schema: `high_level_description`, `style_description`, `compositional_deconstruction`. Key ordering rules.

## 3. Color Palette (color)

**Impact:** HIGH
**Description:** Color palette conditioning for brand-accurate generations. Up to 16 colors overall, 5 per element. Uppercase hex only.

## 4. Typography and Text (typography)

**Impact:** MEDIUM
**Description:** In-image text rendering using `type: "text"` elements with bounding boxes and literal `text` fields.

## 5. Safety Filter (safety)

**Impact:** MEDIUM
**Description:** NSFW filtering behavior, gray-screen fallback, and higher false positive rates for non-JSON prompts.
