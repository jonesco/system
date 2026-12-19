# Jonesco System: instructions for agents

Read `README.md` and `PRINCIPLES.md` first. Never edit a `v/` folder once it is pushed.

## Style specimens page (`resources/style-specimens.html`)

Every card describes a **style or technique**, not the example drawn on its plate.

- **`d` (description):** define the style by its traits: what it looks like, how it behaves, what makes it recognizable. A reader who has never seen the plate should still understand the style.
  - Good: "Solid shapes and clean edges define form through color and contrast, with little or no shading."
  - Bad: "A robin on a branch in flat colors." That describes the example art.
  - Do not name the subject of the plate (the vase, the locomotive, the sphere) or what the demo happens to show.
- **No demo instructions in `d`.** Do not write "Drag the slider", "Select a node" or "Tap an edge". Controls belong in the plate's own UI (and in its `still` or help text), not in the card description.
- **Reusable.** The copied "style as AI context" text comes from these fields, so it must read as a brief for the style, not a caption for the picture.
- **`use`:** where the style fits, as a short list. **`how`:** what it is built with.
- Check the new entry against the existing cards before adding it. Match their length and voice, and keep American spelling.
- Mark a new batch by updating `NEW_BATCH` and the `added`/`batch` value, not by editing old cards.
