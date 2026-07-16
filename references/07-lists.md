# Ch. 7 — Lists of Things

## Core concepts

- **Use cases for lists:** before choosing a pattern, define what the list must support — getting an overview, browsing item by item, finding a specific item, sorting/filtering, comparing, acting on items (single or bulk), re-ordering.
- **Back to IA:** the list design depends on the data — how many items? flat or hierarchical? ordered how? rich media or text? how much detail per item is needed at a glance vs. on selection?
- **What are you trying to show?** Balance three competing needs: overview of the whole set, detail of individual items, and screen economy. Every list pattern is a different trade-off among these.

## Patterns

### Two-Panel Selector (Split View)
**What:** List in one panel, details of the selected item in an adjacent panel — both visible at once (email clients).
**Use when:** Users move rapidly through items, and there's horizontal space (desktop, tablet landscape).
**Why:** No navigation cost per item: selection updates detail instantly; context (the list) never disappears.
**How:** List on the left with clear selection highlight; detail dominates the right; keyboard up/down navigation; preserve selection state.

### One-Window Drilldown
**What:** List and detail share one window: tapping an item replaces the list with the detail; Back returns.
**Use when:** Small screens (mobile) or simple linear browsing.
**Why:** Each level gets the full screen — necessary on mobile.
**How:** Obvious Back with preserved list scroll position; consider Pyramid (prev/next on detail) to avoid pogo-sticking; Animated Transition to maintain orientation.

### List Inlay
**What:** Item details expand in place inside the list, pushing other rows down (expandable rows).
**Use when:** Details are compact; users want to inspect several items while keeping list context.
**Why:** Detail-in-context without leaving the list or losing position; supports comparison of a few open items.
**How:** Clear expand/collapse affordance per row; Animated Transition on expansion; decide single-open vs. multi-open; not for very rich detail (use drilldown or Two-Panel).

### Cards
**What:** Each item as a card: bounded block with image, title, key data, and actions.
**Use when:** Visually rich, heterogeneous items; responsive layouts; touch interfaces.
**Why:** Cards are self-contained, scannable chunks that reflow across screen sizes.
**How:** Consistent internal template; image dominant if imagery matters; entire card clickable; restrained action set; grid or single-column layout by width.

### Thumbnail Grid
**What:** Uniform grid of thumbnails, primarily image-driven, minimal text.
**Use when:** Items are visually distinguishable (photos, videos, products, covers).
**Why:** Humans scan images far faster than text; high item density with good recognizability.
**How:** Uniform thumbnail size/crop; text metadata minimal (below or on hover); responsive column count; lazy-load images.

### Carousel
**What:** A horizontally scrollable strip of items, some visible, more off-screen (media rows à la Netflix).
**Use when:** Visually attractive items in a browsable sequence; multiple categories stacked as rows; limited vertical space.
**Why:** Compact horizontal browsing that showcases imagery and invites exploration.
**How:** Partially visible next item as scroll affordance; arrows on desktop, swipe on touch; don't hide critical content beyond the fold of a carousel; keep motion user-initiated (avoid auto-rotate).

### Pagination
**What:** Long lists split into discrete pages with numbered navigation.
**Use when:** Users need to know where they are, return to positions, jump around, or reach the end (search results, tables, admin lists).
**Why:** Bounded, addressable chunks: predictable load, citable positions, reachable footer.
**How:** Page numbers with prev/next; show total count/pages; keep page size sensible (and possibly user-selectable); preserve page in URL (Deep Links).

### Jump to Item
**What:** Typing or selecting directly jumps the list to the matching item (type-ahead in a long list/dropdown).
**Use when:** Users know what they're looking for in a long, sorted list.
**Why:** Searching by recall beats scrolling by far when the target is known.
**How:** Focus the list, type — jump to first match; combine with search-within-list; keep the list sorted predictably.

### Alpha/Numeric Scroller
**What:** An index (A–Z or ranges) alongside the list to leap to a section (contacts apps).
**Use when:** Long, alphabetically/numerically sorted lists on touch screens.
**Why:** Direct access to any section without typing; leverages the known sort order.
**How:** Compact index at the edge; tap/drag to jump; section headers in the list confirm arrival.

### New-Item Row
**What:** Creating a new item happens directly in the list — an empty row / "add" row at the edge of the list.
**Use when:** Lightweight item creation in editable lists/tables (to-dos, spreadsheet rows, tag lists).
**Why:** Creation in context, no modal or page switch; supports Incremental Construction.
**How:** Persistent "+ Add" row or button at top/bottom; inline editing starts immediately; Enter commits and offers the next new row; Esc cancels cleanly.
