# NEET2Doctor — Content Repository (`neet-content`)

> **Important Security Note:** This public repository stores **ONLY** study question JSON files, optional WebP diagrams, `notifications.json`, and legal pages (`privacy.html`, `terms.html`, `about.html`) for jsDelivr CDN / GitHub Pages delivery (`₹0` hosting cost). **Never** upload Android source code, `.jks`/`.keystore` files, `keystore.properties`, `google-services.json`, or API keys here.

## Folder Structure

```text
neet-content/
├── index.json                       # Master catalog (app downloads this on launch)
├── chapters/                        # Chapter-wise MCQ JSON packs
│   └── chem_thermodynamics.json
├── pyqs/                            # Year-wise NEET Previous Year Papers (e.g., pyq_neet_2024.json)
├── mocks/                           # 180-question Full Mock papers (e.g., full_mock_01.json)
├── weekly/                          # Sunday Live Test papers (linked from Firebase Remote Config)
│   └── neet_weekly_01.json
├── diagrams/                        # Optional lightweight WebP diagrams
├── privacy.html                     # Privacy Policy page for Google Play Store
└── README.md
```

## Syllabus Coverage in `index.json` (82 Chapters — ~19 KB)

- **Biology (32):** Class 11 (19) + Class 12 (13) — `bio_cell_unit_of_life` is bundled inside the APK.
- **Physics (29):** Class 11 (14) + Class 12 (14) + `Experimental Skills` (NMC Unit 20) — `phy_electrostatics` is bundled inside the APK.
- **Chemistry (21):** Class 11 (9) + Class 12 (10) + `p-Block Elements` (NMC Unit 10) + `Principles Related to Practical Chemistry` (NMC Unit 20) — `chem_thermodynamics.json` is already live here as a sample pack.

> Add the matching `chapters/<id>.json` file for each pending chapter in `index.json` (and update `questionCount`, `durationSec`, `sizeKb`, and bump `"version"`).

## How to Add a New Chapter / PYQ / Full Mock

1. Create a JSON file inside `chapters/`, `pyqs/`, `mocks/`, or `weekly/` using the exact schema below.
2. Add an entry for it inside `index.json` (`items` array) and bump `"version"` by `+1`.
3. Push to `main`. jsDelivr serves it automatically at:
   `https://cdn.jsdelivr.net/gh/shaiman81/neet-content@main/<path>`

## Allowed Field Values

- `subject`: `"Biology"`, `"Physics"`, or `"Chemistry"`
- `classLevel`: `11` or `12`
- `type`: `"CHAPTER"`, `"PYQ"`, `"FULL_MOCK"`, or `"WEEKLY"`
- `year`: integer (only needed for `PYQ`, e.g., `2024`)
- `options`: array of **at least 4 strings**
- `correctIndex`: `0`, `1`, `2`, or `3` (0-based index)
- `diagramUrl`: `null` or full `https://...webp` URL

## Example `index.json` Entry

```json
{
  "id": "bio_molecular_inheritance",
  "title": "Molecular Basis of Inheritance",
  "subject": "Biology",
  "classLevel": 12,
  "type": "CHAPTER",
  "questionCount": 45,
  "durationSec": 2700,
  "sizeKb": 48,
  "jsonUrl": "chapters/bio_molecular_inheritance.json"
}
```
