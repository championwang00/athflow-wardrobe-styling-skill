---
name: athflow-wardrobe-styling
description: Rule-based outfit styling and color-coordination skill blending Athflow, Sporty Minimalism, Clean Fit, and urban Gorpcore. Use when assembling complete daily outfits from a personal wardrobe, scoring color harmony, enforcing style compatibility, balancing weather comfort, or generating flat-lay / try-on styling instructions without relying on expensive LLM calls.
---

# Athflow × Sporty Minimalism × Clean Fit Wardrobe Styling Skill

A structured, zero-LLM outfit coordination and color-palette skill designed for personal wardrobe apps, styling assistants, and daily outfit engines. It bridges **Athflow** (fluid comfort + tailored calm), **Sporty Minimalism** (clean lines, minimal logos), **Clean Fit** (intentional proportions), and **Urban Gorpcore** (functional technical outerwear in city settings).

## 1. Outfit Structure & Weather Layering

Build outfits in a consistent body-order sequence:
`Outerwear (weather-dependent) → Top / Mid-layer → Bottoms → Footwear → Accessories (optional)`

- **Temperature Bands (Average Daily Temp)**:
  - `< 8°C (Freezing)`: Heavy outer (down, wool coat, technical shell/parka) + warm knit/hoodie/sweater + full-length trousers + closed shoes/boots. Heavily penalize shorts, sandals, and thin tees.
  - `8–15°C (Cool)`: Light-to-mid outer (windbreaker, blazer, denim/work jacket, cardigan) + long-sleeve top/shirt/knit + full-length trousers.
  - `15–21°C (Mild)`: Optional light outer (~50% of outfits for layering variety) + shirt/tee/thin knit + full-length trousers.
  - `21–27°C (Warm)`: No heavy outer; breathable tee/shirt/quick-dry top + relaxed trousers or shorts.
  - `> 27°C (Hot)`: Lightweight short-sleeve/linen/quick-dry top + shorts or airy wide trousers + breathable sneakers/sandals.
- **Rain & Wind Adjustments**:
  - Prioritize technical shells, water-resistant leather/nylon, dark/charcoal tones, and weather-resistant footwear.
  - Penalize light canvas, white/off-white suede, and easily stained fabrics on rainy days.

## 2. Five-Family Color Harmony System

Classify every garment into one of **5 color families**:

1. **Achromatic Base (`achromatic`)**: Black, white, heather grey, charcoal, silver.
2. **Warm Neutrals (`warmNeutral`)**: Cream, off-white, oatmeal, beige, khaki, taupe, camel, brown.
3. **Cool / Denim Blues (`coolDenim`)**: Sky blue, dusty/haze blue, navy, indigo, denim.
4. **Earth / Utility Greens (`earthGreen`)**: Sage green, olive, army green, pine, moss.
5. **Sporty Accents (`accent`)**: Red, burnt orange, signal yellow, cobalt, purple, pink.

### Scoring Rules
- **3-Color-Family Cap**: Keep an entire outfit within **2–3 color families**; penalize outfits exceeding 3 families.
- **Tonal & Monochrome Priority (`+4.5`)**: All-achromatic or 1 color family anchored by achromatic pieces (e.g., charcoal shell + heather grey knit + black trousers) elevates technical and athletic fabrics.
- **Signature Blue × Earth Green Clean Fit (`+5.0`)**: Sky/haze blue top paired with sage/olive trousers and a crisp white/black anchor.
- **Low-Saturation Relaxed Palette (`+3.5`)**: Warm neutrals (oatmeal/khaki/cream) combined with achromatic or denim tones.
- **Single-Accent Discipline (`+3.5` for 1, `-8.5` for ≥2)**: Allow at most **one** high-saturation accent item (e.g., a red hoodie or orange sneaker heel tab) against an achromatic base; strictly penalize competing bright accents.

## 3. Style Compatibility & Mix-and-Match Guardrails

Assign each item a style vibe:
- **Technical / Gorpcore (`technical`)**: Windbreakers, shells, quick-dry trousers, nylon parachute pants, technical trail runners.
- **Athleisure (`athleisure`)**: Hoodies, sweatpants, athletic shorts, lifestyle/running sneakers, unstructured caps.
- **Clean Minimal (`cleanMinimal`)**: Crisp shirts, relaxed blazers, heavy-gauge knits, straight/wide cotton trousers, wool coats, loafers.
- **Versatile Basics (`versatile`)**: Heavyweight white/black tees, minimalist bags, sunglasses, watches.

### Encouraged Cross-Style Formulas (`+4.0`)
- **Athflow (Clean Minimal × Athleisure)**: Structured blazer or overcoat + heavyweight tee/hoodie + clean running/court sneakers.
- **Urban Trail Minimalist (Technical × Clean Minimal)**: Muted technical windbreaker or shell + relaxed straight cotton trousers + minimalist sneakers.

### Hard Clashes to Block (`-16.0`)
- Tailored formalwear (blazers, wool overcoats, leather dress shoes/loafers) paired with pure gym/compression wear (compression tights, short running shorts).

## 4. Texture Contrast & Sandwich Layering

- **Texture Contrast (`+3.0`)**: Especially in monochrome/neutral looks, pair crisp/matte technical fabrics (nylon, shell, denim, suiting) against soft/draped textures (heavy cotton, knitwear, fleece, washed twill).
- **Sandwich Layering (`+3.0`)**: When wearing an outer layer, favor a crisp white, cream, or light-grey base tee/shirt peeking cleanly at the collar or hem.

## 5. Personal Co-Occurrence & Anti-Repetition

- **Historical Co-Occurrence Affinity (`+3.0` per pair)**: Learn item pairs that the user has previously worn together successfully; boost those natural pairings when composing fresh combinations.
- **Anti-Repetition Memory**:
  - Penalize items worn within the **past 7 days** (`-7.0`).
  - Penalize items surfaced in the **previous recommendation batch** (`-8.0`) and core items already used in the **same batch** (`-14.0`).
- **Proven Outfit Ratio (≥ 50% History-First)**:
  - For daily recommendations (e.g., 6 options), surface **≥ 50% proven weather-matched past outfits** (defaulting the #1 pick to a proven outfit when available), interleaved with freshly composed combinations from the rules above.
- **Controlled Weighted Sampling**: Sample probabilistically from the top 60% of scored candidates so results stay stylish and weather-appropriate while never feeling rigid.

## 6. Visual Try-On & Flat-Lay Proportion Rules

- **Real On-Body Fit Context**: When generating AI try-on previews for a new combination, include the user's real past worn photos of the selected garments (up to the model's reference limit) strictly as drape, hem/sleeve/trouser length, looseness, and scale references—without copying unrelated clothes from those photos.
- **Flat-Lay Relative Scale (Anchored to Main Top = `0.86 × 0.80`)**:
  - Trousers: `0.68 × 0.80` (layered naturally at bottom-right without shrinking the top)
  - Large Bags (tote/backpack/messenger): `0.54 × 0.58`
  - Standard Bags (crossbody/shoulder): `0.46 × 0.50`
  - Mini Bags / Pouches: `0.28 × 0.28`
  - Headwear: `0.44 × 0.38`
  - Footwear: `0.32 × 0.23`
  - Socks / Mid Accessories: `0.30 × 0.30`
  - Eyewear: `0.19 × 0.14`
