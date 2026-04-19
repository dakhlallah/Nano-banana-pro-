<div align="center">

<br/>

# 🍌 Nano Banana Pro

### The Prompt Archive

<p>
  <strong>47 battle-tested JSON prompts</strong> for Google Gemini's Nano Banana Pro —<br/>
  copy, paste, customize, ship.
</p>

<br/>

![License](https://img.shields.io/badge/License-CC%20BY%204.0-blue?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-47-ff6b6b?style=for-the-badge)
![Format](https://img.shields.io/badge/Format-JSON-22c55e?style=for-the-badge)
![Model](https://img.shields.io/badge/Model-Gemini_3_Pro-9333ea?style=for-the-badge)

<br/>

### [📖 Browse the Archive](./pro%20json.md) · [⚡ Quick Start](#-quick-start) · [🎨 Gallery](#-gallery) · [🧬 Anatomy](#-anatomy-of-a-prompt)

<br/>

</div>

---

<div align="center">

## 🎨 Gallery

<em>a preview of what 47 prompts can make</em>

</div>

<table align="center" border="0" cellspacing="8" cellpadding="0">
<tr>
<td align="center" width="33%">
<img src="https://github.com/user-attachments/assets/3cdc2170-62e1-48d7-a17e-2407dc127ac2" width="100%"/>
<br/><sub><b>Candid Selfie</b></sub>
</td>
<td align="center" width="33%">
<img src="https://github.com/user-attachments/assets/36eae638-3b06-422c-a251-1305a001baa9" width="100%"/>
<br/><sub><b>Otaku Room</b></sub>
</td>
<td align="center" width="33%">
<img src="https://github.com/user-attachments/assets/efefb4d9-1d65-40a4-8046-20f9a635ca7a" width="100%"/>
<br/><sub><b>Beach Portrait</b></sub>
</td>
</tr>
<tr>
<td align="center">
<img src="https://github.com/user-attachments/assets/0bb69b69-e3ed-4ef0-8870-8a4ce4795505" width="100%"/>
<br/><sub><b>Canon IXUS</b></sub>
</td>
<td align="center">
<img src="https://github.com/user-attachments/assets/8d577a95-af0a-48b0-ad0a-e860ebf2e162" width="100%"/>
<br/><sub><b>Puppy in Snow</b></sub>
</td>
<td align="center">
<img src="https://github.com/user-attachments/assets/45842fc6-17ab-410b-895f-453a3b8db6ee" width="100%"/>
<br/><sub><b>2000s Selfie</b></sub>
</td>
</tr>
<tr>
<td align="center">
<img src="https://github.com/user-attachments/assets/adaf6d64-9269-4719-94ba-e165585680b3" width="100%"/>
<br/><sub><b>Fisheye Matcha</b></sub>
</td>
<td align="center">
<img src="https://github.com/user-attachments/assets/00be05df-05d5-43da-8687-9e2f50bbfe25" width="100%"/>
<br/><sub><b>Liquid Pour</b></sub>
</td>
<td align="center">
<img src="https://github.com/user-attachments/assets/a3165cbe-eb66-4583-8e04-e92c7fbf773e" width="100%"/>
<br/><sub><b>Shop Reflection</b></sub>
</td>
</tr>
</table>

<div align="center">
<br/>
<a href="./pro%20json.md"><strong>→ see all 47 prompts</strong></a>
<br/><br/>
</div>

---

## ✨ Why this archive?

<table>
<tr>
<td width="33%" valign="top" align="center">

### 🎯
#### Reproducible
Every prompt is a structured schema. Same inputs → same aesthetic, every time.

</td>
<td width="33%" valign="top" align="center">

### 🧩
#### Composable
Mix `camera` from one, `lighting` from another, `mood` from a third. Build your own style.

</td>
<td width="33%" valign="top" align="center">

### ⚡
#### Plug & Play
Drop in `{argument}` placeholders. Swap subject, outfit, location in one line.

</td>
</tr>
</table>

---

## ⚡ Quick Start

```bash
# 1. Open the archive
open pro\ json.md

# 2. Find a prompt you love

# 3. Copy the JSON block

# 4. Swap the placeholders
{argument name="subject" default="..."}  →  your subject
{argument name="outfit"  default="..."}  →  your outfit
{argument name="location" default="..."} →  your location

# 5. Paste into Gemini / Nano Banana Pro → ship it
```

<div align="center">

**[🚀 Open the archive →](./pro%20json.md)**

</div>

---

## 📚 What's inside

<table>
<tr>
<td align="center" width="16.66%">
<h2>18</h2>
<sub><b>Profile<br/>/ Avatar</b></sub>
</td>
<td align="center" width="16.66%">
<h2>13</h2>
<sub><b>Social<br/>Media</b></sub>
</td>
<td align="center" width="16.66%">
<h2>10</h2>
<sub><b>Scene<br/>/ Other</b></sub>
</td>
<td align="center" width="16.66%">
<h2>02</h2>
<sub><b>Game<br/>Asset</b></sub>
</td>
<td align="center" width="16.66%">
<h2>02</h2>
<sub><b>YouTube<br/>Thumbnail</b></sub>
</td>
<td align="center" width="16.66%">
<h2>02</h2>
<sub><b>E-com +<br/>Infographic</b></sub>
</td>
</tr>
</table>

---

## 🧬 Anatomy of a Prompt

Every prompt follows a reproducible schema. Here's the blueprint:

```json
{
  "prompt": {
    "meta":           { "camera": "iPhone 17 Pro", "lens": "35mm", "aspect_ratio": "4:5" },
    "subject":        { "identity": "…", "face": { … }, "pose": { … }, "outfit": { … } },
    "environment":    { "location": "…", "details": [ … ], "atmosphere": "…" },
    "lighting":       { "type": "…", "temperature": "3200K", "effect": "…" },
    "camera_framing": { "shot_type": "…", "framing": "…", "focus": "…" },
    "mood":           { "energy": "…", "realism": "…" },
    "negative_prompt": [ "plastic texture", "cartoon look", "warped hands" ]
  }
}
```

Swap any leaf. Keep the structure. The schema does the heavy lifting.

---

## 🔥 Try these first

<table>
<tr>
<td width="33%" valign="top">

### 💎 Luxury Hotel Mirror Selfie
<img src="https://cms-assets.youmind.com/media/1776495133329_vugjfy_HGBlxgcaYAA2cLD.jpg" width="100%"/>

Parametric iPhone-realistic selfie. Warm 3200K indoor light. Fully customizable subject, outfit, and location.

**[→ Open prompt](./pro%20json.md#profile--avatar---luxury-hotel-mirror-selfie)**

</td>
<td width="33%" valign="top">

### 🦋 Moth on Freckled Cheek
<img src="https://github.com/user-attachments/assets/eb5092cb-0623-4b3e-a402-7c2d7f9d8865" width="100%"/>

100mm macro, f/2.8 fine-art portrait. A cream-ivory moth resting on a freckled cheek. National Geographic meets editorial.

**[→ Open prompt](./pro%20json.md#profile--avatar---extreme-macro-moth-on-freckled-cheek)**

</td>
<td width="33%" valign="top">

### ⚙️ Steampunk Clockwork
<img src="https://cms-assets.youmind.com/media/1776129405873_agbboe_HFkBa_XXsAAIeos.jpg" width="100%"/>

Turn any subject into a brass-and-copper miniature clockwork sculpture. Dramatic lighting. Collector quality.

**[→ Open prompt](./pro%20json.md#game-asset---steampunk-miniature-clockwork-machine)**

</td>
</tr>
</table>

---

## 🤝 Contribute

Found a great Nano Banana Pro prompt? [Open an issue](../../issues) or [send a PR](../../pulls).

Keep the schema. Add attribution. Ship beauty.

---

<div align="center">

<br/>

### 📄 License & Attribution

Licensed under **[Creative Commons Attribution 4.0](./LICENSE)**.<br/>
Archive structure inspired by [YouMind-OpenLab](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts).<br/>
Each prompt keeps inline attribution to its original author.

<br/>

If any content infringes, [open an issue](../../issues) — removed the same day.

<br/>

---

<br/>

### ⭐ Star this repo if you shipped something beautiful

<sub>made for creators, by a creator · <a href="https://github.com/dakhlallah">@dakhlallah</a></sub>

<br/><br/>

</div>
