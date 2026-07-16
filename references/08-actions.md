# Ch. 8 — Doing Things: Actions and Commands

## Core concepts

- **Action vocabularies:** touch gestures (tap, swipe, pinch, rotate, shake), buttons, menu bars, pop-up/context menus, drop-down menus, toolbars, links, action panels, hover tools, keyboard (shortcuts, tab order), drag-and-drop, typed commands. Choose based on frequency, discoverability needs, and user expertise.
- **Single vs. double click:** single-click/tap selects or activates; double-click conventions are desktop-only and hidden — never make double-click the only path.
- **Affordance:** elements must *look* actionable — buttons look pressable, links look clickable, handles look draggable. Flat styles must compensate with convention and placement.
- **Direct manipulation:** acting on the object itself (drag to move, handles to resize) beats indirect commands when the object is visible — but always provide discoverable alternatives.
- **Discoverability spectrum:** buttons/toolbars (most visible) → menus → context menus/hover tools → gestures/shortcuts/typed commands (invisible, expert-only). Every invisible action needs a visible equivalent.

## Patterns

### Button Groups
**What:** Related actions clustered as a group of similar buttons, aligned and consistently styled.
**Use when:** 2–8 related actions of similar importance (form actions, toolbar clusters).
**Why:** Proximity + similarity communicate relatedness; consistent placement builds habit.
**How:** Group by function with spacing between groups; consistent size/style within a group; order predictably (primary action position per platform convention); separate destructive actions.

### Hover or Pop-Up Tools
**What:** Item-level actions appear only on hover (desktop) or via a revealed affordance (touch), keeping lists clean.
**Use when:** Lists/grids where each item has several actions that would clutter if always visible.
**Why:** Clean overview + actions exactly where and when needed.
**How:** Reveal on hover/focus (desktop); on touch use an explicit "…" menu or swipe-to-reveal; keyboard-accessible; never make hover the only path to a critical action.

### Action Panel
**What:** A persistent, visible panel of actions (instead of hiding them in menus), often reflecting the current selection.
**Use when:** Actions are central to the app and users shouldn't hunt for them (document management, admin tools); users may not know menu conventions.
**Why:** Maximum discoverability — everything possible is visible; can be contextual to selection.
**How:** Panel adjacent to content; group and label actions clearly (verbs); update contents based on selection (or use Smart Menu Items behavior); allow collapse for experts.

### Prominent "Done" Button (or Assumed Next Step)
**What:** The primary/finishing action is visually dominant — bigger, filled, high-contrast, at the flow's natural end point.
**Use when:** Every transactional flow or form: Save, Send, Buy, Continue.
**Why:** Users finish a task and look for the way to commit; the eye must land on it without searching.
**How:** One primary button per view; strongest visual weight; end of visual flow (bottom-right/bottom on mobile); secondary actions visibly subordinate (ghost/link style); label with the specific verb ("Place order", not "OK").

### Smart Menu Items
**What:** Menu items whose labels update to describe exactly what they'll do ("Undo Typing", "Delete 3 items").
**Use when:** Generic commands acting on varying targets or states.
**Why:** Specific labels prevent errors and teach state ("what will Undo undo?").
**How:** Dynamically insert target/count into the label; disable (don't hide) when inapplicable, showing why when possible.

### Preview
**What:** Show users what the result of an action will be before they commit (print preview, filter previews, formatted output).
**Use when:** Costly, slow, or hard-to-reverse operations whose outcome isn't obvious.
**Why:** Prevents errors before they happen; builds confidence to proceed; reduces trial-and-error cycles.
**How:** Faithful, fast preview near the controls; live-update as parameters change; clear separation of preview vs. applied state.

### Spinners and Loading Indicators
**What:** Feedback that an operation is in progress: spinner (indeterminate), progress bar (determinate), skeleton screens.
**Use when:** Any operation the user perceives as a wait (~>1s).
**Why:** Silent waits read as frozen/broken; feedback maintains trust and patience.
**How:** <1s: nothing or subtle; 1–10s: spinner/skeleton; >10s or measurable: progress bar with % or time estimate, plus what's happening; always pair long operations with Cancelability.

### Cancelability
**What:** Users can stop an in-progress operation without harm.
**Use when:** Long operations, network requests, wizards, uploads — anything users may regret or need to abort.
**Why:** Core of Safe Exploration: knowing you can stop makes starting safe; misfires happen.
**How:** Visible Cancel/Stop next to the progress indicator; cancel restores prior state cleanly; for slow-to-abort operations, acknowledge the request immediately.

### Multilevel Undo
**What:** Undo a sequence of recent actions, step by step; usually with Redo.
**Use when:** Any content-creation or editing environment; ideally any app with destructive actions.
**Why:** The single strongest enabler of Safe Exploration and error recovery; replaces confirmation-dialog fatigue.
**How:** Maintain an action stack (define undoable units at meaningful granularity); Ctrl/Cmd+Z convention; Smart Menu Items to say what will be undone; make save/send-type actions clearly non-undoable or confirm them.

### Command History
**What:** A visible, persistent record of the user's past actions/commands (shell history, edit logs, activity trails).
**Use when:** Expert tools with many repeated or auditable operations.
**Why:** Supports recall ("what did I do?"), repetition (re-run), and accountability (audit).
**How:** Chronological list with timestamps and parameters; re-execute from history; searchable; feed it into Macros.

### Macros
**What:** Users record or compose sequences of actions into a single reusable command.
**Use when:** Users perform long, repetitive operation sequences (Streamlined Repetition at scale).
**Why:** Turns tedious repetition into one action; users automate without programming.
**How:** Record-and-replay from user actions or build from Command History; name and save macros; allow parameterization ("apply to all selected"); make them editable.
