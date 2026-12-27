# Project memory

## Product intent & audience

- "Waterbody Segmentation": segments water bodies in satellite/aerial images. Users upload an image, tune optimization settings (nests, iterations, abandonment rate — suggesting a cuckoo-search-style metaheuristic), and receive: original image, water-index map, water mask, colored overlay, and stats (water coverage %, estimated area).
- Audience appears technical/analysis-oriented (remote sensing / GIS-style workflows).

## Brand personality & voice

- Not yet established; utility/analysis tool tone inferred.

## Visual design & UX direction

- Flow inferred: upload → configure parameters → view multi-output results (images + stats) on one page.
- No explicit styling direction yet; presentation is results-heavy (multiple visual outputs plus numeric stats).

## Decisions, constraints & rationale

- Original stack is Python/Flask (`app.py`, port 5000; `runtime.txt` suggests Heroku-style hosting), which **cannot run in Bolt's preview** — the preview only supports the standard JS/Vite workflow, and background-started Python processes don't persist between terminal sessions. This caused a "no preview" complaint.
- Proposed path forward (pending user confirmation): rebuild as a browser-based web app running segmentation client-side via OpenCV in the browser — algorithm is pure math and translates directly, enabling live preview.
- Environment lacks preinstalled pip; system Python is PEP 668 protected. Install with `python3 -m pip install --user --break-system-packages <pkg>`. Dependencies (Flask, NumPy, OpenCV, Matplotlib, Pillow) verified importable — relevant only if staying on Python.
- Supabase integration intentionally not wired up: nothing to persist; revisit if storing results/history.

## Open questions & assumptions

- Awaiting user decision: convert to browser-based app (recommended) vs. keep Python for external hosting.
- Whether users need batch processing, image format/size limits, or result export is unknown.
- Branding, styling, and accessibility preferences not yet specified.