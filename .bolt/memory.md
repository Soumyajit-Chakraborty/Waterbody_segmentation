# Project memory

## Product intent & audience

- "Waterbody Segmentation": a Python/Flask web app that segments water bodies in satellite/aerial images.
- Users upload an image, adjust optimization settings (number of nests, iterations, abandonment rate), and receive: original image, water-index map, water mask, colored overlay, and stats (water coverage %, estimated area).
- Audience appears technical/analysis-oriented (remote sensing / GIS-style workflows).

## Brand personality & voice

- Not yet established; utility/analysis tool tone inferred.

## Visual design & UX direction

- Flow inferred: upload → configure parameters → view multi-output results (images + statistics) on one page.
- No explicit styling direction given yet; presentation is results-heavy (multiple visual outputs plus numeric stats).

## Decisions, constraints & rationale

- Stack is Python/Flask (not the typical Bolt JavaScript stack); entry point is `app.py`, serving on port 5000.
- Dependencies installed and app confirmed to load without errors.
- Environment lacks preinstalled pip; system Python is PEP 668 protected. Install packages with `python3 -m pip install --user --break-system-packages <pkg>` (bare `pip` is unavailable). Dependencies: Flask, NumPy, OpenCV, Matplotlib, Pillow — all verified importable.
- Supabase integration intentionally not wired up: app is purely image processing with nothing to persist; revisit if storing results/history.
- Optimization parameters (nests, iterations, abandonment rate) suggest a metaheuristic (e.g., cuckoo search) driving segmentation.

## Open questions & assumptions

- Assumed no persistence needed; user may want to save analysis results or upload history later.
- Whether users need batch processing, image formats/size limits, or export of results is unknown.
- Branding, styling, and accessibility preferences not yet specified.