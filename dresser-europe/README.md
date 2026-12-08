# Henry Eeles Dresser, *A History of the Birds of Europe* (1871–1896)

Nine volumes (Volumes II–VIII plus Volume IX Supplement; Volume I holds introductory matter, subscriber lists, and indices) and 723 plate leaves (plates 1–722 plus unlisted extra plate `599A`). Hand-coloured lithographs drawn and lithographed mainly by John Gerrard Keulemans, Joseph Wolf, Edward Neale, William Matthew Hart, Joseph Smit, and John Nugent Fitch, and printed by M. & N. Hanhart and Mintern Bros. in London.

**Copy:** Smithsonian Libraries and Archives, scanned for the Biodiversity Heritage Library ([title 14169](https://www.biodiversitylibrary.org/bibliography/14169)):
- Volume II (`historyofbirdsof12dres`): Plates 1–95
- Volume III (`historyofbirdsof13dres`): Plates 96–181
- Volume IV (`historyofbirdsof14dres`): Plates 182–273
- Volume V (`historyofbirdsof15dres`): Plates 274–363
- Volume VI (`historyofbirdsof16dres`): Plates 364–455
- Volume VII (`historyofbirdsof17dres`): Plates 456–544
- Volume VIII (`historyofbirdsof18dres`): Plates 545–633 (including `599A`)
- Volume IX, Supplement (`historyofbirdsof19dres`): Plates 634–722

Public domain. Credit: *Smithsonian Libraries and Archives, via the Biodiversity Heritage Library.*

## Files

- **`plates.csv`**: one row per plate leaf (723 rows). Holds the List of Plates' name, engraved caption, volume, BHL barcode/item/leaf/PageID, links to the BHL page and open-data JP2 scan, orientation and rotation (`rotate: 90` for landscape plates), release asset filenames (`sheet_asset` and `crop_asset`), and normalized `imprint`.
- **`species.csv`**: 784 plate × modern species rows (eBird/Clements 2025 taxonomy, common names, Wikidata, GBIF, Avibase, and BirdNET identifiers).
- **`credits.csv`**: one row per plate, name, and role, generated from `plates.csv` by [`tools/credits.py`](../tools/credits.py).
- **`sources/`**: working records (`general-list.csv`, `plate-leaves.csv`, `crosswalk.csv`, `decisions.csv`, `imprints.csv`).

## How the plates and names were checked

1. **Leaves & scans:** Every plate leaf was located from the BHL METS structural maps (`_bhlmets.xml`) and cross-checked against each volume's List of Plates and BHL `GetPageMetadata`. Landscape plates bound sideways were rotated 90° upright, paper backgrounds whitened, and art crops trimmed clear of captions, plate numbers, and margin specks.
2. **Captions & imprints:** Engraved captions and corner credit lines were read with OCR and verified against the full-sheet scans; plates without an engraved credit line carry `no credit line engraved` in `notes` and `sources/imprints.csv`. `caption_checked` is `yes` for all 722 plates carrying an engraved caption (Plate 368 has no engraved caption on the sheet and is `caption_checked: no`).
3. **Taxonomy:** Historical binomials were resolved to eBird/Clements 2025 via exact matches, GBIF Backbone synonyms, and manual verification of splits, composite plates, and ambiguous names.

## Traps & special plates

- **Plate `599` and `599A` (Vol. VIII):** Volume VIII contains two separate plates numbered 599: leaf 498 (`599`, adult *Hydrocoloeus minutus*) and leaf 500 (`599A`, juvenile *Hydrocoloeus minutus*, unlisted in the preliminary List of Plates).
- **Plate `262` (Vol. IV):** An uncolored anatomical plate illustrating *Corvus* bills and heads across four species (*C. ruficollis*, *C. corone*, *C. corax*, *C. rhipidurus*).
- **Hybrids (`489`, `659`):** Plate 489 includes both a barren female *Tetrao urogallus* and a *Lyrurus tetrix × Tetrao urogallus* hybrid (`confidence: none`). Plate 659 (*Parus pleskei*) depicts the *Cyanistes caeruleus × C. cyanus* hybrid (`confidence: none`).
- **Plates without engraved Latin:** Plates `38`, `40`, `75`, and `135` carry English captions only on the engraved plate (`caption_latin` is empty).
