# Changelog

**English** · [Bahasa Indonesia](CHANGELOG.id.md)

Commit-by-commit change history and modified files in this repository (newest first).

Status legend: `A` Added · `M` Modified · `D` Deleted · `R` Renamed

## Contents

- [2026-12-18: Defer CNN gallery and inference assets](#2026-12-18-defer-cnn-gallery-and-inference-assets)
- [`8aae0a2` (2026-12-16): Manage files location](#8aae0a2-2026-12-16-manage-files-location)
- [`dad3405` (2026-12-14): Add MIT License](#dad3405-2026-12-14-add-mit-license)
- [`5d05669` (2026-12-12): Report CNN validation and timing at each checkpoint](#5d05669-2026-12-12-report-cnn-validation-and-timing-at-each-checkpoint)
- [`f7adfef` · 2026-12-08 — Convolution-kernel favicon and cursor](#f7adfef-2026-12-08-convolution-kernel-favicon-and-cursor)
- [`cf4a147` · 2026-12-07 — Standardize topbar control pill and expand changelogs](#cf4a147-2026-12-07-standardize-topbar-control-pill-and-expand-changelogs)
- [`ac47a99` · 2026-12-06 — Add bilingual per-commit changelogs and link from READMEs](#ac47a99-2026-12-06-add-bilingual-per-commit-changelogs-and-link-from-readmes)
- [`586bffd` · 2026-11-30 — Remove dead dashboard code and CSS, fix build regex and file handles](#586bffd-2026-11-30-remove-dead-dashboard-code-and-css-fix-build-regex-and-file-handles)
- [`cb2969c` · 2026-11-26 — Add key findings summary near top of bilingual README](#cb2969c-2026-11-26-add-key-findings-summary-near-top-of-bilingual-readme)
- [`7a987dd` · 2026-11-20 — Add image input and custom dataset evaluation](#7a987dd-2026-11-20-add-image-input-and-custom-dataset-evaluation)
- [`9343df9` · 2026-11-19 — Drop unused dashboard run files](#9343df9-2026-11-19-drop-unused-dashboard-run-files)
- [`e774694` · 2026-11-19 — Classify images with EfficientNetV2B0 in the browser](#e774694-2026-11-19-classify-images-with-efficientnetv2b0-in-the-browser)
- [`dd537ed` · 2026-11-19 — Accept dropped images anywhere on the page](#dd537ed-2026-11-19-accept-dropped-images-anywhere-on-the-page)
- [`03e707b` · 2026-11-19 — Simplify dashboard dataset, model, and optimizer views](#03e707b-2026-11-19-simplify-dashboard-dataset-model-and-optimizer-views)
- [`88b844a` · 2026-11-19 — Default comparison to EfficientNet results and add Windows build compatibility](#88b844a-2026-11-19-default-comparison-to-efficientnet-results-and-add-windows-build-compatibility)
- [`582b580` · 2026-11-19 — Add EfficientNetV2B0, controlled MLP and CNN experiments, theme toggle, and sidebar drawer](#582b580-2026-11-19-add-efficientnetv2b0-controlled-mlp-and-cnn-experiments-theme-toggle-and-sidebar-drawer)
- [`a3eb6e0` · 2026-11-19 — Add MLP and CNN model switch, collapsible sidebar, and trained models](#a3eb6e0-2026-11-19-add-mlp-and-cnn-model-switch-collapsible-sidebar-and-trained-models)
- [`b56027c` · 2026-11-18 — Update exported dashboard data and .gitignore](#b56027c-2026-11-18-update-exported-dashboard-data-and-gitignore)
- [`6f0942b` · 2026-11-18 — Add dataset switcher, reorganize dashboard data, and rewrite READMEs](#6f0942b-2026-11-18-add-dataset-switcher-reorganize-dashboard-data-and-rewrite-readmes)
- [`82b7015` · 2026-11-17 — Initial upload of CNN optimizer explorer dashboard and results](#82b7015-2026-11-17-initial-upload-of-cnn-optimizer-explorer-dashboard-and-results)

---

## 2026-12-18: Defer CNN gallery and inference assets

The ranking opens before the gallery or model weights are needed. Both language pages and the offline builder use the same lossless image pixels.

### What changed

- **`dashboard/src/app.js`** Share pending loads, keep active comparisons and release idle ONNX sessions after inference.

<details><summary>Changed files (15)</summary>

- `M` `README.md` — List the separate lossless gallery file.
- `M` `dashboard/data/cifar10/data.json` — Reference gallery.png instead of embedding Base64.
- `A` `dashboard/data/cifar10/gallery.png` — Extract the original PNG without re-encoding it.
- `M` `dashboard/data/fashion/data.json` — Reference gallery.png instead of embedding Base64.
- `A` `dashboard/data/fashion/gallery.png` — Extract the original PNG without re-encoding it.
- `M` `dashboard/index.html` — Rebuild the English dashboard from shared sources.
- `M` `dashboard/index.id.html` — Rebuild the Indonesian dashboard from shared sources.
- `M` `dashboard/src/app.js` — Share pending loads, keep active comparisons and release idle ONNX sessions after inference.
- `M` `dashboard/src/build.py` — Embed the PNG again for the offline export.
- `M` `dashboard/src/lab.js` — Share ONNX session handling for batch predictions.
- `M` `docs/README.id.md` — List the separate lossless gallery file.
- `M` `src/export_dashboard.py` — Export the gallery separately from metadata.
- `M` `src/export_effnet_onnx.py` — Read the PNG when checking the official pixel source.
- `M` `docs/CHANGELOG.md` — Record the changes and link the previous commit.
- `M` `docs/CHANGELOG.id.md` — Record the changes and link the previous commit.

</details>

## `8aae0a2` (2026-12-16): Manage files location

Moved Indonesian README and bilingual changelogs into `docs/` and updated internal relative links across documentation.

### Changed files (6)

- `M` `README.md` — Updated relative links and repository structure
- `R` `CHANGELOG.id.md` -> `docs/CHANGELOG.id.md` — Moved from `CHANGELOG.id.md` to `docs/CHANGELOG.id.md`
- `M` `docs/CHANGELOG.id.md` — Backfilled previous commit hash and recorded file reorganization
- `R` `CHANGELOG.md` -> `docs/CHANGELOG.md` — Moved from `CHANGELOG.md` to `docs/CHANGELOG.md`
- `M` `docs/CHANGELOG.md` — Backfilled previous commit hash and recorded file reorganization
- `R` `README.id.md` -> `docs/README.id.md` — Moved from `README.id.md` to `docs/README.id.md`

---

## `dad3405` (2026-12-14): Add MIT License

Added an MIT License for the code, so others may reuse it as long as the copyright notice stays with it. Both READMEs now have a License section, which also says that data, images, and libraries from other sources keep their own terms.

### Changed files (5)

- `A` `LICENSE` — MIT License text with the copyright holders
- `M` `README.md` — Added the License section and listed `LICENSE` in the repository structure
- `M` `README.id.md` — Same changes in Indonesian
- `M` `CHANGELOG.md` — Backfilled the previous commit hash and added this entry
- `M` `CHANGELOG.id.md` — Same changes in Indonesian

---

## `5d05669` (2026-12-12): Report CNN validation and timing at each checkpoint

Epoch 10 reports only the first ten epochs. Stored predictions and test scores are unchanged.

### What changed

- **Method (`src/experiments.py`)** Find the best validation score and sum epoch durations only through the snapshot.
- **Interpretation (`README.md`)** Use the archived class when rounding probabilities produces a tie.

<details><summary>Changed files (9)</summary>

- `M` `CHANGELOG.id.md` — Record this revision and link the preceding commit.
- `M` `CHANGELOG.md` — Record this revision and link the preceding commit.
- `M` `README.id.md` — Use the archived class when rounding probabilities produces a tie.
- `M` `README.md` — Use the archived class when rounding probabilities produces a tie.
- `M` `dashboard/data/cifar10/experiments.json` — Refresh the snapshot metadata without retraining.
- `M` `dashboard/data/fashion/experiments.json` — Refresh the snapshot metadata without retraining.
- `M` `results/controlled_runs.csv` — Refresh the snapshot metadata without retraining.
- `M` `src/experiments.py` — Find the best validation score and sum epoch durations only through the snapshot.
- `M` `src/export_experiments.py` — Find the best validation score and sum epoch durations only through the snapshot.

</details>

## `f7adfef` (2026-12-08): Convolution-kernel favicon and cursor

Replaced the plain blue square favicon with a 3 by 3 convolution kernel and added a matching cursor, edited in the sources and rebuilt with `build.py`.

### What changed

- **Favicon (`dashboard/src/head.html`):** kernel in activation blues on the navy rail colour.
- **Custom cursor (`dashboard/src/base.css`, `dashboard/src/lab.css`, `dashboard/src/app.js`):** SVG data-URI cursor with a hover variant for links and buttons; text fields keep the text cursor and touch screens never show it.
- **Build (`dashboard/index.html`, `dashboard/index.id.html`):** regenerated with `python dashboard/src/build.py`; the committed pages were first confirmed to rebuild byte for byte from the previous sources.

### Changed files (8)

- `M` `CHANGELOG.md` — Backfilled the previous commit hash and added this entry
- `M` `CHANGELOG.id.md` — Backfilled the previous commit hash and added this entry (Indonesian)
- `M` `dashboard/index.html` — Rebuilt English page
- `M` `dashboard/index.id.html` — Rebuilt Indonesian page
- `M` `dashboard/src/app.js` — Inline pointer uses the cursor variable
- `M` `dashboard/src/base.css` — Kernel cursor variables; pointer rules use them
- `M` `dashboard/src/head.html` — Kernel favicon
- `M` `dashboard/src/lab.css` — Pointer rules use the cursor variable

---

## `cf4a147` (2026-12-07): Standardize topbar control pill and expand changelogs

Replaced the separate sidebar language link and text-labeled theme toggle with a unified frosted topbar `.control-pill`, rebuilt both dashboard HTML pages, and overhauled the bilingual changelogs with a clickable table of contents, structured summaries, and per-file notes.

### What changed

- **Unified topbar control pill (`dashboard/src/body.html`, `dashboard/src/base.css`):** Removed the `.rail-foot` sidebar language link and text-labeled `.theme-toggle`, placing the ID/EN `.lang-item` pill next to a circular animated moon/sun `.theme-btn` inside `.control-pill` with reduced-motion support.
- **Theme state and ripple animation (`dashboard/src/app.js`):** Updated `setTheme()` and startup initialization to localize the button `aria-label` (`Dark mode`/`Light mode` or `Mode gelap`/`Mode terang`) and trigger `.is-animating` ripple feedback on click.
- **Build pipeline and outputs (`dashboard/src/build.py`, `dashboard/index.html`, `dashboard/index.id.html`):** Updated ID/EN replacement pairs for `.lang-item` and `aria-label` attributes and regenerated both static dashboard HTML pages.
- **Changelog overhaul (`CHANGELOG.md`, `CHANGELOG.id.md`):** Backfilled commit `ac47a99`, added clickable `github-slugger` Table of Contents links, expanded narrative summaries, and annotated every changed file across all commits.

### Changed files (8)

- `M` `CHANGELOG.id.md` — Overhauled Indonesian changelog with ToC, narrative summaries, and per-file notes
- `M` `CHANGELOG.md` — Overhauled English changelog with ToC, narrative summaries, and per-file notes
- `M` `dashboard/index.html` — Rebuilt English dashboard with unified topbar `.control-pill`
- `M` `dashboard/index.id.html` — Rebuilt Indonesian dashboard with unified topbar `.control-pill`
- `M` `dashboard/src/app.js` — Updated `setTheme()` aria-label localization and added click ripple animation trigger on `#themeBtn`
- `M` `dashboard/src/base.css` — Removed obsolete sidebar `.rail-foot` and `.theme-btn` footer rules
- `M` `dashboard/src/body.html` — Replaced sidebar language link and text theme toggle with frosted topbar `.control-pill` (ID/EN pill + moon/sun `.theme-btn`)
- `M` `dashboard/src/build.py` — Updated ID/EN replacement pairs for `.lang-item` pill and `aria-label` theme button

---

## `ac47a99` (2026-12-06): Add bilingual per-commit changelogs and link from READMEs

Introduced full commit-by-commit changelogs in English and Bahasa Indonesia covering the repository history back to the initial upload, and linked both files from the documentation.

### What changed

- **Bilingual changelog files (`CHANGELOG.md`, `CHANGELOG.id.md`):** Documented 13 historical commits from `82b7015` through `586bffd` with full `A`/`M`/`D`/`R` file inventories.
- **Documentation links (`README.md`, `README.id.md`):** Added changelog entries to the repository structure tree and a direct link section in both READMEs.

### Changed files (4)

- `A` `CHANGELOG.id.md` — Created initial Indonesian commit-by-commit changelog
- `A` `CHANGELOG.md` — Created initial English commit-by-commit changelog
- `M` `README.id.md` — Linked `CHANGELOG.id.md` in repository structure and changelog section
- `M` `README.md` — Linked `CHANGELOG.md` in repository structure and changelog section

---

## `586bffd` (2026-11-30): Remove dead dashboard code and CSS, fix build regex and file handles

Cleaned out obsolete upload helpers and unused CSS selectors left over after introducing the image lab, fixed regex handling and file-handle leaks across Python scripts, and rebuilt both dashboard HTML pages.

### What changed

- **Frontend dead-code removal (`dashboard/src/app.js`, `dashboard/src/base.css`, `dashboard/src/body.html`, `dashboard/src/lab.css`):** Removed legacy `uploadPx`, `S.uploads`, `S.inv`, and `handleFile` paths along with unreferenced CSS rules.
- **Build and translation cleanup (`dashboard/src/build.py`, `dashboard/src/strings_en.js`, `dashboard/index.html`, `dashboard/index.id.html`):** Fixed build regex/file handling, dropped an unused English string entry, and regenerated both dashboard HTML files.
- **Python file-handle safety (`src/train.py`, `src/export_dashboard.py`, `src/export_experiments.py`, `notebooks/model_comparison.ipynb`):** Switched JSON/text writes to explicit UTF-8 `with open(...)` context managers.

<details>
<summary>Changed files (12)</summary>

- `M` `dashboard/index.html` — Rebuilt English dashboard after dead-code cleanup
- `M` `dashboard/index.id.html` — Rebuilt Indonesian dashboard after dead-code cleanup
- `M` `dashboard/src/app.js` — Removed unused `uploadPx`, `S.uploads`, `S.inv`, and `handleFile` legacy upload helpers
- `M` `dashboard/src/base.css` — Removed unused CSS rules in base stylesheet
- `M` `dashboard/src/body.html` — Removed obsolete HTML/CSS fragments from dashboard body template
- `M` `dashboard/src/build.py` — Fixed regex/replacement handling and context-managed file handles in build script
- `M` `dashboard/src/lab.css` — Trimmed unused styles in image lab stylesheet
- `M` `dashboard/src/strings_en.js` — Removed obsolete English UI string entry
- `M` `notebooks/model_comparison.ipynb` — Cleaned up file handling and minor cells in comparison notebook
- `M` `src/export_dashboard.py` — Used `with open(..., encoding='utf-8')` file handles and cleaned up export helpers
- `M` `src/export_experiments.py` — Cleaned up file-handle encoding in experiment exporter
- `M` `src/train.py` — Closed JSON history file handle cleanly with `with open(...)`

</details>

---

## `cb2969c` (2026-11-26): Add key findings summary near top of bilingual README

Added a concise Key findings at a glance section near the top of both README files summarizing the controlled-experiment takeaways for CIFAR-10 and Fashion-MNIST.

### What changed

- **Key findings summary (`README.md`, `README.id.md`):** Highlighted the +20.21 pp CNN-over-MLP gain on CIFAR-10, +3.23 pp gain on Fashion-MNIST, 90.51% EfficientNetV2B0 fine-tuning jump, and Adam/AdamW parity.

### Changed files (2)

- `M` `README.id.md` — Added key findings summary section near the top of Indonesian README
- `M` `README.md` — Added key findings summary section near the top of English README

---

## `7a987dd` (2026-11-20): Add image input and custom dataset evaluation

Expanded the dashboard with an interactive drawing canvas, preprocessing preview, and a full client-side custom dataset evaluation workflow supporting ZIP archives, folders, and CSV label files.

### What changed

- **Image input lab (`dashboard/src/lab.js`, `dashboard/src/lab.css`, `dashboard/src/app.js`, `dashboard/src/body.html`):** Added drawing canvas, upload preview showing grayscale/inversion/centering/resizing, and `View in Network flow` inspection.
- **Custom dataset evaluation (`dashboard/src/lab.js`, `dashboard/src/strings_lab_en.js`, `dashboard/src/build.py`):** Implemented browser-side ZIP/folder/`labels.csv` import checks (up to 3,000 images), accuracy/macro-F1/confusion-matrix reporting, CSV export, and rebuilt both dashboard HTML files.
- **Documentation and screenshots (`README.md`, `README.id.md`, `docs/screenshots/`):** Documented the new lab and evaluation workflows and added `lab.png` and `evaluation.png` screenshots in English and Indonesian.

<details>
<summary>Changed files (17)</summary>

- `M` `.gitignore` — Ignored local custom-dataset test fixtures
- `M` `README.id.md` — Documented drawing canvas, image preprocessing, and custom dataset evaluation
- `M` `README.md` — Documented drawing canvas, image preprocessing, and custom dataset evaluation
- `M` `dashboard/index.html` — Rebuilt dashboard with image lab and custom dataset evaluation tab
- `M` `dashboard/index.id.html` — Rebuilt dashboard with image lab and custom dataset evaluation tab
- `M` `dashboard/src/app.js` — Connected image lab input, preprocessing preview, and evaluation gallery flow
- `M` `dashboard/src/body.html` — Added markup for input lab panel and custom dataset evaluation section
- `M` `dashboard/src/build.py` — Bundled `lab.css`, `lab.js`, and `strings_lab_en.js` into dashboard build
- `A` `dashboard/src/lab.css` — Added styling for drawing canvas, preprocessing preview, and evaluation gallery
- `A` `dashboard/src/lab.js` — Added client-side drawing, ZIP/folder/CSV import check, and live browser evaluation
- `A` `dashboard/src/strings_lab_en.js` — Added Indonesian-to-English UI string pairs for image lab and evaluation
- `A` `docs/screenshots/en/evaluation.png` — Added English screenshot of evaluation view
- `A` `docs/screenshots/en/lab.png` — Added English screenshot of lab view
- `M` `docs/screenshots/en/mlp.png` — Updated English screenshot of mlp view
- `A` `docs/screenshots/id/evaluation.png` — Added Indonesian screenshot of evaluation view
- `A` `docs/screenshots/id/lab.png` — Added Indonesian screenshot of lab view
- `M` `docs/screenshots/id/mlp.png` — Updated Indonesian screenshot of mlp view

</details>

---

## `9343df9` (2026-11-19): Drop unused dashboard run files

Pruned redundant Fashion-MNIST EfficientNet seed 2 and seed 3 dashboard run JSON files and updated the experiment indexes and export scripts to match the single-seed EfficientNet design.

### What changed

- **Run payload pruning (`dashboard/data/fashion/runs/`):** Deleted six unused `budget__effnet-*__s2.json` and `s3.json` files for Adam, AdamW, and Nadam.
- **Index and script alignment (`dashboard/data/*/experiments.json`, `src/export_experiments.py`, `src/check_experiments.py`):** Regenerated both dataset indexes and updated export/check rules.

<details>
<summary>Changed files (10)</summary>

- `M` `dashboard/data/cifar10/experiments.json` — Updated CIFAR-10 experiment index to match retained runs
- `M` `dashboard/data/fashion/experiments.json` — Updated Fashion-MNIST experiment index to match retained runs
- `D` `dashboard/data/fashion/runs/budget__effnet-adam__s2.json` — Removed unused Fashion-MNIST run file `budget__effnet-adam__s2`
- `D` `dashboard/data/fashion/runs/budget__effnet-adam__s3.json` — Removed unused Fashion-MNIST run file `budget__effnet-adam__s3`
- `D` `dashboard/data/fashion/runs/budget__effnet-adamw__s2.json` — Removed unused Fashion-MNIST run file `budget__effnet-adamw__s2`
- `D` `dashboard/data/fashion/runs/budget__effnet-adamw__s3.json` — Removed unused Fashion-MNIST run file `budget__effnet-adamw__s3`
- `D` `dashboard/data/fashion/runs/budget__effnet-nadam__s2.json` — Removed unused Fashion-MNIST run file `budget__effnet-nadam__s2`
- `D` `dashboard/data/fashion/runs/budget__effnet-nadam__s3.json` — Removed unused Fashion-MNIST run file `budget__effnet-nadam__s3`
- `M` `src/check_experiments.py` — Updated experiment verification script for retained run set
- `M` `src/export_experiments.py` — Updated experiment exporter to skip unused multi-seed EfficientNet files

</details>

---

## `e774694` (2026-11-19): Classify images with EfficientNetV2B0 in the browser

Enabled live browser-side image classification for EfficientNetV2B0 via ONNX Runtime Web, exporting float16 ONNX models for CIFAR-10 and Fashion-MNIST and verifying parity against all 10,000 saved Python test predictions.

### What changed

- **ONNX model export and parity (`src/export_effnet_onnx.py`, `dashboard/data/*/effnet-*.onnx`, `dashboard/data/effnet_onnx.json`):** Converted `effnet-adam` and `effnet-nadam` checkpoints to ONNX for both datasets and recorded 99.93%–100% class-prediction parity.
- **In-browser ONNX inference (`dashboard/src/app.js`, `dashboard/src/body.html`, `dashboard/src/strings_en.js`, `dashboard/index*.html`):** Added lazy ONNX Runtime Web loading, official CIFAR-10 atlas asset, probability readout UI, and rebuilt both dashboard HTML files.
- **Documentation and screenshots (`README.md`, `README.id.md`, `docs/screenshots/`, `.gitattributes`):** Updated docs with ONNX inference notes and refreshed EfficientNet/MLP screenshots.

<details>
<summary>Changed files (20)</summary>

- `A` `.gitattributes` — Configured Git attributes for binary/ONNX assets
- `M` `README.id.md` — Documented in-browser EfficientNetV2B0 ONNX inference and model size
- `M` `README.md` — Documented in-browser EfficientNetV2B0 ONNX inference and model size
- `A` `dashboard/data/cifar10/atlas-official.png` — Added CIFAR-10 official 1,000-image test atlas sprite
- `A` `dashboard/data/cifar10/effnet-adam.onnx` — Added CIFAR-10 EfficientNetV2B0 ONNX weights (ADAM)
- `A` `dashboard/data/cifar10/effnet-nadam.onnx` — Added CIFAR-10 EfficientNetV2B0 ONNX weights (NADAM)
- `A` `dashboard/data/effnet_onnx.json` — Added ONNX vs Python prediction parity metadata across 10,000 test images
- `A` `dashboard/data/fashion/effnet-adam.onnx` — Added Fashion-MNIST EfficientNetV2B0 ONNX weights (ADAM)
- `A` `dashboard/data/fashion/effnet-nadam.onnx` — Added Fashion-MNIST EfficientNetV2B0 ONNX weights (NADAM)
- `M` `dashboard/index.html` — Rebuilt dashboard with ONNX Runtime Web inference support
- `M` `dashboard/index.id.html` — Rebuilt dashboard with ONNX Runtime Web inference support
- `M` `dashboard/src/app.js` — Added ONNX Runtime Web session loading and EfficientNetV2B0 preprocessing/prediction
- `M` `dashboard/src/body.html` — Added EfficientNetV2B0 prediction display elements in network section
- `M` `dashboard/src/build.py` — Updated build script pairs for EfficientNetV2B0 inference UI
- `M` `dashboard/src/strings_en.js` — Added English translation pairs for EfficientNetV2B0 ONNX status messages
- `M` `docs/screenshots/en/effnet.png` — Updated English screenshot of effnet view
- `M` `docs/screenshots/en/mlp.png` — Updated English screenshot of mlp view
- `M` `docs/screenshots/id/effnet.png` — Updated Indonesian screenshot of effnet view
- `M` `docs/screenshots/id/mlp.png` — Updated Indonesian screenshot of mlp view
- `A` `src/export_effnet_onnx.py` — Added script to convert Keras EfficientNetV2B0 checkpoints to ONNX and verify parity

</details>

---

## `dd537ed` (2026-11-19): Accept dropped images anywhere on the page

Replaced the upload-button-only drag target with a full-page drag-and-drop overlay so users can drop an image file anywhere in the browser window to inspect it.

### What changed

- **Document-level drag listeners (`dashboard/src/app.js`, `dashboard/src/body.html`):** Added global `dragenter`, `dragover`, `dragleave`, and `drop` handlers paired with a full-viewport drop prompt overlay.
- **Build sync (`dashboard/src/build.py`, `dashboard/index.html`, `dashboard/index.id.html`):** Added the English prompt string pair and rebuilt both dashboard HTML pages.

### Changed files (5)

- `M` `dashboard/index.html` — Rebuilt English dashboard with page-wide drag-and-drop overlay
- `M` `dashboard/index.id.html` — Rebuilt Indonesian dashboard with page-wide drag-and-drop overlay
- `M` `dashboard/src/app.js` — Replaced button-only drop handler with document-level dragenter/dragover/drop listeners
- `M` `dashboard/src/body.html` — Added full-page dropzone overlay markup and styling
- `M` `dashboard/src/build.py` — Added English translation pair for the full-page drop prompt

---

## `03e707b` (2026-11-19): Simplify dashboard dataset, model, and optimizer views

Streamlined the top dataset, architecture, and optimizer selector layout across the dashboard, consolidated redundant sections, refreshed all bilingual documentation screenshots, and rebuilt the pages.

### What changed

- **Streamlined selectors and views (`dashboard/src/app.js`, `dashboard/src/body.html`, `dashboard/src/strings_en.js`, `dashboard/src/build.py`):** Simplified dataset, model, and optimizer control flows and rebuilt `dashboard/index.html` and `dashboard/index.id.html`.
- **Screenshot and README refresh (`README.md`, `README.id.md`, `docs/screenshots/`):** Replaced legacy screenshots (`compare`, `comparison`, `curves`, `dark`, `fashion`, `flow`, `training`) with updated `accuracy`, `detail`, `effnet`, `mlp`, `gallery`, and `mobile` captures.

<details>
<summary>Changed files (34)</summary>

- `M` `README.id.md` — Updated documentation and screenshot links for simplified controls
- `M` `README.md` — Updated documentation and screenshot links for simplified controls
- `M` `dashboard/index.html` — Rebuilt dashboard with streamlined dataset, model, and optimizer selectors
- `M` `dashboard/index.id.html` — Rebuilt dashboard with streamlined dataset, model, and optimizer selectors
- `M` `dashboard/src/app.js` — Simplified dataset/model/optimizer state transitions and chart rendering
- `M` `dashboard/src/body.html` — Streamlined control layout and section markup in dashboard body
- `M` `dashboard/src/build.py` — Synced translation pairs for streamlined dashboard labels
- `M` `dashboard/src/strings_en.js` — Updated English UI copy for simplified controls
- `A` `docs/screenshots/en/accuracy.png` — Added English `accuracy` screenshot
- `D` `docs/screenshots/en/compare.png` — Removed obsolete English `compare` screenshot
- `D` `docs/screenshots/en/comparison.png` — Removed obsolete English `comparison` screenshot
- `D` `docs/screenshots/en/curves.png` — Removed obsolete English `curves` screenshot
- `D` `docs/screenshots/en/dark.png` — Removed obsolete English `dark` screenshot
- `A` `docs/screenshots/en/detail.png` — Added English `detail` screenshot
- `A` `docs/screenshots/en/effnet.png` — Added English `effnet` screenshot
- `D` `docs/screenshots/en/fashion.png` — Removed obsolete English `fashion` screenshot
- `D` `docs/screenshots/en/flow.png` — Removed obsolete English `flow` screenshot
- `M` `docs/screenshots/en/gallery.png` — Updated English `gallery` screenshot
- `A` `docs/screenshots/en/mlp.png` — Added English `mlp` screenshot
- `M` `docs/screenshots/en/mobile.png` — Updated English `mobile` screenshot
- `D` `docs/screenshots/en/training.png` — Removed obsolete English `training` screenshot
- `A` `docs/screenshots/id/accuracy.png` — Added Indonesian `accuracy` screenshot
- `D` `docs/screenshots/id/compare.png` — Removed obsolete Indonesian `compare` screenshot
- `D` `docs/screenshots/id/comparison.png` — Removed obsolete Indonesian `comparison` screenshot
- `D` `docs/screenshots/id/curves.png` — Removed obsolete Indonesian `curves` screenshot
- `D` `docs/screenshots/id/dark.png` — Removed obsolete Indonesian `dark` screenshot
- `A` `docs/screenshots/id/detail.png` — Added Indonesian `detail` screenshot
- `A` `docs/screenshots/id/effnet.png` — Added Indonesian `effnet` screenshot
- `D` `docs/screenshots/id/fashion.png` — Removed obsolete Indonesian `fashion` screenshot
- `D` `docs/screenshots/id/flow.png` — Removed obsolete Indonesian `flow` screenshot
- `M` `docs/screenshots/id/gallery.png` — Updated Indonesian `gallery` screenshot
- `A` `docs/screenshots/id/mlp.png` — Added Indonesian `mlp` screenshot
- `M` `docs/screenshots/id/mobile.png` — Updated Indonesian `mobile` screenshot
- `D` `docs/screenshots/id/training.png` — Removed obsolete Indonesian `training` screenshot

</details>

---

## `88b844a` (2026-11-19): Default comparison to EfficientNet results and add Windows build compatibility

Configured the architecture comparison view to open directly on EfficientNetV2B0 results with cross-links from the full split, and fixed Windows file-path and encoding handling in the Python scripts.

### What changed

- **Default EfficientNet comparison (`dashboard/src/app.js`, `dashboard/src/strings_en.js`, `dashboard/index*.html`):** Opened comparison mode on EfficientNet results with navigation from the full-split view.
- **Windows compatibility (`dashboard/src/build.py`, `src/experiments.py`, `src/export_experiments.py`, `src/check_experiments.py`):** Normalized path handling and UTF-8 file I/O for Windows builds and experiment runs.

### Changed files (8)

- `M` `dashboard/index.html` — Rebuilt English dashboard opening comparison on EfficientNet results
- `M` `dashboard/index.id.html` — Rebuilt Indonesian dashboard opening comparison on EfficientNet results
- `M` `dashboard/src/app.js` — Defaulted comparison panel to EfficientNet results and linked from full split
- `M` `dashboard/src/build.py` — Fixed Windows path handling and added EfficientNet comparison string pair
- `M` `dashboard/src/strings_en.js` — Added English label for EfficientNet comparison view
- `M` `src/check_experiments.py` — Fixed Windows path handling in experiment checker
- `M` `src/experiments.py` — Updated controlled experiment runner for Windows paths and EfficientNet budget split
- `M` `src/export_experiments.py` — Updated experiment JSON exporter for Windows paths and comparison links

---

## `582b580` (2026-11-19): Add EfficientNetV2B0, controlled MLP and CNN experiments, theme toggle, and sidebar drawer

Introduced the full controlled-experiment benchmark comparing MLP, CNN, and pretrained EfficientNetV2B0 under a fixed 90/10 split and paired seeds, restructured the dashboard into modular `dashboard/src/` files with dark theme and sidebar drawer, and committed all split/run artifacts.

### What changed

- **Controlled experiment pipeline (`src/experiments.py`, `src/export_experiments.py`, `src/check_experiments.py`, `notebooks/model_comparison.ipynb`):** Ran fixed-split, paired-seed, macro-F1-checkpointed experiments across CIFAR-10 and Fashion-MNIST and exported `results/controlled_*.csv` plus `dashboard/data/*/experiments.json` and `runs/*.json`.
- **Modular dashboard architecture (`dashboard/src/head.html`, `base.css`, `body.html`, `app.js`, `strings_en.js`, `build.py`):** Built a responsive sidebar drawer, sticky topbar with dark-mode toggle, A/B comparison views, and rebuilt both static HTML files.
- **Documentation and screenshots (`README.md`, `README.id.md`, `docs/screenshots/`, `.gitignore`):** Added controlled-experiment methodology, tables, and refreshed bilingual desktop/mobile screenshots.

<details>
<summary>Changed files (338)</summary>

- `M` `.gitignore` — Ignored local cache and temporary artifact paths
- `M` `README.id.md` — Documented controlled experiments, EfficientNetV2B0 results, and A/B comparison
- `M` `README.md` — Documented controlled experiments, EfficientNetV2B0 results, and A/B comparison
- `A` `dashboard/data/cifar10/experiments.json` — Added CIFAR-10 controlled experiment summary index
- `A` `dashboard/data/cifar10/runs/budget__cnn-adam-e10__s1.json` — Exported CIFAR-10 dashboard run payload `budget__cnn-adam-e10__s1`
- `A` `dashboard/data/cifar10/runs/budget__cnn-adam-e10__s2.json` — Exported CIFAR-10 dashboard run payload `budget__cnn-adam-e10__s2`
- `A` `dashboard/data/cifar10/runs/budget__cnn-adam-e10__s3.json` — Exported CIFAR-10 dashboard run payload `budget__cnn-adam-e10__s3`
- `A` `dashboard/data/cifar10/runs/budget__cnn-adam__s1.json` — Exported CIFAR-10 dashboard run payload `budget__cnn-adam__s1`
- `A` `dashboard/data/cifar10/runs/budget__cnn-adam__s2.json` — Exported CIFAR-10 dashboard run payload `budget__cnn-adam__s2`
- `A` `dashboard/data/cifar10/runs/budget__cnn-adam__s3.json` — Exported CIFAR-10 dashboard run payload `budget__cnn-adam__s3`
- `A` `dashboard/data/cifar10/runs/budget__effnet-adam__s1.json` — Exported CIFAR-10 dashboard run payload `budget__effnet-adam__s1`
- `A` `dashboard/data/cifar10/runs/budget__effnet-adamw__s1.json` — Exported CIFAR-10 dashboard run payload `budget__effnet-adamw__s1`
- `A` `dashboard/data/cifar10/runs/budget__effnet-nadam__s1.json` — Exported CIFAR-10 dashboard run payload `budget__effnet-nadam__s1`
- `A` `dashboard/data/cifar10/runs/budget__mlp-adam-e10__s1.json` — Exported CIFAR-10 dashboard run payload `budget__mlp-adam-e10__s1`
- `A` `dashboard/data/cifar10/runs/budget__mlp-adam-e10__s2.json` — Exported CIFAR-10 dashboard run payload `budget__mlp-adam-e10__s2`
- `A` `dashboard/data/cifar10/runs/budget__mlp-adam-e10__s3.json` — Exported CIFAR-10 dashboard run payload `budget__mlp-adam-e10__s3`
- `A` `dashboard/data/cifar10/runs/budget__mlp-adam__s1.json` — Exported CIFAR-10 dashboard run payload `budget__mlp-adam__s1`
- `A` `dashboard/data/cifar10/runs/budget__mlp-adam__s2.json` — Exported CIFAR-10 dashboard run payload `budget__mlp-adam__s2`
- `A` `dashboard/data/cifar10/runs/budget__mlp-adam__s3.json` — Exported CIFAR-10 dashboard run payload `budget__mlp-adam__s3`
- `A` `dashboard/data/cifar10/runs/full__cnn-adam-e10__s1.json` — Exported CIFAR-10 dashboard run payload `full__cnn-adam-e10__s1`
- `A` `dashboard/data/cifar10/runs/full__cnn-adam-e10__s2.json` — Exported CIFAR-10 dashboard run payload `full__cnn-adam-e10__s2`
- `A` `dashboard/data/cifar10/runs/full__cnn-adam-e10__s3.json` — Exported CIFAR-10 dashboard run payload `full__cnn-adam-e10__s3`
- `A` `dashboard/data/cifar10/runs/full__cnn-adam__s1.json` — Exported CIFAR-10 dashboard run payload `full__cnn-adam__s1`
- `A` `dashboard/data/cifar10/runs/full__cnn-adam__s2.json` — Exported CIFAR-10 dashboard run payload `full__cnn-adam__s2`
- `A` `dashboard/data/cifar10/runs/full__cnn-adam__s3.json` — Exported CIFAR-10 dashboard run payload `full__cnn-adam__s3`
- `A` `dashboard/data/cifar10/runs/full__mlp-adam-e10__s1.json` — Exported CIFAR-10 dashboard run payload `full__mlp-adam-e10__s1`
- `A` `dashboard/data/cifar10/runs/full__mlp-adam-e10__s2.json` — Exported CIFAR-10 dashboard run payload `full__mlp-adam-e10__s2`
- `A` `dashboard/data/cifar10/runs/full__mlp-adam-e10__s3.json` — Exported CIFAR-10 dashboard run payload `full__mlp-adam-e10__s3`
- `A` `dashboard/data/cifar10/runs/full__mlp-adam__s1.json` — Exported CIFAR-10 dashboard run payload `full__mlp-adam__s1`
- `A` `dashboard/data/cifar10/runs/full__mlp-adam__s2.json` — Exported CIFAR-10 dashboard run payload `full__mlp-adam__s2`
- `A` `dashboard/data/cifar10/runs/full__mlp-adam__s3.json` — Exported CIFAR-10 dashboard run payload `full__mlp-adam__s3`
- `A` `dashboard/data/cifar10/runs/historical__cnn-adadelta__s42.json` — Exported CIFAR-10 dashboard run payload `historical__cnn-adadelta__s42`
- `A` `dashboard/data/cifar10/runs/historical__cnn-adagrad__s42.json` — Exported CIFAR-10 dashboard run payload `historical__cnn-adagrad__s42`
- `A` `dashboard/data/cifar10/runs/historical__cnn-adam__s42.json` — Exported CIFAR-10 dashboard run payload `historical__cnn-adam__s42`
- `A` `dashboard/data/cifar10/runs/historical__cnn-adamw__s42.json` — Exported CIFAR-10 dashboard run payload `historical__cnn-adamw__s42`
- `A` `dashboard/data/cifar10/runs/historical__cnn-nadam__s42.json` — Exported CIFAR-10 dashboard run payload `historical__cnn-nadam__s42`
- `A` `dashboard/data/cifar10/runs/historical__cnn-rmsprop__s42.json` — Exported CIFAR-10 dashboard run payload `historical__cnn-rmsprop__s42`
- `A` `dashboard/data/cifar10/runs/historical__cnn-sgd-momentum__s42.json` — Exported CIFAR-10 dashboard run payload `historical__cnn-sgd-momentum__s42`
- `A` `dashboard/data/cifar10/runs/historical__cnn-sgd__s42.json` — Exported CIFAR-10 dashboard run payload `historical__cnn-sgd__s42`
- `A` `dashboard/data/cifar10/runs/historical__mlp-adadelta__s42.json` — Exported CIFAR-10 dashboard run payload `historical__mlp-adadelta__s42`
- `A` `dashboard/data/cifar10/runs/historical__mlp-adagrad__s42.json` — Exported CIFAR-10 dashboard run payload `historical__mlp-adagrad__s42`
- `A` `dashboard/data/cifar10/runs/historical__mlp-adam__s42.json` — Exported CIFAR-10 dashboard run payload `historical__mlp-adam__s42`
- `A` `dashboard/data/cifar10/runs/historical__mlp-adamw__s42.json` — Exported CIFAR-10 dashboard run payload `historical__mlp-adamw__s42`
- `A` `dashboard/data/cifar10/runs/historical__mlp-nadam__s42.json` — Exported CIFAR-10 dashboard run payload `historical__mlp-nadam__s42`
- `A` `dashboard/data/cifar10/runs/historical__mlp-rmsprop__s42.json` — Exported CIFAR-10 dashboard run payload `historical__mlp-rmsprop__s42`
- `A` `dashboard/data/cifar10/runs/historical__mlp-sgd-momentum__s42.json` — Exported CIFAR-10 dashboard run payload `historical__mlp-sgd-momentum__s42`
- `A` `dashboard/data/cifar10/runs/historical__mlp-sgd__s42.json` — Exported CIFAR-10 dashboard run payload `historical__mlp-sgd__s42`
- `A` `dashboard/data/fashion/experiments.json` — Added Fashion-MNIST controlled experiment summary index
- `A` `dashboard/data/fashion/runs/budget__cnn-adam-e10__s1.json` — Exported Fashion-MNIST dashboard run payload `budget__cnn-adam-e10__s1`
- `A` `dashboard/data/fashion/runs/budget__cnn-adam-e10__s2.json` — Exported Fashion-MNIST dashboard run payload `budget__cnn-adam-e10__s2`
- `A` `dashboard/data/fashion/runs/budget__cnn-adam-e10__s3.json` — Exported Fashion-MNIST dashboard run payload `budget__cnn-adam-e10__s3`
- `A` `dashboard/data/fashion/runs/budget__cnn-adam__s1.json` — Exported Fashion-MNIST dashboard run payload `budget__cnn-adam__s1`
- `A` `dashboard/data/fashion/runs/budget__cnn-adam__s2.json` — Exported Fashion-MNIST dashboard run payload `budget__cnn-adam__s2`
- `A` `dashboard/data/fashion/runs/budget__cnn-adam__s3.json` — Exported Fashion-MNIST dashboard run payload `budget__cnn-adam__s3`
- `A` `dashboard/data/fashion/runs/budget__effnet-adam__s1.json` — Exported Fashion-MNIST dashboard run payload `budget__effnet-adam__s1`
- `A` `dashboard/data/fashion/runs/budget__effnet-adam__s2.json` — Exported Fashion-MNIST dashboard run payload `budget__effnet-adam__s2`
- `A` `dashboard/data/fashion/runs/budget__effnet-adam__s3.json` — Exported Fashion-MNIST dashboard run payload `budget__effnet-adam__s3`
- `A` `dashboard/data/fashion/runs/budget__effnet-adamw__s1.json` — Exported Fashion-MNIST dashboard run payload `budget__effnet-adamw__s1`
- `A` `dashboard/data/fashion/runs/budget__effnet-adamw__s2.json` — Exported Fashion-MNIST dashboard run payload `budget__effnet-adamw__s2`
- `A` `dashboard/data/fashion/runs/budget__effnet-adamw__s3.json` — Exported Fashion-MNIST dashboard run payload `budget__effnet-adamw__s3`
- `A` `dashboard/data/fashion/runs/budget__effnet-nadam__s1.json` — Exported Fashion-MNIST dashboard run payload `budget__effnet-nadam__s1`
- `A` `dashboard/data/fashion/runs/budget__effnet-nadam__s2.json` — Exported Fashion-MNIST dashboard run payload `budget__effnet-nadam__s2`
- `A` `dashboard/data/fashion/runs/budget__effnet-nadam__s3.json` — Exported Fashion-MNIST dashboard run payload `budget__effnet-nadam__s3`
- `A` `dashboard/data/fashion/runs/budget__mlp-adam-e10__s1.json` — Exported Fashion-MNIST dashboard run payload `budget__mlp-adam-e10__s1`
- `A` `dashboard/data/fashion/runs/budget__mlp-adam-e10__s2.json` — Exported Fashion-MNIST dashboard run payload `budget__mlp-adam-e10__s2`
- `A` `dashboard/data/fashion/runs/budget__mlp-adam-e10__s3.json` — Exported Fashion-MNIST dashboard run payload `budget__mlp-adam-e10__s3`
- `A` `dashboard/data/fashion/runs/budget__mlp-adam__s1.json` — Exported Fashion-MNIST dashboard run payload `budget__mlp-adam__s1`
- `A` `dashboard/data/fashion/runs/budget__mlp-adam__s2.json` — Exported Fashion-MNIST dashboard run payload `budget__mlp-adam__s2`
- `A` `dashboard/data/fashion/runs/budget__mlp-adam__s3.json` — Exported Fashion-MNIST dashboard run payload `budget__mlp-adam__s3`
- `A` `dashboard/data/fashion/runs/full__cnn-adam-e10__s1.json` — Exported Fashion-MNIST dashboard run payload `full__cnn-adam-e10__s1`
- `A` `dashboard/data/fashion/runs/full__cnn-adam-e10__s2.json` — Exported Fashion-MNIST dashboard run payload `full__cnn-adam-e10__s2`
- `A` `dashboard/data/fashion/runs/full__cnn-adam-e10__s3.json` — Exported Fashion-MNIST dashboard run payload `full__cnn-adam-e10__s3`
- `A` `dashboard/data/fashion/runs/full__cnn-adam__s1.json` — Exported Fashion-MNIST dashboard run payload `full__cnn-adam__s1`
- `A` `dashboard/data/fashion/runs/full__cnn-adam__s2.json` — Exported Fashion-MNIST dashboard run payload `full__cnn-adam__s2`
- `A` `dashboard/data/fashion/runs/full__cnn-adam__s3.json` — Exported Fashion-MNIST dashboard run payload `full__cnn-adam__s3`
- `A` `dashboard/data/fashion/runs/full__mlp-adam-e10__s1.json` — Exported Fashion-MNIST dashboard run payload `full__mlp-adam-e10__s1`
- `A` `dashboard/data/fashion/runs/full__mlp-adam-e10__s2.json` — Exported Fashion-MNIST dashboard run payload `full__mlp-adam-e10__s2`
- `A` `dashboard/data/fashion/runs/full__mlp-adam-e10__s3.json` — Exported Fashion-MNIST dashboard run payload `full__mlp-adam-e10__s3`
- `A` `dashboard/data/fashion/runs/full__mlp-adam__s1.json` — Exported Fashion-MNIST dashboard run payload `full__mlp-adam__s1`
- `A` `dashboard/data/fashion/runs/full__mlp-adam__s2.json` — Exported Fashion-MNIST dashboard run payload `full__mlp-adam__s2`
- `A` `dashboard/data/fashion/runs/full__mlp-adam__s3.json` — Exported Fashion-MNIST dashboard run payload `full__mlp-adam__s3`
- `A` `dashboard/data/fashion/runs/historical__cnn-adadelta__s42.json` — Exported Fashion-MNIST dashboard run payload `historical__cnn-adadelta__s42`
- `A` `dashboard/data/fashion/runs/historical__cnn-adagrad__s42.json` — Exported Fashion-MNIST dashboard run payload `historical__cnn-adagrad__s42`
- `A` `dashboard/data/fashion/runs/historical__cnn-adam__s42.json` — Exported Fashion-MNIST dashboard run payload `historical__cnn-adam__s42`
- `A` `dashboard/data/fashion/runs/historical__cnn-adamw__s42.json` — Exported Fashion-MNIST dashboard run payload `historical__cnn-adamw__s42`
- `A` `dashboard/data/fashion/runs/historical__cnn-nadam__s42.json` — Exported Fashion-MNIST dashboard run payload `historical__cnn-nadam__s42`
- `A` `dashboard/data/fashion/runs/historical__cnn-rmsprop__s42.json` — Exported Fashion-MNIST dashboard run payload `historical__cnn-rmsprop__s42`
- `A` `dashboard/data/fashion/runs/historical__cnn-sgd-momentum__s42.json` — Exported Fashion-MNIST dashboard run payload `historical__cnn-sgd-momentum__s42`
- `A` `dashboard/data/fashion/runs/historical__cnn-sgd__s42.json` — Exported Fashion-MNIST dashboard run payload `historical__cnn-sgd__s42`
- `A` `dashboard/data/fashion/runs/historical__mlp-adadelta__s42.json` — Exported Fashion-MNIST dashboard run payload `historical__mlp-adadelta__s42`
- `A` `dashboard/data/fashion/runs/historical__mlp-adagrad__s42.json` — Exported Fashion-MNIST dashboard run payload `historical__mlp-adagrad__s42`
- `A` `dashboard/data/fashion/runs/historical__mlp-adam__s42.json` — Exported Fashion-MNIST dashboard run payload `historical__mlp-adam__s42`
- `A` `dashboard/data/fashion/runs/historical__mlp-adamw__s42.json` — Exported Fashion-MNIST dashboard run payload `historical__mlp-adamw__s42`
- `A` `dashboard/data/fashion/runs/historical__mlp-nadam__s42.json` — Exported Fashion-MNIST dashboard run payload `historical__mlp-nadam__s42`
- `A` `dashboard/data/fashion/runs/historical__mlp-rmsprop__s42.json` — Exported Fashion-MNIST dashboard run payload `historical__mlp-rmsprop__s42`
- `A` `dashboard/data/fashion/runs/historical__mlp-sgd-momentum__s42.json` — Exported Fashion-MNIST dashboard run payload `historical__mlp-sgd-momentum__s42`
- `A` `dashboard/data/fashion/runs/historical__mlp-sgd__s42.json` — Exported Fashion-MNIST dashboard run payload `historical__mlp-sgd__s42`
- `M` `dashboard/index.html` — Rebuilt dashboard with controlled experiment comparison, theme toggle, and sidebar drawer
- `M` `dashboard/index.id.html` — Rebuilt dashboard with controlled experiment comparison, theme toggle, and sidebar drawer
- `A` `dashboard/src/app.js` — Added controlled experiment charts, A/B comparison, theme toggle, and sidebar drawer logic
- `A` `dashboard/src/base.css` — Added base theme variables, responsive layout grid, and sidebar styles
- `A` `dashboard/src/body.html` — Added structured HTML template for topbar, sidebar drawer, and experiment sections
- `A` `dashboard/src/build.py` — Added modular HTML builder assembling Indonesian and English dashboard pages
- `A` `dashboard/src/head.html` — Added HTML `<head>` metadata and dark-theme boot script
- `A` `dashboard/src/strings_en.js` — Added English translation dictionary for controlled-experiment UI
- `D` `docs/screenshots/en/collapsed.png` — Removed obsolete English `collapsed` screenshot
- `M` `docs/screenshots/en/compare.png` — Updated English `compare` screenshot
- `A` `docs/screenshots/en/comparison.png` — Added English `comparison` screenshot
- `A` `docs/screenshots/en/curves.png` — Added English `curves` screenshot
- `M` `docs/screenshots/en/dark.png` — Updated English `dark` screenshot
- `D` `docs/screenshots/en/detail.png` — Removed obsolete English `detail` screenshot
- `M` `docs/screenshots/en/fashion.png` — Updated English `fashion` screenshot
- `M` `docs/screenshots/en/flow.png` — Updated English `flow` screenshot
- `M` `docs/screenshots/en/gallery.png` — Updated English `gallery` screenshot
- `D` `docs/screenshots/en/mlp.png` — Removed obsolete English `mlp` screenshot
- `M` `docs/screenshots/en/mobile.png` — Updated English `mobile` screenshot
- `M` `docs/screenshots/en/training.png` — Updated English `training` screenshot
- `D` `docs/screenshots/id/collapsed.png` — Removed obsolete Indonesian `collapsed` screenshot
- `M` `docs/screenshots/id/compare.png` — Updated Indonesian `compare` screenshot
- `A` `docs/screenshots/id/comparison.png` — Added Indonesian `comparison` screenshot
- `A` `docs/screenshots/id/curves.png` — Added Indonesian `curves` screenshot
- `M` `docs/screenshots/id/dark.png` — Updated Indonesian `dark` screenshot
- `D` `docs/screenshots/id/detail.png` — Removed obsolete Indonesian `detail` screenshot
- `M` `docs/screenshots/id/fashion.png` — Updated Indonesian `fashion` screenshot
- `M` `docs/screenshots/id/flow.png` — Updated Indonesian `flow` screenshot
- `M` `docs/screenshots/id/gallery.png` — Updated Indonesian `gallery` screenshot
- `D` `docs/screenshots/id/mlp.png` — Removed obsolete Indonesian `mlp` screenshot
- `M` `docs/screenshots/id/mobile.png` — Updated Indonesian `mobile` screenshot
- `M` `docs/screenshots/id/training.png` — Updated Indonesian `training` screenshot
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-1/epoch10/metrics.json` — Saved cifar10 budget artifact `epoch10/metrics.json` for `cnn-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-1/epoch10/test_predictions.npz` — Saved cifar10 budget artifact `epoch10/test_predictions.npz` for `cnn-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-1/history.json` — Saved cifar10 budget artifact `history.json` for `cnn-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-1/metrics.json` — Saved cifar10 budget artifact `metrics.json` for `cnn-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-1/run.json` — Saved cifar10 budget artifact `run.json` for `cnn-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-1/test_predictions.npz` — Saved cifar10 budget artifact `test_predictions.npz` for `cnn-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-2/epoch10/metrics.json` — Saved cifar10 budget artifact `epoch10/metrics.json` for `cnn-adam` (seed-2)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-2/epoch10/test_predictions.npz` — Saved cifar10 budget artifact `epoch10/test_predictions.npz` for `cnn-adam` (seed-2)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-2/history.json` — Saved cifar10 budget artifact `history.json` for `cnn-adam` (seed-2)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-2/metrics.json` — Saved cifar10 budget artifact `metrics.json` for `cnn-adam` (seed-2)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-2/run.json` — Saved cifar10 budget artifact `run.json` for `cnn-adam` (seed-2)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-2/test_predictions.npz` — Saved cifar10 budget artifact `test_predictions.npz` for `cnn-adam` (seed-2)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-3/epoch10/metrics.json` — Saved cifar10 budget artifact `epoch10/metrics.json` for `cnn-adam` (seed-3)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-3/epoch10/test_predictions.npz` — Saved cifar10 budget artifact `epoch10/test_predictions.npz` for `cnn-adam` (seed-3)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-3/history.json` — Saved cifar10 budget artifact `history.json` for `cnn-adam` (seed-3)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-3/metrics.json` — Saved cifar10 budget artifact `metrics.json` for `cnn-adam` (seed-3)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-3/run.json` — Saved cifar10 budget artifact `run.json` for `cnn-adam` (seed-3)
- `A` `experiments/runs/budget/cifar10/cnn-adam/seed-3/test_predictions.npz` — Saved cifar10 budget artifact `test_predictions.npz` for `cnn-adam` (seed-3)
- `A` `experiments/runs/budget/cifar10/effnet-adam/seed-1/history.json` — Saved cifar10 budget artifact `history.json` for `effnet-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-adam/seed-1/metrics.json` — Saved cifar10 budget artifact `metrics.json` for `effnet-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-adam/seed-1/run.json` — Saved cifar10 budget artifact `run.json` for `effnet-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-adam/seed-1/test_predictions.npz` — Saved cifar10 budget artifact `test_predictions.npz` for `effnet-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-adamw/seed-1/history.json` — Saved cifar10 budget artifact `history.json` for `effnet-adamw` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-adamw/seed-1/metrics.json` — Saved cifar10 budget artifact `metrics.json` for `effnet-adamw` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-adamw/seed-1/run.json` — Saved cifar10 budget artifact `run.json` for `effnet-adamw` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-adamw/seed-1/test_predictions.npz` — Saved cifar10 budget artifact `test_predictions.npz` for `effnet-adamw` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-nadam/seed-1/history.json` — Saved cifar10 budget artifact `history.json` for `effnet-nadam` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-nadam/seed-1/metrics.json` — Saved cifar10 budget artifact `metrics.json` for `effnet-nadam` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-nadam/seed-1/run.json` — Saved cifar10 budget artifact `run.json` for `effnet-nadam` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-nadam/seed-1/test_predictions.npz` — Saved cifar10 budget artifact `test_predictions.npz` for `effnet-nadam` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-warmup/seed-1/history.json` — Saved cifar10 budget artifact `history.json` for `effnet-warmup` (seed-1)
- `A` `experiments/runs/budget/cifar10/effnet-warmup/seed-1/run.json` — Saved cifar10 budget artifact `run.json` for `effnet-warmup` (seed-1)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-1/epoch10/metrics.json` — Saved cifar10 budget artifact `epoch10/metrics.json` for `mlp-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-1/epoch10/test_predictions.npz` — Saved cifar10 budget artifact `epoch10/test_predictions.npz` for `mlp-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-1/history.json` — Saved cifar10 budget artifact `history.json` for `mlp-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-1/metrics.json` — Saved cifar10 budget artifact `metrics.json` for `mlp-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-1/run.json` — Saved cifar10 budget artifact `run.json` for `mlp-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-1/test_predictions.npz` — Saved cifar10 budget artifact `test_predictions.npz` for `mlp-adam` (seed-1)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-2/epoch10/metrics.json` — Saved cifar10 budget artifact `epoch10/metrics.json` for `mlp-adam` (seed-2)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-2/epoch10/test_predictions.npz` — Saved cifar10 budget artifact `epoch10/test_predictions.npz` for `mlp-adam` (seed-2)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-2/history.json` — Saved cifar10 budget artifact `history.json` for `mlp-adam` (seed-2)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-2/metrics.json` — Saved cifar10 budget artifact `metrics.json` for `mlp-adam` (seed-2)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-2/run.json` — Saved cifar10 budget artifact `run.json` for `mlp-adam` (seed-2)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-2/test_predictions.npz` — Saved cifar10 budget artifact `test_predictions.npz` for `mlp-adam` (seed-2)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-3/epoch10/metrics.json` — Saved cifar10 budget artifact `epoch10/metrics.json` for `mlp-adam` (seed-3)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-3/epoch10/test_predictions.npz` — Saved cifar10 budget artifact `epoch10/test_predictions.npz` for `mlp-adam` (seed-3)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-3/history.json` — Saved cifar10 budget artifact `history.json` for `mlp-adam` (seed-3)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-3/metrics.json` — Saved cifar10 budget artifact `metrics.json` for `mlp-adam` (seed-3)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-3/run.json` — Saved cifar10 budget artifact `run.json` for `mlp-adam` (seed-3)
- `A` `experiments/runs/budget/cifar10/mlp-adam/seed-3/test_predictions.npz` — Saved cifar10 budget artifact `test_predictions.npz` for `mlp-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-1/epoch10/metrics.json` — Saved fashion budget artifact `epoch10/metrics.json` for `cnn-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-1/epoch10/test_predictions.npz` — Saved fashion budget artifact `epoch10/test_predictions.npz` for `cnn-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-1/history.json` — Saved fashion budget artifact `history.json` for `cnn-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-1/metrics.json` — Saved fashion budget artifact `metrics.json` for `cnn-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-1/run.json` — Saved fashion budget artifact `run.json` for `cnn-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-1/test_predictions.npz` — Saved fashion budget artifact `test_predictions.npz` for `cnn-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-2/epoch10/metrics.json` — Saved fashion budget artifact `epoch10/metrics.json` for `cnn-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-2/epoch10/test_predictions.npz` — Saved fashion budget artifact `epoch10/test_predictions.npz` for `cnn-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-2/history.json` — Saved fashion budget artifact `history.json` for `cnn-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-2/metrics.json` — Saved fashion budget artifact `metrics.json` for `cnn-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-2/run.json` — Saved fashion budget artifact `run.json` for `cnn-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-2/test_predictions.npz` — Saved fashion budget artifact `test_predictions.npz` for `cnn-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-3/epoch10/metrics.json` — Saved fashion budget artifact `epoch10/metrics.json` for `cnn-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-3/epoch10/test_predictions.npz` — Saved fashion budget artifact `epoch10/test_predictions.npz` for `cnn-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-3/history.json` — Saved fashion budget artifact `history.json` for `cnn-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-3/metrics.json` — Saved fashion budget artifact `metrics.json` for `cnn-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-3/run.json` — Saved fashion budget artifact `run.json` for `cnn-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/cnn-adam/seed-3/test_predictions.npz` — Saved fashion budget artifact `test_predictions.npz` for `cnn-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-adam/seed-1/history.json` — Saved fashion budget artifact `history.json` for `effnet-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-adam/seed-1/metrics.json` — Saved fashion budget artifact `metrics.json` for `effnet-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-adam/seed-1/run.json` — Saved fashion budget artifact `run.json` for `effnet-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-adam/seed-1/test_predictions.npz` — Saved fashion budget artifact `test_predictions.npz` for `effnet-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-adam/seed-2/history.json` — Saved fashion budget artifact `history.json` for `effnet-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-adam/seed-2/metrics.json` — Saved fashion budget artifact `metrics.json` for `effnet-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-adam/seed-2/run.json` — Saved fashion budget artifact `run.json` for `effnet-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-adam/seed-2/test_predictions.npz` — Saved fashion budget artifact `test_predictions.npz` for `effnet-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-adam/seed-3/history.json` — Saved fashion budget artifact `history.json` for `effnet-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-adam/seed-3/metrics.json` — Saved fashion budget artifact `metrics.json` for `effnet-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-adam/seed-3/run.json` — Saved fashion budget artifact `run.json` for `effnet-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-adam/seed-3/test_predictions.npz` — Saved fashion budget artifact `test_predictions.npz` for `effnet-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-adamw/seed-1/history.json` — Saved fashion budget artifact `history.json` for `effnet-adamw` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-adamw/seed-1/metrics.json` — Saved fashion budget artifact `metrics.json` for `effnet-adamw` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-adamw/seed-1/run.json` — Saved fashion budget artifact `run.json` for `effnet-adamw` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-adamw/seed-1/test_predictions.npz` — Saved fashion budget artifact `test_predictions.npz` for `effnet-adamw` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-adamw/seed-2/history.json` — Saved fashion budget artifact `history.json` for `effnet-adamw` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-adamw/seed-2/metrics.json` — Saved fashion budget artifact `metrics.json` for `effnet-adamw` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-adamw/seed-2/run.json` — Saved fashion budget artifact `run.json` for `effnet-adamw` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-adamw/seed-2/test_predictions.npz` — Saved fashion budget artifact `test_predictions.npz` for `effnet-adamw` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-adamw/seed-3/history.json` — Saved fashion budget artifact `history.json` for `effnet-adamw` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-adamw/seed-3/metrics.json` — Saved fashion budget artifact `metrics.json` for `effnet-adamw` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-adamw/seed-3/run.json` — Saved fashion budget artifact `run.json` for `effnet-adamw` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-adamw/seed-3/test_predictions.npz` — Saved fashion budget artifact `test_predictions.npz` for `effnet-adamw` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-nadam/seed-1/history.json` — Saved fashion budget artifact `history.json` for `effnet-nadam` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-nadam/seed-1/metrics.json` — Saved fashion budget artifact `metrics.json` for `effnet-nadam` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-nadam/seed-1/run.json` — Saved fashion budget artifact `run.json` for `effnet-nadam` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-nadam/seed-1/test_predictions.npz` — Saved fashion budget artifact `test_predictions.npz` for `effnet-nadam` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-nadam/seed-2/history.json` — Saved fashion budget artifact `history.json` for `effnet-nadam` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-nadam/seed-2/metrics.json` — Saved fashion budget artifact `metrics.json` for `effnet-nadam` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-nadam/seed-2/run.json` — Saved fashion budget artifact `run.json` for `effnet-nadam` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-nadam/seed-2/test_predictions.npz` — Saved fashion budget artifact `test_predictions.npz` for `effnet-nadam` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-nadam/seed-3/history.json` — Saved fashion budget artifact `history.json` for `effnet-nadam` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-nadam/seed-3/metrics.json` — Saved fashion budget artifact `metrics.json` for `effnet-nadam` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-nadam/seed-3/run.json` — Saved fashion budget artifact `run.json` for `effnet-nadam` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-nadam/seed-3/test_predictions.npz` — Saved fashion budget artifact `test_predictions.npz` for `effnet-nadam` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-warmup/seed-1/history.json` — Saved fashion budget artifact `history.json` for `effnet-warmup` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-warmup/seed-1/run.json` — Saved fashion budget artifact `run.json` for `effnet-warmup` (seed-1)
- `A` `experiments/runs/budget/fashion/effnet-warmup/seed-2/history.json` — Saved fashion budget artifact `history.json` for `effnet-warmup` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-warmup/seed-2/run.json` — Saved fashion budget artifact `run.json` for `effnet-warmup` (seed-2)
- `A` `experiments/runs/budget/fashion/effnet-warmup/seed-3/history.json` — Saved fashion budget artifact `history.json` for `effnet-warmup` (seed-3)
- `A` `experiments/runs/budget/fashion/effnet-warmup/seed-3/run.json` — Saved fashion budget artifact `run.json` for `effnet-warmup` (seed-3)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-1/epoch10/metrics.json` — Saved fashion budget artifact `epoch10/metrics.json` for `mlp-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-1/epoch10/test_predictions.npz` — Saved fashion budget artifact `epoch10/test_predictions.npz` for `mlp-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-1/history.json` — Saved fashion budget artifact `history.json` for `mlp-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-1/metrics.json` — Saved fashion budget artifact `metrics.json` for `mlp-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-1/run.json` — Saved fashion budget artifact `run.json` for `mlp-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-1/test_predictions.npz` — Saved fashion budget artifact `test_predictions.npz` for `mlp-adam` (seed-1)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-2/epoch10/metrics.json` — Saved fashion budget artifact `epoch10/metrics.json` for `mlp-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-2/epoch10/test_predictions.npz` — Saved fashion budget artifact `epoch10/test_predictions.npz` for `mlp-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-2/history.json` — Saved fashion budget artifact `history.json` for `mlp-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-2/metrics.json` — Saved fashion budget artifact `metrics.json` for `mlp-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-2/run.json` — Saved fashion budget artifact `run.json` for `mlp-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-2/test_predictions.npz` — Saved fashion budget artifact `test_predictions.npz` for `mlp-adam` (seed-2)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-3/epoch10/metrics.json` — Saved fashion budget artifact `epoch10/metrics.json` for `mlp-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-3/epoch10/test_predictions.npz` — Saved fashion budget artifact `epoch10/test_predictions.npz` for `mlp-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-3/history.json` — Saved fashion budget artifact `history.json` for `mlp-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-3/metrics.json` — Saved fashion budget artifact `metrics.json` for `mlp-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-3/run.json` — Saved fashion budget artifact `run.json` for `mlp-adam` (seed-3)
- `A` `experiments/runs/budget/fashion/mlp-adam/seed-3/test_predictions.npz` — Saved fashion budget artifact `test_predictions.npz` for `mlp-adam` (seed-3)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-1/epoch10/metrics.json` — Saved cifar10 full artifact `epoch10/metrics.json` for `cnn-adam` (seed-1)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-1/epoch10/test_predictions.npz` — Saved cifar10 full artifact `epoch10/test_predictions.npz` for `cnn-adam` (seed-1)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-1/history.json` — Saved cifar10 full artifact `history.json` for `cnn-adam` (seed-1)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-1/metrics.json` — Saved cifar10 full artifact `metrics.json` for `cnn-adam` (seed-1)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-1/run.json` — Saved cifar10 full artifact `run.json` for `cnn-adam` (seed-1)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-1/test_predictions.npz` — Saved cifar10 full artifact `test_predictions.npz` for `cnn-adam` (seed-1)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-2/epoch10/metrics.json` — Saved cifar10 full artifact `epoch10/metrics.json` for `cnn-adam` (seed-2)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-2/epoch10/test_predictions.npz` — Saved cifar10 full artifact `epoch10/test_predictions.npz` for `cnn-adam` (seed-2)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-2/history.json` — Saved cifar10 full artifact `history.json` for `cnn-adam` (seed-2)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-2/metrics.json` — Saved cifar10 full artifact `metrics.json` for `cnn-adam` (seed-2)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-2/run.json` — Saved cifar10 full artifact `run.json` for `cnn-adam` (seed-2)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-2/test_predictions.npz` — Saved cifar10 full artifact `test_predictions.npz` for `cnn-adam` (seed-2)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-3/epoch10/metrics.json` — Saved cifar10 full artifact `epoch10/metrics.json` for `cnn-adam` (seed-3)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-3/epoch10/test_predictions.npz` — Saved cifar10 full artifact `epoch10/test_predictions.npz` for `cnn-adam` (seed-3)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-3/history.json` — Saved cifar10 full artifact `history.json` for `cnn-adam` (seed-3)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-3/metrics.json` — Saved cifar10 full artifact `metrics.json` for `cnn-adam` (seed-3)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-3/run.json` — Saved cifar10 full artifact `run.json` for `cnn-adam` (seed-3)
- `A` `experiments/runs/full/cifar10/cnn-adam/seed-3/test_predictions.npz` — Saved cifar10 full artifact `test_predictions.npz` for `cnn-adam` (seed-3)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-1/epoch10/metrics.json` — Saved cifar10 full artifact `epoch10/metrics.json` for `mlp-adam` (seed-1)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-1/epoch10/test_predictions.npz` — Saved cifar10 full artifact `epoch10/test_predictions.npz` for `mlp-adam` (seed-1)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-1/history.json` — Saved cifar10 full artifact `history.json` for `mlp-adam` (seed-1)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-1/metrics.json` — Saved cifar10 full artifact `metrics.json` for `mlp-adam` (seed-1)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-1/run.json` — Saved cifar10 full artifact `run.json` for `mlp-adam` (seed-1)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-1/test_predictions.npz` — Saved cifar10 full artifact `test_predictions.npz` for `mlp-adam` (seed-1)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-2/epoch10/metrics.json` — Saved cifar10 full artifact `epoch10/metrics.json` for `mlp-adam` (seed-2)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-2/epoch10/test_predictions.npz` — Saved cifar10 full artifact `epoch10/test_predictions.npz` for `mlp-adam` (seed-2)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-2/history.json` — Saved cifar10 full artifact `history.json` for `mlp-adam` (seed-2)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-2/metrics.json` — Saved cifar10 full artifact `metrics.json` for `mlp-adam` (seed-2)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-2/run.json` — Saved cifar10 full artifact `run.json` for `mlp-adam` (seed-2)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-2/test_predictions.npz` — Saved cifar10 full artifact `test_predictions.npz` for `mlp-adam` (seed-2)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-3/epoch10/metrics.json` — Saved cifar10 full artifact `epoch10/metrics.json` for `mlp-adam` (seed-3)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-3/epoch10/test_predictions.npz` — Saved cifar10 full artifact `epoch10/test_predictions.npz` for `mlp-adam` (seed-3)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-3/history.json` — Saved cifar10 full artifact `history.json` for `mlp-adam` (seed-3)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-3/metrics.json` — Saved cifar10 full artifact `metrics.json` for `mlp-adam` (seed-3)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-3/run.json` — Saved cifar10 full artifact `run.json` for `mlp-adam` (seed-3)
- `A` `experiments/runs/full/cifar10/mlp-adam/seed-3/test_predictions.npz` — Saved cifar10 full artifact `test_predictions.npz` for `mlp-adam` (seed-3)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-1/epoch10/metrics.json` — Saved fashion full artifact `epoch10/metrics.json` for `cnn-adam` (seed-1)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-1/epoch10/test_predictions.npz` — Saved fashion full artifact `epoch10/test_predictions.npz` for `cnn-adam` (seed-1)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-1/history.json` — Saved fashion full artifact `history.json` for `cnn-adam` (seed-1)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-1/metrics.json` — Saved fashion full artifact `metrics.json` for `cnn-adam` (seed-1)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-1/run.json` — Saved fashion full artifact `run.json` for `cnn-adam` (seed-1)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-1/test_predictions.npz` — Saved fashion full artifact `test_predictions.npz` for `cnn-adam` (seed-1)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-2/epoch10/metrics.json` — Saved fashion full artifact `epoch10/metrics.json` for `cnn-adam` (seed-2)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-2/epoch10/test_predictions.npz` — Saved fashion full artifact `epoch10/test_predictions.npz` for `cnn-adam` (seed-2)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-2/history.json` — Saved fashion full artifact `history.json` for `cnn-adam` (seed-2)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-2/metrics.json` — Saved fashion full artifact `metrics.json` for `cnn-adam` (seed-2)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-2/run.json` — Saved fashion full artifact `run.json` for `cnn-adam` (seed-2)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-2/test_predictions.npz` — Saved fashion full artifact `test_predictions.npz` for `cnn-adam` (seed-2)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-3/epoch10/metrics.json` — Saved fashion full artifact `epoch10/metrics.json` for `cnn-adam` (seed-3)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-3/epoch10/test_predictions.npz` — Saved fashion full artifact `epoch10/test_predictions.npz` for `cnn-adam` (seed-3)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-3/history.json` — Saved fashion full artifact `history.json` for `cnn-adam` (seed-3)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-3/metrics.json` — Saved fashion full artifact `metrics.json` for `cnn-adam` (seed-3)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-3/run.json` — Saved fashion full artifact `run.json` for `cnn-adam` (seed-3)
- `A` `experiments/runs/full/fashion/cnn-adam/seed-3/test_predictions.npz` — Saved fashion full artifact `test_predictions.npz` for `cnn-adam` (seed-3)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-1/epoch10/metrics.json` — Saved fashion full artifact `epoch10/metrics.json` for `mlp-adam` (seed-1)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-1/epoch10/test_predictions.npz` — Saved fashion full artifact `epoch10/test_predictions.npz` for `mlp-adam` (seed-1)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-1/history.json` — Saved fashion full artifact `history.json` for `mlp-adam` (seed-1)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-1/metrics.json` — Saved fashion full artifact `metrics.json` for `mlp-adam` (seed-1)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-1/run.json` — Saved fashion full artifact `run.json` for `mlp-adam` (seed-1)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-1/test_predictions.npz` — Saved fashion full artifact `test_predictions.npz` for `mlp-adam` (seed-1)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-2/epoch10/metrics.json` — Saved fashion full artifact `epoch10/metrics.json` for `mlp-adam` (seed-2)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-2/epoch10/test_predictions.npz` — Saved fashion full artifact `epoch10/test_predictions.npz` for `mlp-adam` (seed-2)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-2/history.json` — Saved fashion full artifact `history.json` for `mlp-adam` (seed-2)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-2/metrics.json` — Saved fashion full artifact `metrics.json` for `mlp-adam` (seed-2)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-2/run.json` — Saved fashion full artifact `run.json` for `mlp-adam` (seed-2)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-2/test_predictions.npz` — Saved fashion full artifact `test_predictions.npz` for `mlp-adam` (seed-2)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-3/epoch10/metrics.json` — Saved fashion full artifact `epoch10/metrics.json` for `mlp-adam` (seed-3)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-3/epoch10/test_predictions.npz` — Saved fashion full artifact `epoch10/test_predictions.npz` for `mlp-adam` (seed-3)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-3/history.json` — Saved fashion full artifact `history.json` for `mlp-adam` (seed-3)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-3/metrics.json` — Saved fashion full artifact `metrics.json` for `mlp-adam` (seed-3)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-3/run.json` — Saved fashion full artifact `run.json` for `mlp-adam` (seed-3)
- `A` `experiments/runs/full/fashion/mlp-adam/seed-3/test_predictions.npz` — Saved fashion full artifact `test_predictions.npz` for `mlp-adam` (seed-3)
- `A` `experiments/splits/cifar10.json` — Added fixed split definition `cifar10.json`
- `A` `experiments/splits/cifar10_jpeg_to_official.json` — Added fixed split definition `cifar10_jpeg_to_official.json`
- `A` `experiments/splits/fashion.json` — Added fixed split definition `fashion.json`
- `A` `notebooks/model_comparison.ipynb` — Added Colab notebook for controlled MLP/CNN/EfficientNetV2B0 experiments
- `A` `results/controlled_runs.csv` — Added per-seed controlled experiment run metrics CSV
- `A` `results/controlled_summary.csv` — Added aggregated mean/std controlled experiment summary CSV
- `A` `src/check_experiments.py` — Added verification script checking splits, warm-up identity, and metrics
- `A` `src/experiments.py` — Added controlled experiment training and evaluation pipeline
- `A` `src/export_experiments.py` — Added script exporting controlled runs into `dashboard/data/`

</details>

---

## `a3eb6e0` (2026-11-19): Add MLP and CNN model switch, collapsible sidebar, and trained models

Added live in-browser architecture switching between the plain MLP and the 2-block CNN across all eight optimizers, exported separate `w-mlp-*.json` and `w-cnn-*.json` weight files, and archived all 32 trained `.keras` models and training histories.

### What changed

- **Training and export scripts (`src/train.py`, `src/export_dashboard.py`, `notebooks/cnn_optimizers.ipynb`):** Trained both MLP and CNN across 8 optimizers on CIFAR-10 and Fashion-MNIST, saving 32 `.keras` checkpoints and `.history.json` files under `models/`.
- **Per-architecture dashboard payloads (`dashboard/data/*/w-mlp-*.json`, `w-cnn-*.json`, `data.json`, `summary.json`):** Replaced single-model `w-*.json` files with separate MLP and CNN weight exports.
- **Model switcher UI and docs (`dashboard/index*.html`, `README*.md`, `docs/screenshots/`, `results/`):** Added the MLP/CNN selector, collapsible sidebar, updated CSV/JSON result tables, and refreshed screenshots.

<details>
<summary>Changed files (146)</summary>

- `M` `.gitignore` — Updated ignore patterns for model checkpoints and caches
- `M` `README.id.md` — Documented MLP/CNN architecture switching and collapsible sidebar
- `M` `README.md` — Documented MLP/CNN architecture switching and collapsible sidebar
- `M` `dashboard/data/cifar10/data.json` — Updated CIFAR-10 dashboard metadata for MLP and CNN models
- `D` `dashboard/data/cifar10/w-adadelta.json` — Removed legacy single-architecture CIFAR-10 weight file `w-adadelta`
- `D` `dashboard/data/cifar10/w-adagrad.json` — Removed legacy single-architecture CIFAR-10 weight file `w-adagrad`
- `D` `dashboard/data/cifar10/w-adam.json` — Removed legacy single-architecture CIFAR-10 weight file `w-adam`
- `D` `dashboard/data/cifar10/w-adamw.json` — Removed legacy single-architecture CIFAR-10 weight file `w-adamw`
- `A` `dashboard/data/cifar10/w-cnn-adadelta.json` — Exported CIFAR-10 16-bit weights `w-cnn-adadelta`
- `A` `dashboard/data/cifar10/w-cnn-adagrad.json` — Exported CIFAR-10 16-bit weights `w-cnn-adagrad`
- `A` `dashboard/data/cifar10/w-cnn-adam.json` — Exported CIFAR-10 16-bit weights `w-cnn-adam`
- `A` `dashboard/data/cifar10/w-cnn-adamw.json` — Exported CIFAR-10 16-bit weights `w-cnn-adamw`
- `A` `dashboard/data/cifar10/w-cnn-nadam.json` — Exported CIFAR-10 16-bit weights `w-cnn-nadam`
- `A` `dashboard/data/cifar10/w-cnn-rmsprop.json` — Exported CIFAR-10 16-bit weights `w-cnn-rmsprop`
- `A` `dashboard/data/cifar10/w-cnn-sgd-momentum.json` — Exported CIFAR-10 16-bit weights `w-cnn-sgd-momentum`
- `A` `dashboard/data/cifar10/w-cnn-sgd.json` — Exported CIFAR-10 16-bit weights `w-cnn-sgd`
- `A` `dashboard/data/cifar10/w-mlp-adadelta.json` — Exported CIFAR-10 16-bit weights `w-mlp-adadelta`
- `A` `dashboard/data/cifar10/w-mlp-adagrad.json` — Exported CIFAR-10 16-bit weights `w-mlp-adagrad`
- `A` `dashboard/data/cifar10/w-mlp-adam.json` — Exported CIFAR-10 16-bit weights `w-mlp-adam`
- `A` `dashboard/data/cifar10/w-mlp-adamw.json` — Exported CIFAR-10 16-bit weights `w-mlp-adamw`
- `A` `dashboard/data/cifar10/w-mlp-nadam.json` — Exported CIFAR-10 16-bit weights `w-mlp-nadam`
- `A` `dashboard/data/cifar10/w-mlp-rmsprop.json` — Exported CIFAR-10 16-bit weights `w-mlp-rmsprop`
- `A` `dashboard/data/cifar10/w-mlp-sgd-momentum.json` — Exported CIFAR-10 16-bit weights `w-mlp-sgd-momentum`
- `A` `dashboard/data/cifar10/w-mlp-sgd.json` — Exported CIFAR-10 16-bit weights `w-mlp-sgd`
- `D` `dashboard/data/cifar10/w-nadam.json` — Removed legacy single-architecture CIFAR-10 weight file `w-nadam`
- `D` `dashboard/data/cifar10/w-rmsprop.json` — Removed legacy single-architecture CIFAR-10 weight file `w-rmsprop`
- `D` `dashboard/data/cifar10/w-sgd-momentum.json` — Removed legacy single-architecture CIFAR-10 weight file `w-sgd-momentum`
- `D` `dashboard/data/cifar10/w-sgd.json` — Removed legacy single-architecture CIFAR-10 weight file `w-sgd`
- `M` `dashboard/data/fashion/data.json` — Updated Fashion-MNIST dashboard metadata for MLP and CNN models
- `D` `dashboard/data/fashion/w-adadelta.json` — Removed legacy single-architecture Fashion-MNIST weight file `w-adadelta`
- `D` `dashboard/data/fashion/w-adagrad.json` — Removed legacy single-architecture Fashion-MNIST weight file `w-adagrad`
- `D` `dashboard/data/fashion/w-adam.json` — Removed legacy single-architecture Fashion-MNIST weight file `w-adam`
- `D` `dashboard/data/fashion/w-adamw.json` — Removed legacy single-architecture Fashion-MNIST weight file `w-adamw`
- `A` `dashboard/data/fashion/w-cnn-adadelta.json` — Exported Fashion-MNIST 16-bit weights `w-cnn-adadelta`
- `A` `dashboard/data/fashion/w-cnn-adagrad.json` — Exported Fashion-MNIST 16-bit weights `w-cnn-adagrad`
- `A` `dashboard/data/fashion/w-cnn-adam.json` — Exported Fashion-MNIST 16-bit weights `w-cnn-adam`
- `A` `dashboard/data/fashion/w-cnn-adamw.json` — Exported Fashion-MNIST 16-bit weights `w-cnn-adamw`
- `A` `dashboard/data/fashion/w-cnn-nadam.json` — Exported Fashion-MNIST 16-bit weights `w-cnn-nadam`
- `A` `dashboard/data/fashion/w-cnn-rmsprop.json` — Exported Fashion-MNIST 16-bit weights `w-cnn-rmsprop`
- `A` `dashboard/data/fashion/w-cnn-sgd-momentum.json` — Exported Fashion-MNIST 16-bit weights `w-cnn-sgd-momentum`
- `A` `dashboard/data/fashion/w-cnn-sgd.json` — Exported Fashion-MNIST 16-bit weights `w-cnn-sgd`
- `A` `dashboard/data/fashion/w-mlp-adadelta.json` — Exported Fashion-MNIST 16-bit weights `w-mlp-adadelta`
- `A` `dashboard/data/fashion/w-mlp-adagrad.json` — Exported Fashion-MNIST 16-bit weights `w-mlp-adagrad`
- `A` `dashboard/data/fashion/w-mlp-adam.json` — Exported Fashion-MNIST 16-bit weights `w-mlp-adam`
- `A` `dashboard/data/fashion/w-mlp-adamw.json` — Exported Fashion-MNIST 16-bit weights `w-mlp-adamw`
- `A` `dashboard/data/fashion/w-mlp-nadam.json` — Exported Fashion-MNIST 16-bit weights `w-mlp-nadam`
- `A` `dashboard/data/fashion/w-mlp-rmsprop.json` — Exported Fashion-MNIST 16-bit weights `w-mlp-rmsprop`
- `A` `dashboard/data/fashion/w-mlp-sgd-momentum.json` — Exported Fashion-MNIST 16-bit weights `w-mlp-sgd-momentum`
- `A` `dashboard/data/fashion/w-mlp-sgd.json` — Exported Fashion-MNIST 16-bit weights `w-mlp-sgd`
- `D` `dashboard/data/fashion/w-nadam.json` — Removed legacy single-architecture Fashion-MNIST weight file `w-nadam`
- `D` `dashboard/data/fashion/w-rmsprop.json` — Removed legacy single-architecture Fashion-MNIST weight file `w-rmsprop`
- `D` `dashboard/data/fashion/w-sgd-momentum.json` — Removed legacy single-architecture Fashion-MNIST weight file `w-sgd-momentum`
- `D` `dashboard/data/fashion/w-sgd.json` — Removed legacy single-architecture Fashion-MNIST weight file `w-sgd`
- `M` `dashboard/data/summary.json` — Updated cross-dataset summary metrics for both MLP and CNN
- `M` `dashboard/index.html` — Updated dashboard with MLP/CNN switcher and collapsible sidebar
- `M` `dashboard/index.id.html` — Updated dashboard with MLP/CNN switcher and collapsible sidebar
- `A` `docs/screenshots/en/collapsed.png` — Added English `collapsed` screenshot
- `M` `docs/screenshots/en/compare.png` — Updated English `compare` screenshot
- `M` `docs/screenshots/en/dark.png` — Updated English `dark` screenshot
- `M` `docs/screenshots/en/detail.png` — Updated English `detail` screenshot
- `M` `docs/screenshots/en/fashion.png` — Updated English `fashion` screenshot
- `M` `docs/screenshots/en/flow.png` — Updated English `flow` screenshot
- `M` `docs/screenshots/en/gallery.png` — Updated English `gallery` screenshot
- `A` `docs/screenshots/en/mlp.png` — Added English `mlp` screenshot
- `M` `docs/screenshots/en/mobile.png` — Updated English `mobile` screenshot
- `M` `docs/screenshots/en/training.png` — Updated English `training` screenshot
- `A` `docs/screenshots/id/collapsed.png` — Added Indonesian `collapsed` screenshot
- `M` `docs/screenshots/id/compare.png` — Updated Indonesian `compare` screenshot
- `M` `docs/screenshots/id/dark.png` — Updated Indonesian `dark` screenshot
- `M` `docs/screenshots/id/detail.png` — Updated Indonesian `detail` screenshot
- `M` `docs/screenshots/id/fashion.png` — Updated Indonesian `fashion` screenshot
- `M` `docs/screenshots/id/flow.png` — Updated Indonesian `flow` screenshot
- `M` `docs/screenshots/id/gallery.png` — Updated Indonesian `gallery` screenshot
- `A` `docs/screenshots/id/mlp.png` — Added Indonesian `mlp` screenshot
- `M` `docs/screenshots/id/mobile.png` — Updated Indonesian `mobile` screenshot
- `M` `docs/screenshots/id/training.png` — Updated Indonesian `training` screenshot
- `A` `models/cifar10/cnn-adadelta.history.json` — Saved CIFAR-10 training history `cnn-adadelta.history.json`
- `A` `models/cifar10/cnn-adadelta.keras` — Saved trained CIFAR-10 Keras model `cnn-adadelta.keras`
- `A` `models/cifar10/cnn-adagrad.history.json` — Saved CIFAR-10 training history `cnn-adagrad.history.json`
- `A` `models/cifar10/cnn-adagrad.keras` — Saved trained CIFAR-10 Keras model `cnn-adagrad.keras`
- `A` `models/cifar10/cnn-adam.history.json` — Saved CIFAR-10 training history `cnn-adam.history.json`
- `A` `models/cifar10/cnn-adam.keras` — Saved trained CIFAR-10 Keras model `cnn-adam.keras`
- `A` `models/cifar10/cnn-adamw.history.json` — Saved CIFAR-10 training history `cnn-adamw.history.json`
- `A` `models/cifar10/cnn-adamw.keras` — Saved trained CIFAR-10 Keras model `cnn-adamw.keras`
- `A` `models/cifar10/cnn-nadam.history.json` — Saved CIFAR-10 training history `cnn-nadam.history.json`
- `A` `models/cifar10/cnn-nadam.keras` — Saved trained CIFAR-10 Keras model `cnn-nadam.keras`
- `A` `models/cifar10/cnn-rmsprop.history.json` — Saved CIFAR-10 training history `cnn-rmsprop.history.json`
- `A` `models/cifar10/cnn-rmsprop.keras` — Saved trained CIFAR-10 Keras model `cnn-rmsprop.keras`
- `A` `models/cifar10/cnn-sgd-momentum.history.json` — Saved CIFAR-10 training history `cnn-sgd-momentum.history.json`
- `A` `models/cifar10/cnn-sgd-momentum.keras` — Saved trained CIFAR-10 Keras model `cnn-sgd-momentum.keras`
- `A` `models/cifar10/cnn-sgd.history.json` — Saved CIFAR-10 training history `cnn-sgd.history.json`
- `A` `models/cifar10/cnn-sgd.keras` — Saved trained CIFAR-10 Keras model `cnn-sgd.keras`
- `A` `models/cifar10/mlp-adadelta.history.json` — Saved CIFAR-10 training history `mlp-adadelta.history.json`
- `A` `models/cifar10/mlp-adadelta.keras` — Saved trained CIFAR-10 Keras model `mlp-adadelta.keras`
- `A` `models/cifar10/mlp-adagrad.history.json` — Saved CIFAR-10 training history `mlp-adagrad.history.json`
- `A` `models/cifar10/mlp-adagrad.keras` — Saved trained CIFAR-10 Keras model `mlp-adagrad.keras`
- `A` `models/cifar10/mlp-adam.history.json` — Saved CIFAR-10 training history `mlp-adam.history.json`
- `A` `models/cifar10/mlp-adam.keras` — Saved trained CIFAR-10 Keras model `mlp-adam.keras`
- `A` `models/cifar10/mlp-adamw.history.json` — Saved CIFAR-10 training history `mlp-adamw.history.json`
- `A` `models/cifar10/mlp-adamw.keras` — Saved trained CIFAR-10 Keras model `mlp-adamw.keras`
- `A` `models/cifar10/mlp-nadam.history.json` — Saved CIFAR-10 training history `mlp-nadam.history.json`
- `A` `models/cifar10/mlp-nadam.keras` — Saved trained CIFAR-10 Keras model `mlp-nadam.keras`
- `A` `models/cifar10/mlp-rmsprop.history.json` — Saved CIFAR-10 training history `mlp-rmsprop.history.json`
- `A` `models/cifar10/mlp-rmsprop.keras` — Saved trained CIFAR-10 Keras model `mlp-rmsprop.keras`
- `A` `models/cifar10/mlp-sgd-momentum.history.json` — Saved CIFAR-10 training history `mlp-sgd-momentum.history.json`
- `A` `models/cifar10/mlp-sgd-momentum.keras` — Saved trained CIFAR-10 Keras model `mlp-sgd-momentum.keras`
- `A` `models/cifar10/mlp-sgd.history.json` — Saved CIFAR-10 training history `mlp-sgd.history.json`
- `A` `models/cifar10/mlp-sgd.keras` — Saved trained CIFAR-10 Keras model `mlp-sgd.keras`
- `A` `models/fashion/cnn-adadelta.history.json` — Saved Fashion-MNIST training history `cnn-adadelta.history.json`
- `A` `models/fashion/cnn-adadelta.keras` — Saved trained Fashion-MNIST Keras model `cnn-adadelta.keras`
- `A` `models/fashion/cnn-adagrad.history.json` — Saved Fashion-MNIST training history `cnn-adagrad.history.json`
- `A` `models/fashion/cnn-adagrad.keras` — Saved trained Fashion-MNIST Keras model `cnn-adagrad.keras`
- `A` `models/fashion/cnn-adam.history.json` — Saved Fashion-MNIST training history `cnn-adam.history.json`
- `A` `models/fashion/cnn-adam.keras` — Saved trained Fashion-MNIST Keras model `cnn-adam.keras`
- `A` `models/fashion/cnn-adamw.history.json` — Saved Fashion-MNIST training history `cnn-adamw.history.json`
- `A` `models/fashion/cnn-adamw.keras` — Saved trained Fashion-MNIST Keras model `cnn-adamw.keras`
- `A` `models/fashion/cnn-nadam.history.json` — Saved Fashion-MNIST training history `cnn-nadam.history.json`
- `A` `models/fashion/cnn-nadam.keras` — Saved trained Fashion-MNIST Keras model `cnn-nadam.keras`
- `A` `models/fashion/cnn-rmsprop.history.json` — Saved Fashion-MNIST training history `cnn-rmsprop.history.json`
- `A` `models/fashion/cnn-rmsprop.keras` — Saved trained Fashion-MNIST Keras model `cnn-rmsprop.keras`
- `A` `models/fashion/cnn-sgd-momentum.history.json` — Saved Fashion-MNIST training history `cnn-sgd-momentum.history.json`
- `A` `models/fashion/cnn-sgd-momentum.keras` — Saved trained Fashion-MNIST Keras model `cnn-sgd-momentum.keras`
- `A` `models/fashion/cnn-sgd.history.json` — Saved Fashion-MNIST training history `cnn-sgd.history.json`
- `A` `models/fashion/cnn-sgd.keras` — Saved trained Fashion-MNIST Keras model `cnn-sgd.keras`
- `A` `models/fashion/mlp-adadelta.history.json` — Saved Fashion-MNIST training history `mlp-adadelta.history.json`
- `A` `models/fashion/mlp-adadelta.keras` — Saved trained Fashion-MNIST Keras model `mlp-adadelta.keras`
- `A` `models/fashion/mlp-adagrad.history.json` — Saved Fashion-MNIST training history `mlp-adagrad.history.json`
- `A` `models/fashion/mlp-adagrad.keras` — Saved trained Fashion-MNIST Keras model `mlp-adagrad.keras`
- `A` `models/fashion/mlp-adam.history.json` — Saved Fashion-MNIST training history `mlp-adam.history.json`
- `A` `models/fashion/mlp-adam.keras` — Saved trained Fashion-MNIST Keras model `mlp-adam.keras`
- `A` `models/fashion/mlp-adamw.history.json` — Saved Fashion-MNIST training history `mlp-adamw.history.json`
- `A` `models/fashion/mlp-adamw.keras` — Saved trained Fashion-MNIST Keras model `mlp-adamw.keras`
- `A` `models/fashion/mlp-nadam.history.json` — Saved Fashion-MNIST training history `mlp-nadam.history.json`
- `A` `models/fashion/mlp-nadam.keras` — Saved trained Fashion-MNIST Keras model `mlp-nadam.keras`
- `A` `models/fashion/mlp-rmsprop.history.json` — Saved Fashion-MNIST training history `mlp-rmsprop.history.json`
- `A` `models/fashion/mlp-rmsprop.keras` — Saved trained Fashion-MNIST Keras model `mlp-rmsprop.keras`
- `A` `models/fashion/mlp-sgd-momentum.history.json` — Saved Fashion-MNIST training history `mlp-sgd-momentum.history.json`
- `A` `models/fashion/mlp-sgd-momentum.keras` — Saved trained Fashion-MNIST Keras model `mlp-sgd-momentum.keras`
- `A` `models/fashion/mlp-sgd.history.json` — Saved Fashion-MNIST training history `mlp-sgd.history.json`
- `A` `models/fashion/mlp-sgd.keras` — Saved trained Fashion-MNIST Keras model `mlp-sgd.keras`
- `M` `notebooks/cnn_optimizers.ipynb` — Updated training notebook to train both MLP and CNN across 8 optimizers
- `M` `results/cifar10_results.csv` — Updated CIFAR-10 results table with MLP and CNN accuracies
- `M` `results/fashion_results.csv` — Updated Fashion-MNIST results table with MLP and CNN accuracies
- `M` `results/training_history.json` — Updated combined epoch-level training history for MLP and CNN
- `M` `src/export_dashboard.py` — Updated exporter to emit `w-mlp-*.json` and `w-cnn-*.json` weight payloads
- `M` `src/train.py` — Updated training script to support both MLP and CNN architectures

</details>

---

## `b56027c` (2026-11-18): Update exported dashboard data and .gitignore

Committed the per-dataset exported dashboard JSON payloads (`data.json`, `w-*.json`, and `summary.json`) under `dashboard/data/` for CIFAR-10 and Fashion-MNIST and adjusted `.gitignore` so those data artifacts stay tracked.

### What changed

- **Per-dataset JSON exports (`dashboard/data/cifar10/`, `dashboard/data/fashion/`, `dashboard/data/summary.json`):** Added exported `data.json` and 8 optimizer weight files per dataset alongside the combined summary JSON.
- **Ignore configuration (`.gitignore`):** Updated ignore rules to allow tracking exported dashboard data files.

<details>
<summary>Changed files (20)</summary>

- `M` `.gitignore` — Adjusted ignore rules for exported dashboard data directory
- `A` `dashboard/data/cifar10/data.json` — Added CIFAR-10 test image and run metadata JSON
- `A` `dashboard/data/cifar10/w-adadelta.json` — Added CIFAR-10 exported weights for `adadelta`
- `A` `dashboard/data/cifar10/w-adagrad.json` — Added CIFAR-10 exported weights for `adagrad`
- `A` `dashboard/data/cifar10/w-adam.json` — Added CIFAR-10 exported weights for `adam`
- `A` `dashboard/data/cifar10/w-adamw.json` — Added CIFAR-10 exported weights for `adamw`
- `A` `dashboard/data/cifar10/w-nadam.json` — Added CIFAR-10 exported weights for `nadam`
- `A` `dashboard/data/cifar10/w-rmsprop.json` — Added CIFAR-10 exported weights for `rmsprop`
- `A` `dashboard/data/cifar10/w-sgd-momentum.json` — Added CIFAR-10 exported weights for `sgd-momentum`
- `A` `dashboard/data/cifar10/w-sgd.json` — Added CIFAR-10 exported weights for `sgd`
- `A` `dashboard/data/fashion/data.json` — Added Fashion-MNIST test image and run metadata JSON
- `A` `dashboard/data/fashion/w-adadelta.json` — Added Fashion-MNIST exported weights for `adadelta`
- `A` `dashboard/data/fashion/w-adagrad.json` — Added Fashion-MNIST exported weights for `adagrad`
- `A` `dashboard/data/fashion/w-adam.json` — Added Fashion-MNIST exported weights for `adam`
- `A` `dashboard/data/fashion/w-adamw.json` — Added Fashion-MNIST exported weights for `adamw`
- `A` `dashboard/data/fashion/w-nadam.json` — Added Fashion-MNIST exported weights for `nadam`
- `A` `dashboard/data/fashion/w-rmsprop.json` — Added Fashion-MNIST exported weights for `rmsprop`
- `A` `dashboard/data/fashion/w-sgd-momentum.json` — Added Fashion-MNIST exported weights for `sgd-momentum`
- `A` `dashboard/data/fashion/w-sgd.json` — Added Fashion-MNIST exported weights for `sgd`
- `A` `dashboard/data/summary.json` — Added cross-dataset benchmark summary JSON

</details>

---

## `6f0942b` (2026-11-18): Add dataset switcher, reorganize dashboard data, and rewrite READMEs

Extended the training, export, and dashboard pipeline to support both Fashion-MNIST and CIFAR-10, reorganized flat JSON assets out of `dashboard/`, renamed the training notebook, and rewrote the bilingual READMEs.

### What changed

- **Dual-dataset training and export (`src/train.py`, `src/export_dashboard.py`, `notebooks/cnn_optimizers.ipynb`):** Added `--dataset` support for CIFAR-10 and Fashion-MNIST, renamed the notebook, and exported `results/cifar10_results.csv` and `results/fashion_results.csv`.
- **Dashboard dataset switcher (`dashboard/index.html`, `dashboard/index.id.html`):** Added dataset switching in the UI and removed legacy root-level `dashboard/data.json` and `dashboard/w-*.json` files.
- **Documentation and screenshots (`README.md`, `README.id.md`, `docs/screenshots/`, `.gitignore`):** Rewrote both READMEs for the two-dataset workflow, added `fashion.png`, and refreshed existing screenshots.

<details>
<summary>Changed files (37)</summary>

- `A` `.gitignore` — Added initial `.gitignore` for Python/model artifacts
- `M` `README.id.md` — Rewrote documentation for dual-dataset dashboard and reproduction workflow
- `M` `README.md` — Rewrote documentation for dual-dataset dashboard and reproduction workflow
- `D` `dashboard/data.json` — Removed legacy root-level dashboard payload `data.json`
- `M` `dashboard/index.html` — Updated dashboard with dataset switcher and modular assets
- `M` `dashboard/index.id.html` — Updated dashboard with dataset switcher and modular assets
- `D` `dashboard/w-adadelta.json` — Removed legacy root-level dashboard payload `w-adadelta.json`
- `D` `dashboard/w-adagrad.json` — Removed legacy root-level dashboard payload `w-adagrad.json`
- `D` `dashboard/w-adam.json` — Removed legacy root-level dashboard payload `w-adam.json`
- `D` `dashboard/w-adamw.json` — Removed legacy root-level dashboard payload `w-adamw.json`
- `D` `dashboard/w-nadam.json` — Removed legacy root-level dashboard payload `w-nadam.json`
- `D` `dashboard/w-rmsprop.json` — Removed legacy root-level dashboard payload `w-rmsprop.json`
- `D` `dashboard/w-sgd-momentum.json` — Removed legacy root-level dashboard payload `w-sgd-momentum.json`
- `D` `dashboard/w-sgd.json` — Removed legacy root-level dashboard payload `w-sgd.json`
- `M` `docs/screenshots/en/compare.png` — Updated English `compare` screenshot
- `M` `docs/screenshots/en/dark.png` — Updated English `dark` screenshot
- `M` `docs/screenshots/en/detail.png` — Updated English `detail` screenshot
- `A` `docs/screenshots/en/fashion.png` — Added English `fashion` screenshot
- `M` `docs/screenshots/en/flow.png` — Updated English `flow` screenshot
- `M` `docs/screenshots/en/gallery.png` — Updated English `gallery` screenshot
- `M` `docs/screenshots/en/mobile.png` — Updated English `mobile` screenshot
- `M` `docs/screenshots/en/training.png` — Updated English `training` screenshot
- `M` `docs/screenshots/id/compare.png` — Updated Indonesian `compare` screenshot
- `M` `docs/screenshots/id/dark.png` — Updated Indonesian `dark` screenshot
- `M` `docs/screenshots/id/detail.png` — Updated Indonesian `detail` screenshot
- `A` `docs/screenshots/id/fashion.png` — Added Indonesian `fashion` screenshot
- `M` `docs/screenshots/id/flow.png` — Updated Indonesian `flow` screenshot
- `M` `docs/screenshots/id/gallery.png` — Updated Indonesian `gallery` screenshot
- `M` `docs/screenshots/id/mobile.png` — Updated Indonesian `mobile` screenshot
- `M` `docs/screenshots/id/training.png` — Updated Indonesian `training` screenshot
- `R` `notebooks/cifar10_cnn_optimizers.ipynb` -> `notebooks/cnn_optimizers.ipynb` — Renamed notebook from CIFAR-10-only title to multi-dataset `cnn_optimizers.ipynb`
- `A` `results/cifar10_results.csv` — Added CIFAR-10 optimizer accuracy results CSV
- `A` `results/fashion_results.csv` — Added Fashion-MNIST optimizer accuracy results CSV
- `D` `results/optimizer_results.csv` — Removed legacy single-dataset results CSV
- `M` `results/training_history.json` — Updated training histories for both CIFAR-10 and Fashion-MNIST
- `M` `src/export_dashboard.py` — Updated exporter to write per-dataset subfolders
- `M` `src/train.py` — Updated training script to support `--dataset fashion` and `cifar10`

</details>

---

## `82b7015` (2026-11-17): Initial upload of CNN optimizer explorer dashboard and results

Initial repository release containing the CIFAR-10 CNN training script, 16-bit browser weight exporter, standalone bilingual interactive dashboard, training results, screenshots, and bilingual documentation.

### What changed

- **Training and weight export (`src/train.py`, `src/export_dashboard.py`, `notebooks/cifar10_cnn_optimizers.ipynb`, `requirements.txt`):** Trained 8 optimizers from identical initial weights and exported `dashboard/data.json` plus `dashboard/w-*.json` payloads.
- **Interactive bilingual dashboard (`dashboard/index.html`, `dashboard/index.id.html`, `index.html`):** Built live forward-pass visualization, feature maps, training curves, and test gallery in English and Indonesian.
- **Results and documentation (`results/`, `docs/screenshots/`, `README.md`, `README.id.md`):** Published optimizer accuracy CSV/JSON results, 14 bilingual screenshots, and project READMEs.

<details>
<summary>Changed files (34)</summary>

- `A` `README.id.md` — Initial bilingual README documenting the CNN optimizer explorer
- `A` `README.md` — Initial bilingual README documenting the CNN optimizer explorer
- `A` `dashboard/data.json` — Initial CIFAR-10 dashboard metadata and test sample payload
- `A` `dashboard/index.html` — Initial standalone interactive dashboard page
- `A` `dashboard/index.id.html` — Initial standalone interactive dashboard page
- `A` `dashboard/w-adadelta.json` — Initial exported CIFAR-10 CNN weights for `adadelta`
- `A` `dashboard/w-adagrad.json` — Initial exported CIFAR-10 CNN weights for `adagrad`
- `A` `dashboard/w-adam.json` — Initial exported CIFAR-10 CNN weights for `adam`
- `A` `dashboard/w-adamw.json` — Initial exported CIFAR-10 CNN weights for `adamw`
- `A` `dashboard/w-nadam.json` — Initial exported CIFAR-10 CNN weights for `nadam`
- `A` `dashboard/w-rmsprop.json` — Initial exported CIFAR-10 CNN weights for `rmsprop`
- `A` `dashboard/w-sgd-momentum.json` — Initial exported CIFAR-10 CNN weights for `sgd-momentum`
- `A` `dashboard/w-sgd.json` — Initial exported CIFAR-10 CNN weights for `sgd`
- `A` `docs/screenshots/en/compare.png` — Initial English screenshot of compare view
- `A` `docs/screenshots/en/dark.png` — Initial English screenshot of dark view
- `A` `docs/screenshots/en/detail.png` — Initial English screenshot of detail view
- `A` `docs/screenshots/en/flow.png` — Initial English screenshot of flow view
- `A` `docs/screenshots/en/gallery.png` — Initial English screenshot of gallery view
- `A` `docs/screenshots/en/mobile.png` — Initial English screenshot of mobile view
- `A` `docs/screenshots/en/training.png` — Initial English screenshot of training view
- `A` `docs/screenshots/id/compare.png` — Initial Indonesian screenshot of compare view
- `A` `docs/screenshots/id/dark.png` — Initial Indonesian screenshot of dark view
- `A` `docs/screenshots/id/detail.png` — Initial Indonesian screenshot of detail view
- `A` `docs/screenshots/id/flow.png` — Initial Indonesian screenshot of flow view
- `A` `docs/screenshots/id/gallery.png` — Initial Indonesian screenshot of gallery view
- `A` `docs/screenshots/id/mobile.png` — Initial Indonesian screenshot of mobile view
- `A` `docs/screenshots/id/training.png` — Initial Indonesian screenshot of training view
- `A` `index.html` — Root redirect page pointing to `dashboard/`
- `A` `notebooks/cifar10_cnn_optimizers.ipynb` — Initial Colab training notebook for CIFAR-10 optimizers
- `A` `requirements.txt` — Initial Python dependency list
- `A` `results/optimizer_results.csv` — Initial CIFAR-10 optimizer accuracy table
- `A` `results/training_history.json` — Initial epoch-by-epoch training history JSON
- `A` `src/export_dashboard.py` — Initial script exporting `.keras` weights and test tiles for the browser
- `A` `src/train.py` — Initial training script for the 8 CNN optimizers

</details>
