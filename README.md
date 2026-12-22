# Rikudo91 — Feather & AltStore App Source

Add this single URL in **Feather → Sources → `+`** to get **Qtob** and all future **Rikudo91** apps & updates in one place:

```
https://raw.githubusercontent.com/Rikudo91/feather-source/main/source.json
```

## Adding More Apps
Add a new object inside the `"apps": [ ... ]` array in [`source.json`](source.json) with:
- `name`
- `bundleIdentifier`
- `developerName`: `"Rikudo91"`
- `subtitle` & `localizedDescription`
- `tintColor` (6-char hex without `#`)
- `versions[]` with `version`, `date`, `downloadURL` (pointing to a **public** GitHub Release `.ipa`), and `size`

## Current Apps
- **Qtob** (`com.arabicbookocr.qtob`) — Arabic AI OCR, EPUB 3 Reader & KOReader Sync
