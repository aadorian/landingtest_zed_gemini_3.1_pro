# Ch. 9 — Showing Complex Data (Information Graphics)

## Core concepts: the questions good infographics answer

- **Organizational models — how is the data organized?** Choose the display to match the data's inherent structure: linear (lists), tabular (tables), hierarchical (trees, treemaps), network (graphs), geographic (maps), temporal (timelines) — plus combinations.
- **Preattentive variables — what's related to what?** Certain visual properties are perceived instantly, before conscious attention: position, color hue, color value/intensity, size, shape, orientation, texture, motion. Use them to encode data dimensions; position and length are the most accurately read (hence bar charts beat pie charts for comparison).
- **Navigation & browsing — how can I explore?** Overview first, then zoom and filter, details on demand (Shneiderman's mantra). Support panning/zooming for big spaces.
- **Sorting & rearranging:** letting users re-sort tables or reorder dimensions reveals patterns invisible in any fixed arrangement.
- **Searching & filtering:** reduce the visible dataset to the relevant subset without losing context.
- **The actual data values:** users eventually need precise numbers — provide them on demand (Datatips) without cluttering the overview.
- **Honesty & clarity:** axes from zero (for bars), labeled units, no chartjunk, no misleading 3D/dual-axis tricks.

## Patterns

### Datatips
**What:** Hovering/tapping a data point shows a tooltip with its precise values and details.
**Use when:** Any chart or map where the overview must stay clean but exact values matter.
**Why:** Details on demand — precision without clutter.
**How:** Rich tooltip near the point (name, values, context); highlight the hovered element; generous hit areas; on touch, tap-to-reveal with dismiss.

### Data Spotlight
**What:** Hovering/selecting one data series highlights it and dims all others.
**Use when:** Dense multi-series charts where lines/areas overlap and individual series are hard to trace.
**Why:** Focus + context: the eye follows the highlighted series while the rest remain as reference.
**How:** On hover/click of a series or legend item, saturate it and gray out the rest; sticky selection for comparison of 2–3 series; smooth transitions.

### Dynamic Queries
**What:** Interactive controls (sliders, checkboxes, ranges) that filter the visualization immediately and continuously — no "submit" button.
**Use when:** Users explore a dataset by constraining dimensions (price range, date span, categories).
**Why:** Instant visual feedback turns filtering into exploration; users see how the data responds to each constraint.
**How:** Filter controls adjacent to the display; update in real time (<100ms feel); show result counts; allow easy reset; keep filters visible as signposts of the current subset.

### Data Brushing
**What:** Selecting data points in one view highlights the same points in all other linked views.
**Use when:** Multiple simultaneous views of the same dataset (scatterplot + map + table).
**Why:** Reveals cross-dimensional relationships: "these outliers here are *those* points there."
**How:** Linked selection across views (click, lasso, range); consistent highlight color; selection also feeds detail tables and Datatips.

### Multi-Y Graph
**What:** Several graphs sharing one X axis (usually time), stacked vertically with separate Y axes.
**Use when:** Comparing differently-scaled or differently-united measures over the same domain (price + volume; CPU + memory + network).
**Why:** Aligns the shared dimension for correlation-spotting while keeping each measure's scale honest (avoids dual-axis distortion).
**How:** Stack panels with the identical X range, aligned gridlines; label each Y clearly; shared cursor/crosshair with Datatips across all panels.

### Small Multiples
**What:** A grid of many small charts with identical axes/format, one per category or period.
**Use when:** Comparing one relationship across many slices (sales per region, metric per month).
**Why:** Identical frames make differences pop; far clearer than one overloaded multi-series chart. (Tufte: "at the heart of quantitative reasoning is a single question: compared to what?")
**How:** Same chart type, scale, and size for every cell; order meaningfully; label each cell; keep each cell simple (one series ideal).
