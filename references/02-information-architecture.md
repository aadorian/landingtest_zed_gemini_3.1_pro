# Ch. 2 — Organizing the Content: Information Architecture & Application Structure

## Core concepts

- **IA = organizing information + designing a system of screen types.** Structure the content, then decide what kinds of screens present it.
- **Separate information from presentation:** the same content model can feed many layouts/devices.
- **MECE:** categories should be Mutually Exclusive, Collectively Exhaustive.
- **Ways to organize content:** Alphabetical, Number, Time, Location, Hierarchy, Category/Facet (pick the scheme matching how users think about the domain).
- **Task/workflow-dominant apps:** make frequent items visible; "chunk up" jobs into a sequence of steps.
- **Multi-channel reality:** design for multiple screen sizes from the start; **cards** are a flexible cross-channel display unit.
- **Screen-type system** (from Theresa Neil's framework): every major screen primarily does one of:
  - **Overview** — show a list/grid of things or options
  - **Focus** — show one single thing (article, map, video)
  - **Make** — provide tools to create a thing
  - **Do** — facilitate a single task (sign-up, checkout, upload)

## Patterns

### Feature, Search, and Browse
**What:** Home/landing structure with three elements: a featured item, a search box, and browsable categories.
**Use when:** Content or product site with many items and heterogeneous visitor intent.
**Why:** Covers all three finding strategies — known-item search, exploratory browsing, and serendipity.
**How:** Prominent search; clear category navigation; a rotating or curated featured area above the fold.

### Mobile Direct Access
**What:** Mobile entry that takes users straight to the content/task they most likely want (often via device capabilities like location).
**Use when:** Mobile users have one dominant, immediate goal (e.g., check-in, nearest store, current status).
**Why:** Mobile sessions are short; every navigation step loses users.
**How:** Detect context (location, time, account state) and open on the most probable screen; keep everything else one tap away.

### Streams and Feeds
**What:** Reverse-chronological stream of items/updates (news feed, activity stream, inbox).
**Use when:** Content updates frequently and recency drives interest.
**Why:** Matches microbreak behavior; always something new; infinite depth without navigation.
**How:** Newest first; each entry shows source, time, snippet, actions; combine with Infinite List; allow filtering by source/type.

### Media Browser
**What:** Standard structure for browsing media collections: grid of thumbnails → item view with next/prev → slideshow/player.
**Use when:** Photos, videos, or documents that users recognize visually.
**Why:** Users have learned this idiom everywhere (photo apps, YouTube); zero learning cost.
**How:** Thumbnail Grid overview, single-item Focus view with metadata and actions, easy sequential navigation, back to grid.

### Dashboard
**What:** Single dense screen showing key data from multiple sources at a glance.
**Use when:** Users need to monitor status/KPIs regularly and act on anomalies.
**Why:** Aggregation eliminates hunting; glanceability supports frequent quick checks.
**How:** Choose the few metrics that matter; use appropriate small visualizations (sparklines, gauges, lists); update automatically; let users drill down; avoid clutter — the dashboard is Overview, drill-down is Focus.

### Canvas Plus Palette
**What:** A large editing canvas plus a palette of tools/objects to place on it.
**Use when:** Building "Make" screens — visual editors, design tools, form builders.
**Why:** Iconic, universally learned model (from paint programs onward) for creation by direct manipulation.
**How:** Palette of draggable/selectable tools at the side; canvas dominates; properties panel for the selected object; support undo aggressively.

### Wizard
**What:** A task split into a prescribed sequence of small steps presented one at a time.
**Use when:** Infrequent, unfamiliar, or long tasks with dependencies between decisions (setup, checkout, tax filing) — for users who don't need control over the order.
**Why:** Reduces cognitive load by chunking; the system handles ordering and branching.
**How:** Show progress (Progress Indicator); short steps with one topic each; allow back navigation without data loss; summarize before commit; experts may need a bypass.

### Settings Editor
**What:** A dedicated, well-organized place to view and change application/user settings.
**Use when:** Any app with user-modifiable preferences, account data, or configuration.
**Why:** Users must trust they can find, change, and verify settings; it's a "Do" screen used rarely but critically.
**How:** Group settings into clear categories (tabs/sections); show current values; apply changes immediately or with an obvious Save; use Good Defaults so most users never come here.

### Alternative Views
**What:** Let users switch how the same content is displayed (list/grid/map/calendar; density; sort).
**Use when:** No single presentation serves all users or tasks.
**Why:** Different tasks need different projections of the same data; control increases satisfaction.
**How:** View-toggle control near the content; remember the choice; keep state (selection, position) across switches when possible.

### Many Workspaces
**What:** Multiple parallel workspaces/windows/tabs the user can create and switch among.
**Use when:** Users compare things, multitask, or work in several contexts (browsers, IDEs, editors).
**Why:** Supports Changes in Midstream and comparison tasks without losing state.
**How:** Tabs or window management; preserve each workspace's state; allow naming/reordering; restore sessions.

### Help Systems
**What:** Layered help: from inline hints to full documentation and support.
**Use when:** Always — but scale the depth to the app's complexity.
**Why:** Different users need different help depths at different moments; one manual doesn't fit all.
**How:** Layer it: input hints/tooltips → onboarding tours → contextual help panels → searchable docs → community/support. Put help where the confusion happens, not in a separate silo.

### Tags
**What:** Free-form or curated labels users attach to items for organization and retrieval.
**Use when:** Items belong to multiple categories at once; a rigid hierarchy fails.
**Why:** Cross-cutting, personal organization; supports both browsing (tag lists/clouds) and filtering.
**How:** Easy tag entry with Autocompletion; show existing tags to encourage reuse; make tags clickable to find related items.
