<html>
<head>
<meta charset="UTF-8">
</head>
<body>

<h1><span class="s1"><b>Terraria .map Viewer</b></span></h1>

<p class="p3">A browser-based viewer and decoder for Terraria </span><code>.map</code><span class="s2"> files.</p>

<p class="p3">This project reads Terraria’s map data, decompresses and decodes the map stream, and renders the resulting world map onto an HTML canvas. It also provides file information, cell inspection, diagnostic rendering modes, and full-resolution PNG export.</p>
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0df14cec-7752-4106-ae0a-4df86d28a7d1" />
<img width="1280" height="800" alt="image" src="https://github.com/user-attachments/assets/fb8d6f1e-aa2a-4b21-85d7-a6ec4680acff" />
<img width="1280" height="800" alt="image" src="https://github.com/user-attachments/assets/864b3ac7-c328-4595-8ef9-00d10f37196b" />
<img width="1280" height="800" alt="image" src="https://github.com/user-attachments/assets/f5d94dd8-dcec-4597-a6ea-390ae3452ebe" />

<h2><span class="s1"><b>Features</b></span></h2>

<ul><li><span class="s1"><b>Load </b><b><code>.map</code></b><b> files</b></span><span class="s2"> directly from your device.</span></li><li><span class="s1"><b>Decode map data</b></span><span class="s2"> and inspect the file’s header information.</span></li><li><span class="s1"><b>Render world maps</b></span><span class="s2"> using category- and type-based diagnostic colors.</span></li><li><span class="s1"><b>Inspect individual cells</b></span><span class="s2"> by hovering over the map.</span></li><li><span class="s1"><b>View cell information</b></span><span class="s2">, including coordinates, map index, raw ID, kind, type, subtype, light, and paint color.</span></li><li><span class="s1"><b>Zoom and pan</b></span><span class="s2"> using the mouse, touch, or trackpad.</span></li><li><span class="s1"><b>Fit the map</b></span><span class="s2"> to the available viewing area.</span></li><li><span class="s1"><b>Export maps as PNG</b></span><span class="s2"> at their original decoded resolution.</span></li><li><span class="s1"><b>Apply saved lighting</b></span><span class="s2"> to the rendered map.</span></li><li><span class="s1"><b>Debug mode</b></span><span class="s2"> for additional diagnostic coloring.</span></li><li><span class="s1"><b>Paint view mode</b></span><span class="s2"> for examining paint-related data.</span></li><li><span class="s1"><b>Display decoded metadata</b></span><span class="s2">, including world name, world ID, dimensions, format version, revision, and lookup counts.</span></li><li><span class="s1"><b>Support multiple compressed data blocks</b></span><span class="s2"> and map stream chunks.</span></li></ul>

<h2><span class="s1"><b>Usage</b></span></h2>

<ol start="1"><li><span class="s1">Download or clone this repository, or open <a href="https://dan9936054.github.io/Terraria-.map-Viewer/">the website</a></span></li><li><span class="s1">Make sure </span><code>lookup.json</code><span class="s1"> is located in the same directory as the HTML file.</span></li><li><span class="s1">Open the HTML file in a modern web browser.</span></li><li><span class="s1">Click </span><span class="s2"><b>Open .map file</b></span><span class="s1">.</span></li><li><span class="s1">Select a Terraria </span><code>.map</code><span class="s1"> file.</span></li><li><span class="s1">Explore the rendered map using the zoom and pan controls.</span></li></ol>

<p class="p3">No server-side processing is required. The map is read and processed locally in the browser.</p>

<h2><span class="s1"><b>Controls</b></span></h2>


<table border="1" cellspacing="0" cellpadding="8" width="100%" style="width: 100%; border-collapse: collapse; border: 1px solid;"><thead><tr><th style="border: 1px solid; padding: 8px 12px; white-space: nowrap;">
<p class="p1"><b>Control</b></p>
</th><th style="border: 1px solid; padding: 8px 12px; white-space: nowrap;">
<p class="p1"><b>Function</b></p>
</th></tr></thead><tbody><tr><td style="border: 1px solid; padding: 8px 12px; white-space: nowrap;">
<p class="p1">Open </span><code>.map</code><span class="s1"> file</p>
</td><td style="border: 1px solid; padding: 8px 12px; white-space: nowrap;">
<p class="p1">Load a map file</p>
</td></tr><tr><td style="border: 1px solid; padding: 8px 12px; white-space: nowrap;">
<p class="p1">Fit map</p>
</td><td style="border: 1px solid; padding: 8px 12px; white-space: nowrap;">
<p class="p1">Fit the map to the viewing area</p>
</td></tr><tr><td style="border: 1px solid; padding: 8px 12px; white-space: nowrap;">
<p class="p1"><code>+</code><span class="s2"> / </span><code>−</code></p>
</td><td style="border: 1px solid; padding: 8px 12px; white-space: nowrap;">
<p class="p1">Zoom in or out</p>
</td></tr><tr><td style="border: 1px solid; padding: 8px 12px; white-space: nowrap;">
<p class="p1">Mouse wheel</p>
</td><td style="border: 1px solid; padding: 8px 12px; white-space: nowrap;">
<p class="p1">Zoom around the pointer</p>
</td></tr><tr><td style="border: 1px solid; padding: 8px 12px; white-space: nowrap;">
<p class="p1">Drag</p>
</td><td style="border: 1px solid; padding: 8px 12px; white-space: nowrap;">
<p class="p1">Pan around the map</p>
</td></tr><tr><td style="border: 1px solid; padding: 8px 12px; white-space: nowrap;">
<p class="p1">Pinch</p>
</td><td style="border: 1px solid; padding: 8px 12px; white-space: nowrap;">
<p class="p1">Zoom using touch</p>
</td></tr><tr><td style="border: 1px solid; padding: 8px 12px; white-space: nowrap;">
<p class="p1">Apply saved light</p>
</td><td style="border: 1px solid; padding: 8px 12px; white-space: nowrap;">
<p class="p1">Apply the map’s stored lighting</p>
</td></tr><tr><td style="border: 1px solid; padding: 8px 12px; white-space: nowrap;">
<p class="p1">Debug mode</p>
</td><td style="border: 1px solid; padding: 8px 12px; white-space: nowrap;">
<p class="p1">Enable diagnostic rendering</p>
</td></tr><tr><td style="border: 1px solid; padding: 8px 12px; white-space: nowrap;">
<p class="p1">Paint view mode</p>
</td><td style="border: 1px solid; padding: 8px 12px; white-space: nowrap;">
<p class="p1">Enable paint-oriented rendering</p>
</td></tr><tr><td style="border: 1px solid; padding: 8px 12px; white-space: nowrap;">
<p class="p1">Download PNG</p>
</td><td style="border: 1px solid; padding: 8px 12px; white-space: nowrap;">
<p class="p1">Export the decoded map</p>
</td></tr></tbody></table>


<h2><span class="s1"><b>Rendering</b></span></h2>

<p class="p3">The viewer uses diagnostic colors based on map categories and tile or wall types.</p>

<p class="p3">These colors are intended to help identify map structures and decoded data. They are </span><span class="s1"><b>not an exact recreation of Terraria’s in-game map palette</b></span><span class="s2">.</p>

<p class="p3">Unexplored or unavailable cells may remain transparent or appear as empty areas, depending on the decoded map data and selected rendering mode.</p>

<p class="p3">The </span><code>lookup.json</code><span class="s2"> file provides additional information used to identify tile types, wall types, paints, liquids, and other map data. it also keeps the colors up to date.<br>
<a href="https://github.com/AnonUserGuy/terraria-minimap-data">more info</a> </p>

<h2><span class="s1"><b>Technical details</b></span></h2>

<p class="p4">The viewer is implemented using:</p>

<ul><li><span class="s1">HTML</span></li><li><span class="s1">CSS</span></li><li><span class="s1">JavaScript</span></li><li><span class="s1">HTML Canvas</span></li><li><code>DataView</code><span class="s2"> and typed arrays</span></li><li><code>DecompressionStream</code></li><li><code>Blob</code><span class="s2"> and </span><code>Response</code><span class="s2"> APIs</span></li></ul>

<p class="p4">The decoder includes support for:</p>

<ul><li><span class="s1">Terraria map file headers</span></li><li><span class="s1">Version information</span></li><li><span class="s1">Tile and wall lookup tables</span></li><li><span class="s1">Compressed map data</span></li><li><span class="s1">Legacy map records with run-length encoding</span></li><li><span class="s1">Modern map cell records</span></li><li><span class="s1">Map lighting and paint information</span></li></ul>

<p class="p3">The parser performs basic structural checks and reports errors when it encounters invalid or unexpected data.</p>

<h2><span class="s1"><b>Requirements</b></span></h2>

<p class="p4">A modern browser with support for:</p>

<ul><li><span class="s1">JavaScript</span></li><li><span class="s1">HTML Canvas</span></li><li><code>DecompressionStream</code></li><li><code>BigInt</code></li><li><code>ResizeObserver</code></li></ul>

<p class="p3">The viewer also requires the accompanying </span><code>lookup.json</code><span class="s2"> file for the complete lookup-based rendering and naming functionality.</p>

<h2><span class="s1"><b>Limitations</b></span></h2>

<ul><li><span class="s1">The renderer uses diagnostic colors rather than Terraria’s exact map appearance.</span></li><li><span class="s1">Map format support is best-effort and may vary between Terraria versions.</span></li><li><span class="s1">Newer or undocumented map formats may not decode correctly.</span></li><li><span class="s1">Some cell names or colors may be unavailable if the lookup data is missing or incomplete.</span></li><li><span class="s1">The viewer does not modify Terraria world files or map files.</span></li></ul>

<h2><span class="s1"><b>Project structure</b></span></h2>


<pre><code class="language-text">Terraria-Map-Viewer/
├── index.html
└── lookup.json</code></pre>


<p class="p1">The HTML file contains the viewer, decoder, and rendering logic. The JSON file contains lookup information used to interpret and color map data.</p>

<h2><span class="s1"><b>Disclaimer</b></span></h2>

<p class="p1">This project is an independent map-file inspection tool and is not affiliated with or endorsed by Re-Logic.</p>

<p class="p4">Terraria is a trademark of Re-Logic.</p>

</body>
</html>
