# Auckland Network Editor

A map editor in alpha for Auckland's buses, trains and ferries that runs in the browser.

Drag a route and it snaps to real streets, then the lines around it shuffle over to make room. The starting map is based on Auckland Transport's network, with the same split between frequent, connector, peak-only and ferry routes.

Work saves in the browser as it happens, and maps can be exported as JSON or SVG. Things may still change between versions, including how routes are drawn and how files are saved, so keep a backup of anything important.

## Version log

- **0.2.0 alpha** (30 December 2026) adds straight sections off the streets by holding Shift, and splitting a line into parts that stay on the same route. Maps with straight sections won't open in older versions.
- **0.1.1 alpha** (29 December 2026) adds plans, which are separate versions of the map that can be named, duplicated and deleted. Also fixes imported regions disappearing on reload and makes dragging smoother.
- **0.1.0 alpha** (28 December 2026) was the first public version.
