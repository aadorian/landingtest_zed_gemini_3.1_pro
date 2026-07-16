# Ch. 6 — Mobile Interfaces

## Core concepts: mobile constraints & opportunities

- **Tiny screens:** ruthless prioritization — strip to the essential; one main thing per screen.
- **Variable widths:** design fluid/responsive layouts, not fixed pixel canvases.
- **Touch screens:** fingers are imprecise (targets ≥ ~44×44 pt / ~9mm), no hover state exists, gestures need affordances or convention.
- **Typing is painful:** minimize text entry — pickers, defaults, autocomplete, saved data, sensors instead of typing.
- **Challenging environments:** glare, motion, one-handed use, interruptions — high contrast, big targets, resumable state.
- **Location awareness:** GPS enables context defaults ("near me", auto-fill location).
- **Limited attention / social context:** design for glances and microbreaks; instantly resumable.
- **Approach:** design mobile first or at least mobile-seriously; ask what the *mobile use case* really is (often a subset of desktop, plus location/camera capabilities desktop lacks).

## Patterns

### Vertical Stack
**What:** Content in a single scrolling column; everything stacks vertically.
**Use when:** Default for most mobile screens, especially content pages and forms.
**Why:** Fits any width; scrolling vertically is the cheapest, most habitual mobile gesture.
**How:** Order by importance top-down; full-width elements; avoid horizontal scrolling within the stack; keep line lengths readable.

### Filmstrip
**What:** Side-swipeable full-width panels/pages at the same hierarchy level (e.g., weather app cities).
**Use when:** A few peer content screens the user flips among.
**Why:** Swiping is fast and pleasant; each page gets the full screen.
**How:** Page-position dots; swipe affordance (peek of next page helps); keep the set small; don't mix with conflicting horizontal gestures.

### Touch Tools
**What:** Controls that appear on touch/tap and fade away, keeping the screen clean (video player controls).
**Use when:** Immersive content (video, maps, reading) where chrome distracts.
**Why:** Maximizes content space while keeping tools one tap away.
**How:** Tap anywhere reveals tools; auto-hide after inactivity; large touch targets; subtle hint on first use.

### Bottom Navigation
**What:** Primary navigation as a persistent bar at the bottom of the screen.
**Use when:** 3–5 top-level destinations in a mobile app.
**Why:** Bottom of screen is the thumb zone — reachable one-handed; standard iOS/Android convention.
**How:** Icons + short labels; clear selected state; keep destinations stable; don't hide it during core browsing (may hide on scroll-down for immersion).

### Collections and Cards
**What:** Content items presented as cards — self-contained blocks with image, title, metadata, actions — in lists or grids.
**Use when:** Feeds and collections of heterogeneous items that must work across screen sizes.
**Why:** Cards chunk information cleanly, are touch-friendly, and reflow responsively.
**How:** Consistent internal card layout; whole card tappable; restrained per-card actions; combine with Infinite List or grids.

### Infinite List
**What:** List that loads more items automatically as the user scrolls near the end.
**Use when:** Long/unbounded streams where users browse rather than seek a specific position (feeds, search results on mobile).
**Why:** Removes pagination friction; matches the endless-browse behavior of feeds.
**How:** Load ahead of the scroll edge; show a Loading Indicator at the bottom; preserve scroll position on back-navigation; avoid when users must reach a footer or cite item positions.

### Generous Borders
**What:** Large margins, padding, and whitespace around touch targets and content.
**Use when:** Any touch UI, especially with dense actionable elements.
**Why:** Prevents mis-taps, improves scannability and perceived quality.
**How:** Minimum touch target sizes with spacing between them; don't fear scrolling — space beats cramming.

### Loading or Progress Indicators
**What:** Feedback while mobile content loads: spinners, progress bars, skeleton screens.
**Use when:** Any wait, which on mobile networks is frequent.
**Why:** Unacknowledged waits read as broken; perceived speed matters as much as real speed.
**How:** Instant feedback on tap; skeleton screens for content areas; progress bars for long/determinate waits; show cached content immediately while refreshing.

### Richly Connected Apps
**What:** Apps that interconnect with the device and other apps: deep links in/out, share sheets, camera, contacts, maps, sensors.
**Use when:** Whenever your task touches capabilities other apps/OS features do better.
**Why:** The mobile OS is an ecosystem; leveraging it removes typing and duplicate functionality.
**How:** Register/handle deep links; implement share targets; use native pickers (camera, contacts); return users gracefully to where they came from.

### Make It Mobile (Streamlined branded mobile experience)
**What:** The deliberate strategy of adapting a service to mobile — responsive site, dedicated app, or both — rethought for mobile use cases rather than shrunken desktop.
**Use when:** Bringing any existing product to mobile.
**Why:** Mobile users differ in goals, context, and patience; direct ports fail.
**How:** Identify the mobile-priority tasks; cut or bury the rest; exploit device capabilities (location, camera, notifications); test on real devices/networks.
