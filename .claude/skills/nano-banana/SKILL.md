---
name: nano-banana
description: Author reproducible Nano Banana Pro (Google Gemini 3 Pro image) JSON prompts in the archive's schema. Use when the user wants to write, extend, or refactor a prompt for this repo - profile/avatar, social media, scene, game asset, YouTube thumbnail, e-com, infographic, or micro-graphic. Skip for unrelated image-generation tasks (Midjourney, SDXL, DALL-E, Firefly).
---

# Nano Banana Pro · Prompt Authoring

Use this skill whenever the user wants to add, edit, or remix a JSON prompt
for the Nano Banana Pro archive in this repo. The archive lives in two
places — keep both consistent:

- `pro json.md` — the main archive of 47+ prompts.
- `micro-graphic.md` — the Micro Graphic category (compact infographic cards).

## Schema invariants

Every prompt is a JSON object inside a fenced ```json block. Preserve this
shape — swap leaves, never the structure:

```json
{
  "prompt": {
    "meta":           { "camera": "...", "lens": "...", "aspect_ratio": "..." },
    "subject":        { "identity": "...", "face": { }, "pose": { }, "outfit": { } },
    "environment":    { "location": "...", "details": [], "atmosphere": "..." },
    "lighting":       { "type": "...", "temperature": "...", "effect": "..." },
    "camera_framing": { "shot_type": "...", "framing": "...", "focus": "..." },
    "mood":           { "energy": "...", "realism": "..." },
    "negative_prompt": [ "plastic texture", "cartoon look", "warped hands" ]
  }
}
```

Some legacy prompts use `image_generation_params` with `positive_prompt` /
`negative_prompt` strings, or a flat `subject` / `environment` / `style`
trio (see the Infographic / Edu Visual entry around line 1830 of
`pro json.md`). Match the surrounding entries when extending.

## Parametric placeholders

Use `{argument name="<key>" default="<value>"}` for swappable leaves —
subject, outfit, location, color, callouts. Keep defaults concrete and
photogenic; users replace them in one line.

## Categories (counts in README must stay accurate)

| Category               | Count |
|------------------------|-------|
| Profile / Avatar       | 18    |
| Social Media           | 13    |
| Scene / Other          | 10    |
| Game Asset             | 02    |
| YouTube Thumbnail      | 02    |
| E-com + Infographic    | 02    |
| Micro Graphic          | 01 (new, in `micro-graphic.md`) |

If you add a prompt, bump the count in `README.md` (the "What's inside"
table) and add a gallery entry only if the user provides an image.

## Entry template (for `pro json.md`)

```
# <Category> - <Short Title>

https://gemini.google.com/share/<id>          # optional, omit if none

<img width="..." height="..." alt="image" src="https://github.com/user-attachments/assets/<id>" />

​```json
{ ...prompt... }
​```

https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts?tab=readme-ov-file#<anchor>   # optional source attribution
```

## Authoring rules

- Photoreal hero, vector-clean overlays, zero AI-glow halos.
- `negative_prompt` always lists concrete failure modes
  (warped hands, extra fingers, plastic skin, posterized lighting,
  watermarks, lens flare, AI-glow halos).
- Lighting carries a Kelvin temperature when realism matters
  (e.g. `"3200K"` for warm interior, `"5200K"` for studio daylight).
- Aspect ratio matches the use case: `4:5` selfie, `1:1` card, `9:16`
  thumbnail, `16:9` cinematic.
- Keep author attribution links when remixing existing entries.
- Never invent gallery image URLs — only use ones the user provides.

## When the user says "add a prompt"

1. Confirm category and target file (`pro json.md` vs `micro-graphic.md`).
2. Draft the JSON in the matching schema variant.
3. Insert at the end of the relevant section, with the entry template above.
4. Update the README count table if the category total changed.
5. Don't add a gallery image unless the user provides a URL.
