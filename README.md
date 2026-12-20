# Endacopia room map

An interactive, zoomable graph of how rooms in Endacopia connect. Each connection comes from a player `ChangeRoom` call found in the decompiled game scripts.

- Click a room to see its exits and entrances, the function that triggers each one, and the `if` conditions around it.
- Dashed orange lines are conditional connections, dotted blue lines are triggered automatically by script (cutscenes), solid grey lines are plain exits.
- Room names are not in the scripts. You can name rooms in the side panel; names are stored in your browser only.

Limits: only `cEgo` and `player` calls with a literal room number are drawn. Moves to a room held in a variable are not. "Conditional" is a heuristic based on the surrounding `if`, not a verified in-game result.

This is an unofficial fan tool. It contains no game assets, only room numbers and short script condition snippets.

## Publish on GitHub Pages

1. Put `index.html` at the root of a repository.
2. Settings, then Pages, then deploy from the `main` branch, `/ (root)`.
