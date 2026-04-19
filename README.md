<div align="center">

# nano · banana · pro

### a living archive of reproducible json prompts for google's nano banana pro

<sub>47 prompts · structured schemas · ready to paste</sub>

<br/>

</div>

<table align="center" border="0">
<tr>
<td><img src="https://github.com/user-attachments/assets/3cdc2170-62e1-48d7-a17e-2407dc127ac2" width="240"/></td>
<td><img src="https://github.com/user-attachments/assets/36eae638-3b06-422c-a251-1305a001baa9" width="240"/></td>
<td><img src="https://github.com/user-attachments/assets/efefb4d9-1d65-40a4-8046-20f9a635ca7a" width="240"/></td>
</tr>
<tr>
<td><img src="https://github.com/user-attachments/assets/0bb69b69-e3ed-4ef0-8870-8a4ce4795505" width="240"/></td>
<td><img src="https://github.com/user-attachments/assets/8d577a95-af0a-48b0-ad0a-e860ebf2e162" width="240"/></td>
<td><img src="https://github.com/user-attachments/assets/45842fc6-17ab-410b-895f-453a3b8db6ee" width="240"/></td>
</tr>
<tr>
<td><img src="https://github.com/user-attachments/assets/adaf6d64-9269-4719-94ba-e165585680b3" width="240"/></td>
<td><img src="https://github.com/user-attachments/assets/00be05df-05d5-43da-8687-9e2f50bbfe25" width="240"/></td>
<td><img src="https://github.com/user-attachments/assets/a3165cbe-eb66-4583-8e04-e92c7fbf773e" width="240"/></td>
</tr>
</table>

<div align="center">

<sub>nine of forty-seven. the rest live in <a href="./pro%20json.md"><code>pro json.md</code></a></sub>

</div>

---

## the premise

prose prompts break. they drift, they hallucinate, they refuse to reproduce.

**structured json prompts don't.**

every prompt in this archive is a schema — camera, subject, lighting, environment, mood, negatives — engineered so you can regenerate the same look across sessions, swap one field without breaking the rest, and stack pieces from different prompts into something new.

## how to use it

```
1.  open  →  pro json.md
2.  pick  →  any prompt that catches your eye
3.  copy  →  the json block
4.  swap  →  {argument name="subject" default="..."} with your own values
5.  paste →  gemini / nano banana pro api
6.  ship
```

## the archive

<table>
<tr><td><strong>profile · avatar</strong></td><td>18 prompts · mirror selfies, portraits, macro close-ups, editorial looks</td></tr>
<tr><td><strong>social media</strong></td><td>13 prompts · candids, night shots, luxury campaigns</td></tr>
<tr><td><strong>cinematic</strong></td><td>02 prompts · rain portraits, cockpit selfies</td></tr>
<tr><td><strong>game asset</strong></td><td>02 prompts · viking carvings, clockwork machines</td></tr>
<tr><td><strong>e-commerce</strong></td><td>01 prompt · macro product photography</td></tr>
<tr><td><strong>infographic</strong></td><td>01 prompt · scientific lab scenes</td></tr>
<tr><td><strong>scenes</strong></td><td>10 prompts · otaku rooms, fisheye, liquid pours</td></tr>
</table>

## anatomy of a prompt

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

swap any leaf. keep the rest. the structure does the heavy lifting.

## three to try first

— [**luxury hotel mirror selfie**](./pro%20json.md#profile--avatar---luxury-hotel-mirror-selfie) · parametric, iphone-realistic, warm 3200K room light

— [**otaku room scene**](./pro%20json.md#detailed-mirror-selfie-otaku-room-scene) · full room + wardrobe + camera spec, blue tone

— [**steampunk clockwork**](./pro%20json.md#game-asset---steampunk-miniature-clockwork-machine) · turn any subject into a brass miniature

---

<div align="center">

<sub>

licensed **cc by 4.0** · structure inspired by <a href="https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts">youmind-openlab</a>

if a prompt infringes, open an issue — removed the same day

<br/>

<em>star the repo if you ship something beautiful with it</em>

</sub>

</div>
