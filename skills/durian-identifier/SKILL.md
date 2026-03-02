---
name: durian-identifier
description: >
  Identify durian varieties from images. Given a photo of a durian (whole fruit, opened flesh, or both),
  this skill identifies the variety name and provides key characteristics including flavor profile,
  texture, color, origin, price tier, and season. Use this skill whenever the user uploads a durian
  image and asks "what type of durian is this?", "identify this durian", "which durian variety?",
  "what durian am I eating?", or any request involving visual identification of durian fruit.
  Also trigger when the user mentions "durian identification", "durian recognition", "durian species",
  or uploads a spiky tropical fruit image asking for identification. Works with images of whole
  uncut durians, opened durians showing flesh, durian flesh on plates, or packaged durian products.
---

# Durian Variety Identifier

## Overview

This skill identifies durian varieties from uploaded images by leveraging Claude's vision capabilities
combined with a structured knowledge base of 30+ durian cultivars. It analyzes visual cues such as
husk shape, thorn pattern, flesh color, flesh texture, stem characteristics, and overall size to
determine the most likely variety.

## How It Works

```
Image Input → Visual Analysis → Match Against Knowledge Base → Identification Report
```

### Step 1: Receive and Validate Image

1. Check that the user has uploaded an image file (PNG, JPG, JPEG, WEBP)
2. Confirm the image contains a durian (whole fruit, opened, or flesh)
3. If no image is present, ask the user to upload one

### Step 2: Analyze Visual Characteristics

Examine the image for these identification markers:

**Whole Fruit (External) Cues:**
- **Husk shape**: Round, oval, oblong, heart-shaped
- **Thorn pattern**: Pointed/sharp, broad/flat, pyramidal, dense/sparse
- **Thorn color**: Green, yellow-green, brown-tipped
- **Size**: Small (1-2kg), Medium (2-3kg), Large (3-5kg+)
- **Stem**: Long, short, thick, thin
- **Seam lines**: Visible or subtle split lines between segments

**Opened Fruit (Internal) Cues:**
- **Flesh color**: Pale yellow, golden yellow, deep orange, white, reddish
- **Flesh texture**: Creamy/smooth, fibrous, sticky, watery, custard-like
- **Seed size**: Large, medium, small relative to flesh
- **Flesh coverage**: Thick or thin layer around seed
- **Aril shape**: Plump and rounded vs flat and thin
- **Number of chambers**: Typically 3-5 visible lobes

### Step 3: Cross-Reference with Knowledge Base

Read the durian variety reference database at `references/durian_varieties.md` to match
observed characteristics against known cultivars.

**Identification Priority:**
1. Flesh color + texture (most distinctive, if visible)
2. Thorn pattern + husk shape (for whole fruit)
3. Size and overall shape
4. Geographic/context clues (packaging labels, market setting)

### Step 4: Generate Identification Report

Output the following structured report:

```
🍈 DURIAN IDENTIFICATION REPORT
═══════════════════════════════════

📌 Identified Variety: [Name] ([Code if applicable])
📊 Confidence: [High / Medium / Low]

🔑 KEY CHARACTERISTICS
────────────────────────
• Origin:        [Country/Region]
• Flesh Color:   [Description]
• Flavor Profile: [Sweet/Bitter/Bittersweet/Fermented etc.]
• Texture:       [Creamy/Fibrous/Sticky etc.]
• Aroma:         [Mild/Strong/Pungent]
• Seed Size:     [Small/Medium/Large]
• Season:        [Peak months]
• Price Tier:    [$ / $$ / $$$ / $$$$]

📝 DESCRIPTION
────────────────
[2-3 sentence description of this variety, what makes it special,
and how it compares to other popular varieties]

💡 FUN FACT
────────────
[An interesting fact about this variety]

⚠️ IDENTIFICATION NOTES
────────────────────────
[Any caveats — e.g., "Only the flesh is visible; external confirmation
would increase confidence" or "Could also be X variety due to similar
flesh color"]
```

### Step 5: Handle Edge Cases

- **Multiple durians in image**: Identify each separately if they appear to be different varieties
- **Unclear image**: State what can and cannot be determined; ask for additional photos
- **Non-durian fruit**: Politely inform user this is not a durian and offer to identify what it might be
- **Processed durian** (chips, paste, candy): Identify if possible, note processing limits identification
- **Low confidence**: Provide top 2-3 candidates with reasoning for each

## Important Notes

- Durian identification from images alone is inherently uncertain — many varieties look similar externally
- Flesh characteristics (color, texture) are far more diagnostic than husk appearance
- Always provide confidence level and alternative possibilities
- Regional labeling practices may differ (e.g., "Musang King" in Malaysia = "Mao Shan Wang" in China/Singapore)
- Cross-check with `references/durian_varieties.md` for the full knowledge base
