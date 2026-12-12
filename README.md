# dhc-scout-tiles-south2

Generated Divide Scout activity-model factor tiles for the south region, part 2 (the first South repo,
`dhc-scout-tiles-south`, holds the map layers and Arkansas; this one keeps each repo under 5 GB). Don't edit by hand.

- Each state's factor tiles go under `public/<state>/`, built by the `draw-planner` pipeline (`build_state.sh`:
  `scout_model_prep.py` then `elk_tiles_part.py`; see its `docs/OPERATIONS.md`).
- Served by the Cloudflare Worker `dhc-scout-tiles-south2` (static assets only, CORS open, one-day cache).
