# Concierge — Accessible Places Curator

**Concierge** is a self-contained, single-file web application (`concierge.html`) for curating, filtering, and sharing mobility-friendly local guides for any geographical area. Designed with a refined **Liquid Glass** UI and a true multicolor semantic theming system, it runs completely client-side with zero backend dependencies.

---

## 1. Key Features

### Multi-Region Guide Management
- Switch between regional guides using the top dropdown.
- Create new blank guides or duplicate an existing guide as a starting template.
- Rename, update subtitles, or delete custom guides via **Manage** (safeguards prevent deleting the last remaining guide).
- Ships with the **Monmouth County & Surroundings, NJ** sample guide containing **20 pre-loaded locations**, including waterfront strolls, zero-step dining, historic sites, indoor cultural venues, and winter-open libraries.

### Location Discovery & Filtering
- **Category Pills:** Filter by *All*, *Waterfront & Parks*, *Dining & Easy Arrival*, *Historic & Architecture*, *Indoor & Cultural*, *Quiet Retreats & Libraries*, or *Custom*.
- **Mobility & Comfort Chips:** Combine filters for *Paved / Smooth*, *Close Parking / Valet*, *Step-Free Entry*, *Frequent Benches*, *Indoor / Weather-Proof*, and *Free Admission*.
- **Search & Sort:** Live keyword search across names, towns, surfaces, parking details, hours, and personal notes. Sort by Curated Order, Name (A–Z), Category, Saved First, or Free First.
- **View Modes:** Toggle between **Grouped by Theme** (color-coded glass sections) and **Unified Grid**.
- **Interactive KPI Strip:** Clickable counters for *Total Places*, *My Visit List*, *Visited*, and *Indoor / Winter*.

### Rich Location Cards & Personalization
- **Hero Photography:** 16:10 hero photos on every card and inside the Details modal, with graceful fallback gradients if an image fails to load.
- **Structured Mobility Matrix:** Scannable breakdown of *Surface & Terrain*, *Parking & Arrival*, and *Hours & Highlights*.
- **Visit Tracking & Notes:** Toggle **Save** (*On Visit List*) and **Mark Visited**, plus inline auto-saving personal visit notes.
- **Full CRUD:** Add, edit, and delete places via the **Add Place** modal, including custom image URLs.
- **Google Maps & Print Support:** One-click Google Maps links and a clean print stylesheet (`Print Packet`) that strips glass effects and ambient orbs for crisp printing.

---

## 2. Theming & Liquid Glass System

All appearance controls live on the dedicated **Settings** page (`Discover` | `Settings`):

- **Color Mode Toggle:** 3-way segmented selector for **Light**, **Dark**, or **System** (respects `prefers-color-scheme`).
- **5 Multicolor Palette Presets:**
  - **Botanical Garden** *(Default)* — Mint-cream / deep forest canvas with vivid pink, cornflower blue, marigold, lavender, and sage accents.
  - **Obsidian Glass** — Sleek neutral monochrome with cool slate highlights.
  - **Copper & Sand** — Warm coastal tones with sea-glass teal, dusty blush, and mocha.
  - **Glacial Cyan** — Crisp ocean blues paired with ice mint and arctic indigo.
  - **Aurora Violet** — Twilight violet, cyan spark, magenta, and emerald accents.
- **6 Semantic Color Tokens:** Every theme defines `--c-1` through `--c-6` (along with `-soft` and `-border` variants) so categories, KPI cards, filter chips, card rims, and mobility labels each showcase distinct, harmonious hues.
- **Translucent Multitone Buttons:** `.glass-pill` controls feature layered translucent gradients, frosted `backdrop-filter` blur, crisp specular inner rims, and diagonal glint sweeps on hover.
- **Fine-Tuning Controls:**
  - **Glass Blur Intensity** slider (`4px`–`44px`)
  - **Glass Opacity / Frost** slider (`50%`–`130%`)
  - **Reduced Motion** toggle (pauses drifting background orbs and transitions)
  - **Card Density** selector (*Comfortable* / *Compact*)

---

## 3. Data Persistence & Export / Import

Concierge stores all data locally in your browser's `localStorage`:
- **Primary Key:** `concierge_v1_store`
- **Legacy Migration:** Automatically reads from `lumen_atlas_v2_botanical_store` if present so previously saved guides and preferences are preserved.

### Storage Schema
```json
{
  "settings": {
    "mode": "light | dark | system",
    "theme": "botanical | obsidian | copper | cyan | violet",
    "blur": 24,
    "alpha": 100,
    "reducedMotion": false,
    "density": "comfortable | compact"
  },
  "profile": {
    "name": "Concierge Explorer",
    "email": ""
  },
  "activeGuideId": "monmouth-nj",
  "guides": [
    {
      "id": "monmouth-nj",
      "name": "Region Name",
      "subtitle": "Description",
      "isSample": true,
      "places": [
        {
          "id": "unique-id",
          "name": "Place Name",
          "town": "City, ST",
          "category": "Waterfront & Parks",
          "cost": "Free | Low-Cost | Moderate | Upscale",
          "imageUrl": "https://...",
          "surface": "Terrain details",
          "parking": "Arrival details",
          "hours": "Hours & highlights",
          "features": ["paved", "parking", "stepfree", "benches", "indoor", "free"],
          "saved": false,
          "visited": false,
          "notes": ""
        }
      ]
    }
  ]
}
```

### Export & Sync Options (Settings → Data, Export & Google Keep Sync)
- **Google Keep Checklist:** Generates a plain-text checklist (`[ ]` / `[x]`) ready to copy and paste directly into Google Keep or Apple Notes.
- **Current Guide JSON / All Guides JSON:** Export a single region or your entire multi-region store.
- **Import `.json`:** Restore a full backup or append a single exported guide.

---

## 4. Technical Stack & Google Sites Deployment

- **Architecture:** Single-file HTML5 + embedded CSS3 + vanilla ES6 JavaScript.
- **External Assets:** Tailwind CSS CDN, Google Fonts (*Space Grotesk* and *Inter*), and Unsplash hero photography.
- **Updating in Google Sites:** Because Google Sites embeds are one-way snapshots (not live-synced), keep one main Google Site draft:
  1. Open your Google Site and select the embedded HTML block.
  2. Click the **Edit code (pencil)** icon.
  3. Replace the existing markup with the full contents of `concierge.html`.
  4. Click **Save** and **Publish**. Your published URL and sharing permissions remain unchanged.

---

## 5. Changelog
- **Concierge v1.0 (Current):**
  - Fixed header `/* Brand */` comment syntax error to a valid HTML comment (`<!-- Brand Identity -->`).
  - Restored full `defaultStore()`, `renderAll()`, and `renderDirectory()` functions with all 20 Monmouth County & Surroundings sample locations.
  - Added translucent multitone gradient buttons (`.glass-pill`) powered by each theme's semantic color tokens.
  - Standardized default profile initials to `CE` (*Concierge Explorer*).
  - Added standalone `README.md` documentation package.
