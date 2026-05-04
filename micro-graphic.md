# 🔬 Micro Graphic

> A reproducible Nano Banana Pro JSON prompt for **micro-graphic** visuals —
> tiny, dense, ultra-detailed infographic compositions designed to read at
> thumbnail scale and reward zoom.

---

## Micro Graphic - Compact Photorealistic Infographic Card

A pocket-sized infographic: a single subject, isolated on a clean
substrate, surrounded by orbiting micro-callouts, measurement ticks,
and crisp typographic labels. Designed for social posts, slide decks,
and product cards where every pixel has to earn its place.

```json
{
  "prompt": {
    "meta": {
      "category": "micro-graphic",
      "format": "compact infographic card",
      "aspect_ratio": "1:1",
      "render_quality": "ultra-detailed, 8k, photoreal hero + crisp vector overlays"
    },
    "subject": {
      "hero": "{argument name=\"subject\" default=\"a single ripe banana\"}",
      "treatment": "studio-lit hero photograph, isolated, tack-sharp focus, soft natural shadow beneath",
      "scale": "occupies ~55% of the frame, centered, slight 8° rotation for visual rhythm"
    },
    "environment": {
      "substrate": "off-white paper texture (#F4F1EA), faint horizontal fiber grain",
      "grid": "subtle 12-column dotted grid, 6% opacity, behind all content",
      "border": "1px hairline frame, 32px inner padding"
    },
    "graphic_system": {
      "callouts": [
        {
          "anchor": "top-left",
          "label": "{argument name=\"callout_1\" default=\"peel · 35% mass\"}",
          "leader_line": "thin 1px charcoal, 90° elbow"
        },
        {
          "anchor": "top-right",
          "label": "{argument name=\"callout_2\" default=\"≈ 105 kcal\"}",
          "leader_line": "thin 1px charcoal, diagonal"
        },
        {
          "anchor": "bottom-right",
          "label": "{argument name=\"callout_3\" default=\"K⁺ 422 mg\"}",
          "leader_line": "thin 1px charcoal, 90° elbow"
        },
        {
          "anchor": "bottom-left",
          "label": "{argument name=\"callout_4\" default=\"pH 5.0–5.3\"}",
          "leader_line": "thin 1px charcoal, diagonal"
        }
      ],
      "measurement_ticks": "fine ruler marks along the right edge, 2mm increments, charcoal #1A1A1A",
      "micro_chart": {
        "type": "horizontal bar",
        "position": "bottom-center",
        "width_pct": 38,
        "label": "{argument name=\"chart_label\" default=\"ripeness curve\"}",
        "data_points": 5
      },
      "index_number": {
        "value": "{argument name=\"index\" default=\"№ 01 / 47\"}",
        "position": "top-center",
        "treatment": "small caps, letter-spaced, charcoal"
      }
    },
    "typography": {
      "primary": "humanist sans-serif, 12pt, charcoal #1A1A1A, tight tracking",
      "secondary": "monospaced, 9pt, mid-grey #6B6B6B, all caps for units",
      "accent": "single warm accent #E2A93B used only for the hero color callout"
    },
    "lighting": {
      "type": "soft overhead studio softbox",
      "temperature": "5200K",
      "shadow": "diffuse contact shadow only, no rim light"
    },
    "camera_framing": {
      "shot_type": "flat-lay top-down",
      "framing": "centered, generous negative space",
      "focus": "edge-to-edge sharpness, no depth-of-field falloff"
    },
    "mood": {
      "energy": "calm, editorial, museum-label precision",
      "realism": "photoreal hero · vector-clean overlays · zero glow"
    },
    "negative_prompt": [
      "3D bevels",
      "drop shadows on text",
      "gradient backgrounds",
      "stock-icon style",
      "cluttered layout",
      "blurry typography",
      "warped leader lines",
      "watermarks",
      "lens flare",
      "AI-glow halos"
    ]
  }
}
```

---

## How to use

1. Swap `subject` for any hero object — fruit, gadget, sneaker, molecule.
2. Rewrite the four `callout_*` strings with real data points.
3. Keep the schema. The grid, ticks, and typography do the editorial work.
4. Paste into Gemini / Nano Banana Pro and ship.

---

## Why "micro" graphic?

Most infographics try to say everything. A micro graphic says **one thing
precisely** — one hero, four facts, one chart, one accent color. It reads
in a feed, survives a thumbnail, and rewards a closer look.

---

<sub>part of the **Nano Banana Pro · Prompt Archive** ·
[← back to README](./README.md) ·
[browse all 47 prompts →](./pro%20json.md)</sub>
