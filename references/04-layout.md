# Ch. 4 — Layout of Screen Elements

## Core concepts

- **Visual hierarchy:** the layout itself should communicate what's most important, what to read first, and what belongs together — before the user reads a word.
- **What makes things look important:** size (bigger = more important), position (top/upper-left in LTR cultures), density/whitespace around it, contrast of color and value, rich media (images dominate text), and typographic weight.
- **Four key Gestalt principles:**
  - **Proximity** — things close together are perceived as related (the strongest grouping tool; use spacing before boxes/lines)
  - **Similarity** — things that look alike (shape, color, size) read as the same kind
  - **Continuity** — aligned elements are perceived as a connected line/flow (grids work because of this)
  - **Closure** — we perceive implied enclosures; whitespace can form "boxes" without borders
- **Visual flow:** design the path the eye follows — focal points in intended reading order; don't fight natural scanning (F/Z patterns).
- **Dynamic displays:**
  - **Responsive Enabling** — controls stay visible but disabled until applicable (shows what's possible)
  - **Progressive Disclosure** — show only what's needed now; reveal advanced/secondary content on demand
  - **UI Regions** — establish consistent functional zones (header, nav, content, sidebar, footer)

## Patterns

### Visual Framework
**What:** A consistent template of layout, colors, fonts, and styling shared across all screens.
**Use when:** Any multi-screen product.
**Why:** Consistency lets users learn the framework once, then focus only on content differences; strengthens brand and reduces development cost.
**How:** Define grid, regions, type scale, color roles, and component styles once; vary only content; implement as reusable templates/components (see ch. 11).

### Center Stage
**What:** The primary content/workspace occupies the largest, most central area; tools and secondary info surround it.
**Use when:** Screens with one clear primary artifact — editors, article pages, single-item Focus views.
**Why:** Instantly answers "what is this screen for?"; keeps attention on the work.
**How:** Make the stage visibly dominant (largest region, top-left-ish anchor); avoid competing elements of similar size; peripheral panels stay visually quiet.

### Grid of Equals
**What:** Items of equal importance laid out in a uniform grid with identical cell styling.
**Use when:** Peer items competing evenly for attention: products, articles, dashboards of options.
**Why:** Similarity + alignment communicate "these are the same kind, pick any"; no false hierarchy.
**How:** Same size/format per cell (image, title, metadata in the same spots); generous, even gutters; responsive column count.

### Titled Sections
**What:** Content divided into sections with prominent titles, visually separated.
**Use when:** Pages with lots of heterogeneous but ordered content (settings, profiles, long forms, footers).
**Why:** Titles + separation let users scan straight to the relevant chunk (satisficing-friendly).
**How:** Strong typographic hierarchy for titles; group with whitespace (proximity) more than boxes; keep sections MECE.

### Module Tabs
**What:** Content modules stacked in the same space, one visible at a time, switched by tabs.
**Use when:** Sections of similar, parallel content that don't need simultaneous viewing; limited space.
**Why:** Saves space while showing all category labels at once (signposts of what's available).
**How:** Short, predictable labels; clear selected state; don't nest tabs; avoid if users must compare across tabs; keep tab count modest.

### Accordion
**What:** Vertically stacked collapsible sections; opening one can collapse others.
**Use when:** Long, sectioned content on narrow layouts (mobile settings, FAQs) where users need one section at a time.
**Why:** All section titles visible + only relevant content expanded = low scrolling and low clutter.
**How:** Entire header row is the toggle with a clear open/closed affordance; smooth Animated Transition; decide single-open vs. multi-open by task (comparison → multi-open).

### Collapsible Panels
**What:** Secondary/optional panels the user can open or close independently (sidebars, tool panels).
**Use when:** Useful-but-not-essential supporting content competing with a Center Stage.
**Why:** Users tune the workspace: novices keep helpers open, experts reclaim space.
**How:** Obvious open/close affordance; remember state per user; collapsed panels leave a discoverable handle/edge.

### Movable Panels
**What:** Panels/modules users can drag to rearrange, add, or remove (customizable dashboards, IDEs).
**Use when:** Diverse expert users with differing priorities using the screen frequently.
**Why:** Leverages Spatial Memory — users remember their own arrangement; ownership increases satisfaction.
**How:** Drag handles with drop-target feedback; snap to a grid; persist the arrangement; provide "reset to default".
