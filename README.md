# 🍌 Nano Banana Pro — Reproducible JSON Prompts

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Prompts](https://img.shields.io/badge/Prompts-46-blue.svg)](./pro%20json.md)
[![Style](https://img.shields.io/badge/Format-JSON-orange.svg)](./pro%20json.md)

> A curated collection of **46 reproducible JSON prompts** for Google Gemini's Nano Banana Pro image model — ready to copy, paste, and generate.

<div align="center">
  <img src="public/images/nano-banana-pro-prompts-cover-en.png" alt="Nano Banana Pro Prompts" width="100%" />
</div>

---

## 🚀 Quick Start

1. Open [**pro json.md**](./pro%20json.md)
2. Copy any JSON prompt block
3. Paste into [Gemini](https://gemini.google.com) or any Nano Banana Pro interface
4. Swap the `{argument name="..." default="..."}` placeholders with your own values
5. Generate 🎨

## ✨ Why JSON Prompts?

| Benefit | What it means for you |
|---------|------------------------|
| 🎯 **Reproducible** | Structured schema → consistent results across runs |
| 🔧 **Customizable** | Change only the fields you need (subject, outfit, location…) |
| 🧱 **Composable** | Mix and match blocks from different prompts |
| 📏 **Precise** | Lock camera, lighting, framing, and mood parameters |

## 📚 What's Inside

<div align="center">

| Category | Count | Examples |
|----------|------:|----------|
| 👤 Profile / Avatar | 17 | Mirror selfies, beach portraits, fashion shots |
| 📱 Social Media Post | 13 | Influencer candids, editorial campaigns, night portraits |
| 🎬 Cinematic / YouTube | 2 | Rain portraits, pilot selfies |
| 🎮 Game Asset | 2 | Viking carvings, steampunk clockwork |
| 🛍️ E-commerce | 1 | Macro product photography |
| 📊 Infographic | 1 | Futuristic AI lab scenes |
| 🎭 Other Scenes | 10 | Otaku rooms, fisheye, liquid pours, reflections |

**Total: 46 hand-picked JSON prompts**

</div>

## 🎨 Featured Prompts

### Luxury Hotel Mirror Selfie
<img src="https://cms-assets.youmind.com/media/1776495133329_vugjfy_HGBlxgcaYAA2cLD.jpg" width="400" alt="Luxury Hotel Mirror Selfie" />

Parametric mirror-selfie prompt with configurable subject, outfit, and location. iPhone 17 Pro realism, 35mm lens, warm 3200K indoor light.

### Otaku Room Mirror Selfie
<img src="https://github.com/user-attachments/assets/36eae638-3b06-422c-a251-1305a001baa9" width="400" alt="Otaku Room Scene" />

Detailed blue-tone bedroom scene with full camera, lighting, wardrobe, and environment specs. Perfect for anime-inspired aesthetic content.

### Steampunk Miniature Clockwork
<img src="https://cms-assets.youmind.com/media/1776129405873_agbboe_HFkBa_XXsAAIeos.jpg" width="400" alt="Steampunk Clockwork" />

Turn any subject into an intricate brass-and-copper miniature clockwork sculpture with customizable subject parameter.

**[👉 Browse all 46 prompts →](./pro%20json.md)**

## 🛠️ Prompt Anatomy

Most prompts follow this reproducible structure:

```json
{
  "prompt": {
    "meta": { "camera": "...", "lens": "...", "aspect_ratio": "4:5" },
    "subject": { "identity": "...", "face": {...}, "hair": {...}, "pose": {...} },
    "environment": { "location": "...", "details": [...], "atmosphere": "..." },
    "lighting": { "type": "...", "temperature": "3200K", "effect": "..." },
    "camera_framing": { "shot_type": "...", "framing": "...", "focus": "..." },
    "mood": { "energy": "...", "realism": "..." },
    "negative_prompt": [ "plastic texture", "cartoon look", "..." ]
  }
}
```

Swap placeholders like `{argument name="subject" default="..."}` with your own values.

## 🤝 Contributing

Found a great Nano Banana Pro prompt? Open an issue or PR!

## 📄 License & Attribution

Licensed under **[Creative Commons Attribution 4.0 International (CC BY 4.0)](./LICENSE)**.

This collection is curated and extended from the community, with structural inspiration from [**YouMind-OpenLab/awesome-nano-banana-pro-prompts**](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts). All prompts retain attribution to their original authors inline in [pro json.md](./pro%20json.md).

If you believe any content infringes on your rights, please open an issue — we will remove it promptly.

---

<div align="center">

**⭐ Star this repo if it helped you generate something beautiful.**

</div>
