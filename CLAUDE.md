# CLAUDE.md

This repository provides Claude Code skills for image generation prompting best practices.

## Structure

Each skill lives under `skills/<name>/` with three files:

- `SKILL.md` — the skill definition (prompting guidelines and best practices)
- `metadata.json` — skill metadata (description, version, etc.)
- `.claude-plugin/plugin.json` — plugin configuration

## Included skills

| Skill | Model |
|-------|-------|
| `flux` | Flux 2 (klein 4b, 9b) |
| `ideogram4` | Ideogram 4 |
| `qwen-edit` | Qwen Edit |
| `z-image` | Z-image |

## Publishing

The root `.claude-plugin/marketplace.json` declares this as a marketplace plugin (`owner: gpeto`, `version: 0.1.0`). Update version there when releasing changes.
