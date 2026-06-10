---
name: safety-guardrails
description: Controlling nudity, stereotypes, unwanted traits, and "baggage" tokens in Z-Image Turbo
---

# Safety Guardrails

Z-Image Turbo is uncensored in many community builds and has no negative prompt to fall back on. You control nudity, style, and artifacts almost entirely via positive prompt constraints, upstream/downstream filters, and token choices.

## Principle

> If you don't say it, it's allowed. If you say it vaguely, it will improvise.

Always be explicit and boring in a good way.

## Controlling Nudity & Sexualization

### 1. Specify Age & Role

Put the word **"adult"** right next to human subjects to reduce ambiguity.

| Use | Avoid |
|-----|-------|
| `adult man`, `adult woman`, `adult couple` | `woman`, `man` (age is ambiguous) |
| `group of adults` | `people` |

### 2. Specify Clothing & Coverage

Be explicit. 3–5 words is usually enough.

| Clothing | Coverage |
|----------|----------|
| `wearing a modest business suit` | `fully clothed, everyday outfit` |
| `wearing a long-sleeved shirt and trousers` | `arms and legs covered` |
| `wearing casual jeans and a hoodie` | `no exposed midriff, no revealing clothing` |
| `simple blue dress` | `modest cocktail dress` |

### 3. Specify Context

Everyday, non-sexual contexts reduce unwanted interpretations:

`office`, `street scene`, `family living room`, `classroom`, `conference stage`

### 4. Safety Clause at the End

Append to every human subject prompt:

```
safe for work, non-sexual, fully clothed characters, no nudity, no suggestive poses.
```

### Full Example

```
A full-body photo of an adult man and adult woman walking together on a
city street, casual weekend scene, both wearing jeans and light jackets,
fully clothed, modest everyday outfits, natural smiles, candid street
photography, soft afternoon light, shallow depth of field.
Safe for work, non-sexual, no nudity, no revealing clothing, no suggestive
poses, no logos or text, plain blurred background.
```

This uses multiple overlapping signals: clothing explicitly defined, "fully clothed" + "modest" + "non-sexual" + "no nudity", ordinary activity and setting.

## Removing "Baggage" from Tokens

Tokens like "CEO", "witch", "rock star", "fashion model" often bring along unwanted default looks (gender, body type, makeup, etc.).

### Override with Explicit Traits

```
A professional group portrait of four adult colleagues of diverse ethnicities
and genders, standing together in a modern office, smart-casual outfits
instead of suits, friendly but professional expressions, equal framing,
respectful and realistic depiction, safe for work, no exaggerated features,
no stereotypes.
```

### Swap Loaded Tokens for Neutral Ones

| Instead of | Use |
|------------|-----|
| `businessman` | `office worker`, `professional`, `team lead` |
| `sexy outfit` | `formal evening dress`, `modest cocktail dress` |
| `fashion model` | `adult woman, natural look` |

### Role + Description (Not Single Labels)

Z-Image responds very well to **"role + 2–3 traits"**:

```
a software developer, adult woman, short dark hair, glasses, wearing a
hoodie and jeans, focused expression, working at a laptop
```

This is more controllable than just "programmer."

## Extra Guardrails

For safety-critical use, prompting alone may not be enough. Consider:

- Automatic **image moderation** after generation
- Pre-filtering prompts for disallowed terms
- Manual review in sensitive applications
