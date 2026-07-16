# Ch. 3 — Getting Around: Navigation, Signposts, and Wayfinding

## Core concepts

- **Signposts:** persistent cues telling users where they are (titles, logos, selected-state in menus, breadcrumbs, URLs).
- **Wayfinding:** how people figure out where to go — good signposts + predictable structure + visible paths.
- **Navigation types:**
  - **Global** — always available, to the app's main sections
  - **Utility** — secondary tools (account, help, settings, sign-in)
  - **Associative & inline** — links within content: Related Content, Tags, Social links
- **Design considerations:** separate navigation design from visual design; minimize **cognitive load**; keep **distances short** (fewest steps between commonly-linked points; no pogo-sticking).
- **Navigational models:** Hub and Spoke (mobile home screens), Fully Connected (small sites, everything links everything), Multilevel/Tree (most large sites), Step by Step (wizards, checkout), Pyramid (hub + sequential siblings), Flat (few peer screens, e.g., utility apps).

## Patterns

### Clear Entry Points
**What:** A small number of obvious, task-oriented starting points on the landing screen.
**Use when:** First-time or infrequent users; the app has a few main things people come to do.
**Why:** Reduces satisficing errors and decision paralysis; users self-select the right path immediately.
**How:** Few prominent, verb-labeled doors ("Send money", "Track a package"); descriptive, non-clever wording; visually dominant.

### Menu Page
**What:** A page that is purely a menu of links — no content of its own.
**Use when:** A hub whose only job is routing (site sections, category pages), especially on mobile.
**Why:** Concentrates choice into one scannable decision screen.
**How:** Organized, well-labeled link groups with optional short descriptions/thumbnails; strong visual hierarchy; no distracting content.

### Pyramid
**What:** A hub list plus next/previous links connecting sibling items sequentially.
**Use when:** Sequences users may consume in order or à la carte (photo sets, articles in a series, products).
**Why:** Cuts navigation cost: no return-to-list needed between items (avoids pogo-sticking).
**How:** Item pages get Back-to-list plus Prev/Next; keep list position on return.

### Modal Panel
**What:** A panel/dialog that blocks the rest of the UI until the user responds.
**Use when:** The app truly can't proceed without input, or focus must be total (confirmation of destructive action, required choice).
**Why:** Eliminates all other navigation choices; the one reliable way to get an answer.
**How:** Use sparingly; short and focused; obvious close/cancel; don't stack modals; never for non-essential content.

### Deep Links
**What:** URLs/links that capture a specific state deep inside the app (item, view, filters, position).
**Use when:** Users want to bookmark, share, or return to specific content/state.
**Why:** Content becomes addressable, shareable, and search-indexable; supports collaboration.
**How:** Encode meaningful state in the URL; restore the full view from it; keep links stable over time.

### Escape Hatch
**What:** A clearly labeled way out of any screen to a known safe place (usually Home).
**Use when:** Every screen — especially deep, modal, or error states users may land on from search/links.
**Why:** Supports Safe Exploration; users stuck without exits abandon or feel lost.
**How:** Logo-to-home convention, visible Home/Cancel, functioning Back; never trap users in a flow without a way out (limited exception: mid-transaction steps, which still need Cancel).

### Fat Menus
**What:** Large drop-down/fly-out menus showing an entire section's contents at once (mega menus).
**Use when:** Rich site with many well-organized subpages; users benefit from seeing everything.
**Why:** Exposes breadth in one interaction; shortens distances; aids discovery.
**How:** Group with Titled Sections in columns; keep scannable typography; make it keyboard/touch accessible; don't exceed viewport.

### Sitemap Footer
**What:** A page footer containing a compact sitemap of major sections and utility links.
**Use when:** Content-rich sites; complements (never replaces) header navigation.
**Why:** A safety net at the natural end of reading; boosts discovery and SEO; a conventional home for utility links.
**How:** Well-organized columns of key links (not every page); include contact/legal/social; consistent across the site.

### Sign-In Tools
**What:** The conventional top-right cluster: sign in/out, account, cart, notifications, avatar.
**Use when:** Any product with user accounts.
**Why:** Users have learned exactly where to look for these; deviating costs findability.
**How:** Top-right placement; show signed-in state (avatar/name); menu with account actions; keep it consistent on every screen.

### Progress Indicator
**What:** Shows position within a sequence of steps (step 2 of 4).
**Use when:** Any Step-by-Step navigation: wizards, checkout, onboarding.
**Why:** Answers "how much is left?", reducing abandonment and anxiety.
**How:** Show all steps with labels, mark current/completed; allow backward jumps to completed steps when safe.

### Breadcrumbs
**What:** A horizontal trail showing the item's position in the hierarchy (Home > Section > Page).
**Use when:** Deep hierarchies, especially when users land mid-tree from search or Deep Links.
**Why:** Signpost + shortcut in one line: shows where you are and offers one-click ascent.
**How:** Each ancestor is a link; current page last, unlinked; reflect the structural hierarchy (or filter path in faceted UIs); keep it compact.

### Annotated Scroll Bar
**What:** A scroll bar (or scroll track overlay) enriched with markers/indicators of what's where in the document.
**Use when:** Long documents/lists where users seek specific regions (search hits, errors, changes, sections).
**Why:** Turns the scrollbar into a map — supports wayfinding within a single long page.
**How:** Marks for search results, edits, headings; tooltip previews on hover/drag; clickable markers jump to position.

### Animated Transition
**What:** Smooth animation between navigational states (panel slides, zooms, expansions).
**Use when:** State changes could disorient — moving within a spatial structure, expanding detail, reordering.
**Why:** Preserves the user's sense of place and object continuity; explains what changed and where things went.
**How:** Fast (~200–300 ms), consistent direction semantics (forward slides left, back slides right), respect reduced-motion settings, never block interaction.
