# viral-animations-skill

A collection of animation/video "skills" — style guides and prompt templates for generating short-form explainer videos in popular creator styles.

Each skill is a self-contained production kit (`SKILL.md`) with visual style notes, a prompt template, and best-practice tips.

---

## Skills by category

### 🎬 3D Animation (6)

| Skill | Folder | Format | Description |
|-------|--------|--------|-------------|
| 🗺️ 3D Map Explainer | `3d-map-explainer/` | 9:16 | Photographic 3D satellite/relief maps, die-cut stickers, hand-lettered annotations. |
| ⚙️ EngineeredWithin | `engineered_within_3d/` | 16:9 | Procedural 3D mechanisms, cutaway shaders, X-ray shells, energy/fluid flows. |
| 🕵️ Fern | `fern_3d_documentary/` | 16:9 | Atmospheric 3D noir dioramas, tactical maps, investigative HUD overlays. |
| 🎥 Rick Clips | `rick_clips_3d_explainer/` | 9:16 | Comic ink-outline figures inside hand-painted 3D scenes. |
| 🧱 PixelatePast | `roblox_style_3d/` | 9:16 | Blocky 3D character rigs, swappable 2D faces, stylized town sets. |
| 🔬 Zack D. Films | `zackd_films_explainer/` | 9:16 | PBR/cutaway 3D models, physics simulations, ultra-tight hooks. |

### 🎨 2D Motion Graphics (6)

| Skill | Folder | Format | Description |
|-------|--------|--------|-------------|
| 🧠 All Answers | `all_answers_science/` | 9:16 | Blueprint SVG/Canvas diagrams, live counters, paradox & logic puzzles. |
| 🧵 CGP Grey | `cgp-grey-style/` | 16:9 | Flat vector hosts, flag-dressed nations, lecture screens, vector charts. |
| ✏️ MinutePhysics | `minutephysics_explainer/` | 16:9 | Live SVG marker drawing, ink wobble, warm paper texture. |
| 🖌️ Paint Explainer | `paint_explainer/` | 9:16 | MS-Paint comic characters, top banner, bold stat callouts. |
| 📰 Vox | `vox_style_explainer/` | 16:9 | Mixed-media collage, yellow highlighters, animated charts and maps. |
| 🎞️ ZelvaStudio | `zelva_parallax_story/` | 16:9 | 2.5D parallax staging, ink-wash cutouts, still-to-film camera moves. |

### By format

- **Vertical (9:16)** — Shorts / TikTok / Reels: `3d-map-explainer`, `all_answers_science`, `paint_explainer`, `rick_clips_3d_explainer`, `roblox_style_3d`, `zackd_films_explainer`
- **Widescreen (16:9)** — YouTube: `cgp-grey-style`, `engineered_within_3d`, `fern_3d_documentary`, `minutephysics_explainer`, `vox_style_explainer`, `zelva_parallax_story`

---

## How to use

1. Pick a style from the table above.
2. Open its folder and read `SKILL.md`.
3. Copy the prompt template, fill in your topic, and generate.
4. Each `SKILL.md` includes a QA gate — sign off on aspect ratio and topic before rendering.

---

## Machine-readable index

`skills.json` lists every skill with its name, folder, category, format, and tech stack — useful for building tools that consume this repo programmatically.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) to add a new style. One `SKILL.md` per folder, kebab-case folder names.

---

## License

[MIT](LICENSE)
