# The Table converter

Converts table-like data from one format to another, e.g. ascii graphics to markdown or csv to html.


New architecture:
- Auto-detects input format (shown as a blue badge next to "Input")
- Parses to a flat string[][] — no header/body distinction
- Output has 4 format tabs: ASCII · Markdown · CSV · HTML

Parsers added:
- Markdown — strips |---| separator lines, parses all | ... | rows
- CSV — handles quoted fields, escaped "" within quotes
- HTML — uses DOMParser, treats <td> and <th> identically

Renderers:
- ASCII — compact box with top/bottom border only, no internal separators
- Markdown — first row becomes the required header row, rest are body
- CSV — quotes only when the value contains , " or newlines
- HTML — all <td>, properly HTML-escaped
