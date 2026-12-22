# journey

An interactive 3D globe of my route so far.

**[View it live →](https://sinemonie.github.io/wheres-simone/)**

Drag to spin the globe, click a stop in the sidebar to fly there, or hit "Do it all again" to replay the whole thing in sequence. "Night flight" and "Day flight" switch between dark and light.

Colours and fonts are CSS variables at the top of `index.html` (the globe reads them too), and the theme is set by `data-theme="light"` or `"dark"` on `<html>`.

Built with [Three.js](https://threejs.org/) and real country geometry via [D3](https://d3js.org/) + [world-atlas](https://github.com/topojson/world-atlas) — no frameworks or build step: everything is in `index.html`, with the two libraries in `vendor/`.
