# Scoop Rush levels

`levels.json` is downloaded by the Scoop Rush game to add new levels without an app update.
`privacy.html` is the game's privacy policy: https://salugames.github.io/scoop-rush-levels/privacy.html

**Do not edit by hand.** In Unity, add new levels to `Data/Levels/RemoteLevelCatalog` (in order), run
**Tools > Scoop Rush > Export Remote Levels**, then copy the exported `levels.json` here and push.

Rules:
- Append only: never reorder or remove levels (player progress is saved by position).
- Only existing flavors and art (new art needs an app update).
