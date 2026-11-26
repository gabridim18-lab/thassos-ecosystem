# Miltos Restaurant — Thassos ecosystem

**Category:** `restaurants` · **Folder:** `destinations/thassos/restaurants/miltos-restaurant/`
**Status:** prepared / inactive — not merged into any repository or published.

## Files

- `restaurant.json` — listing and polished descriptions in RO, EN, EL, DE, BG, SR.
- `catalog-entry.json` — restaurant directory card; `active=false`.
- `imagini_manifest.json` — 11 exact uploaded names; only the extension becomes `.webp`.
- `menu.json` — empty pending an official current menu; no made-up prices.
- `nearby-location-link-proposal.json` — area card proposal, not an automatic beach link.
- `sources.json` — user-supplied information and public identity cross-check.
- `previzualizare.html` — responsive **self-contained HTML** with language picker and local photo placeholders.
- `PHOTO_OVERLAP_WARNING.md` — photo attribution caution, see below.
- `DE_CONFIRMAT.md` — editorial checks prior to activation.
- `images/` — empty. You convert and supply the binary WebP files.

## IMPORTANT: Overlap with prior restaurant

**10 of 11 submitted PNGs have exactly the same file contents as the previous Cafe Pizza Restaurant Grill Kallirachi photo batch.** The names carry `(1)` in this upload; that suffix is deliberately preserved in the expected WebP names. This is an overlapping/possibly accidental upload, not proof that the photos belong to Miltos. Only `Tavernă mediteraneană cu platou de fructe de mare.png` does not match the previous 10. It is a **provisional hero candidate**, pending attribution/permission.

The manifest includes all 11 provided files as requested, but `shouldPublishAutomatically=false`; review their origin before enabling public gallery images. Especially `Terasa Kallirachi pe promenada marină(1)` visibly refers to **Kallirachi**, not Miltos.

## Image workflow

1. Convert the **11 source PNGs** to WebP yourself without changing the images.
2. Keep the original names character-for-character, including accents, spaces, capitalization and `(1)`; change only `.png` to `.webp`.
3. Copy them to `destinations/thassos/restaurants/miltos-restaurant/images/`.
4. Verify all 11 file names against `imagini_manifest.json` (do not rename for short slugs).
5. Confirm photo ownership/venue attribution, then choose which gallery entries to publish. Do **not** activate the listing before this check.
6. Verify the actual repository folder conventions before adding catalog links; nothing has been modified in GitHub.

**Important:** Changing the filename extension in JSON does not convert the actual PNG data.

## Editorial limits

- Miltos is a traditional taverna near Skala Kallirachis central square/harbour, **not** the adjacent Cafe Pizza Restaurant Grill Kallirachi and not a beach bar.
- Exact GPS coordinates were not supplied and have been left null. The Google Maps link uses a business-name search, not another business's coordinates.
- Hours: Monday `01:00–23:00` looks anomalous in the source. All times are unverified seasonally and disabled for public 'Open now'.
- €15–20/person is only an indicative user-supplied snapshot; no verified menu or product prices.
- No live Google rating or full reviews, and no public phone number inside descriptions/preview.
- Reservation requests and food ordering are **not** activated.
