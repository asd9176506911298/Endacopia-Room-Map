# Endacopia maps

Two interactive, zoomable graphs built from the decompiled game scripts.

**Rooms.** How rooms connect. Each connection comes from a player `ChangeRoom` call.

- Click a room to see its exits and entrances, the function that triggers each one, and the `if` conditions around it.
- Dashed orange lines are conditional connections, dotted blue lines are triggered automatically by script (cutscenes), solid grey lines are plain exits.
- Room names are not in the scripts. You can name rooms in the side panel; names are stored in your browser only.

**Story flags.** How the 127 global script variables relate. An arrow `A -> B` means B is assigned inside an `if` that checks A. A weaker option also links flags that are checked and set in the same function. Click a flag to see where it is set (with values and conditions), where it is checked, and what it depends on or unlocks. Room links jump to the room map. System flags (audio channels, pause switch and similar) are hidden by default.

Limits: the relations are read from code structure and are not verified in game. Only `cEgo` and `player` calls with a literal room number are drawn. Moves to a room held in a variable are not. "Conditional" is a heuristic based on the surrounding `if`, not a verified in-game result.

This is an unofficial fan tool. It contains no game assets, only room numbers and short script condition snippets.

## Publish on GitHub Pages

1. Put `index.html` at the root of a repository.
2. Settings, then Pages, then deploy from the `main` branch, `/ (root)`.