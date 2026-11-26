# Black Aroma — Thassos ecosystem (Restaurants)

**Folder:** `destinations/thassos/restaurants/black-aroma/`  
**Type:** `restaurant` · **Subcategory:** `cafe-restaurant` · **Location:** Skala Kallirachis  
**Status:** prepared / inactive / not published.

## Files

- `restaurant.json` — listing, SEO and original editorial descriptions in RO, EN, EL, DE, BG, SR.
- `catalog-entry.json` — one Restaurants catalog card (no duplicate Café listing).
- `imagini_manifest.json` — 10 exact photo base names; `.png` replaced with `.webp`; includes original sizes and orientation.
- `menu.json` — indicative selection from the **2021** menu, **no prices**, not marked as current.
- `nearby-location-link-proposal.json` — optional area link; does not alter existing beach files.
- `sources.json` — provenance and limitations.
- `previzualizare.html` — local bilingual/multilingual preview; displays placeholders until you copy WebP images.
- `DE_CONFIRMAT.md` — checks before publishing.
- `images/` — empty folder for your WebP images.

## Copy images, preserving exact orientation

1. Convert the 10 supplied PNG photos to **real WebP files** (do not only change the extension).
2. Keep the **same base name**, including diacritics, spaces and letter case; change only `.png` to `.webp`.
3. Keep **8 landscape and 2 portrait** orientations. Do not crop, rotate, stretch, replace or invent visual content.
4. Copy the WebP files to `destinations/thassos/restaurants/black-aroma/images/`.
5. `imagini_manifest.json` contains every expected exact name, source dimensions, image role and orientation. Open `previzualizare.html` locally after copying the files to check them.
6. One photograph (`Masă de cafenea cu burger și cartofi prăjiți.webp`) visibly bears **Miltos Restaurant** branding and is **excluded** from the listing gallery pending attribution verification. Keep its file in the folder only if you want to resolve that issue later.

**Important:** ZIP has no PNGs or WebP photos inside. The directory is represented by `.gitkeep`.

## Activation

After supplying the images and confirming publication rights and business details, change `active` to true in the correct catalog/listing records and `mediaMissing` to false in `catalog-entry.json`. Check against your live repository conventions before merge. No existing file is automatically modified.
