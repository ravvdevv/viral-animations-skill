# Contributing

Want to add a new animation style? Here's how.

## Add a new skill

1. Create a new folder: `<style-name>/`
2. Add a `SKILL.md` file inside it with this frontmatter:

```yaml
---
name: style-name
description: "One-line summary of the style and when to use it."
category: "3D Animation | 2D Motion Graphics | 2.5D Parallax"
format: "9:16 | 16:9"
tech: "Vite | Three.js | SVG/Canvas"
---
```

3. Follow with sections:
   - `# <Style Name>` — title and one-paragraph overview
   - `## Visual Style Notes` — what it looks like
   - `## Prompt Template` — copy/paste template for generators
   - `## Tips` — best practices for that style

4. Add the skill to `skills.json` (see format below).
5. Open a pull request.

## skills.json format

```json
{
  "name": "3d-map-explainer",
  "folder": "3d-map-explainer",
  "title": "3D Map Explainer",
  "description": "...",
  "category": "3D Animation",
  "format": "9:16",
  "tech": ["Vite", "SVG/Canvas", "Three.js"],
  "frontmatter": {
    "name": "3d-map-explainer"
  }
}
```

## Conventions

- Folder names: kebab-case, matching the `name` field in frontmatter.
- One `SKILL.md` per folder.
- Keep descriptions under ~200 characters.
- No macOS `._SKILL.md` sidecars (gitignored).
