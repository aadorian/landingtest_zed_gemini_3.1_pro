# Ch. 10 — Getting Input from Users: Forms and Controls

## Core concepts: the basics of form design

- **Respect the user's time and attention:** every field has a cost. Ask only what you need, when you need it (Deferred Choices); pre-fill everything you can.
- **Clarity:** visible labels (placeholder-only labels disappear and fail); logical grouping (Titled Sections); one column beats multi-column for completion; mark the exceptional case (if most fields are required, mark optional ones).
- **Match the control to the data:** free text (unknown answers), dropdown/radio (small closed sets — radios show all options, dropdowns hide them), checkboxes (multi-select booleans), sliders (approximate ranges), date pickers, steppers.
- **Validate helpfully:** inline, near the field, at the right moment (typically on blur or submit, not on first keystroke); say what's wrong *and how to fix it*.
- **Keep momentum:** sensible tab order, appropriate mobile keyboards (email/number types), Enter submits, progress saved.
- **Form design keeps evolving:** conversational forms, single-field-per-screen flows on mobile, and autofill/identity APIs — the underlying patterns still apply.

## Patterns

### Forgiving Format
**What:** One flexible input that accepts many formats/expressions and interprets them (search "map pizza 22314"; dates as "tomorrow", "3/5", "March 5").
**Use when:** Users know what they want to say but shouldn't have to learn your format; reducing fields matters.
**Why:** Shifts the parsing burden from user to software; faster entry, fewer errors, fewer controls.
**How:** Parse multiple formats/units; echo back the interpretation for confirmation; fall back to a helpful error with examples when parsing fails.

### Structured Format
**What:** The input is broken into fields matching the data's structure (3 boxes for a phone number, 4 for a credit card... or one field that auto-formats).
**Use when:** The data has one well-known, rigid format and users benefit from being guided into it.
**Why:** The structure itself communicates the expected format and prevents whole classes of errors.
**How:** Segment the field or auto-insert separators while typing; auto-advance between segments (carefully — allow easy correction); never use it for formats that vary internationally unless handled.

### Fill-in-the-Blanks
**What:** Inputs embedded in a natural-language sentence: "Notify me [dropdown] days before [event]".
**Use when:** The meaning of raw fields would be ambiguous; the parameters read naturally as a sentence.
**Why:** The sentence context makes each input's meaning self-evident.
**How:** Keep the sentence short and grammatical for all possible values; inputs sized to content; mind localization (word order changes across languages).

### Input Hints
**What:** Brief explanatory text next to/below a field ("We'll never share your email"; "8+ characters").
**Use when:** A field needs clarification that a label alone can't give.
**Why:** Answers the user's question at the exact moment it arises, preventing errors instead of catching them.
**How:** Short, adjacent, visually subordinate to the label; always visible for critical requirements (don't hide rules users must satisfy); don't overuse.

### Input Prompt
**What:** Placeholder text inside the field prompting what to enter ("Search products...", "you@example.com").
**Use when:** A light nudge about content/format helps; the field's purpose benefits from an example.
**Why:** Zero-footprint guidance right where the eye goes.
**How:** Phrase as prompt or example; it must disappear on input; NEVER use it as the only label (it vanishes while typing and fails accessibility) — pair with a real label.

### Password Strength Meter
**What:** Live feedback on the strength of a password as it's typed.
**Use when:** Any account-creation or password-change form.
**Why:** Teaches and motivates secure choices at the moment of decision; reduces weak-password rejections after submit.
**How:** Instant rating (weak→strong) with color + text (not color alone); state the concrete unmet requirements; allow show-password toggle.

### Autocompletion
**What:** As the user types, suggest completions from history, known data, or popular queries.
**Use when:** Values are predictable, previously entered, or drawn from a large known set (addresses, tags, search, recipients).
**Why:** Massively reduces typing (crucial on mobile), prevents spelling errors, teaches valid values.
**How:** Suggest after 1–3 chars; keyboard-navigable list; highlight the matching substring; recent/frequent items first; user can always ignore suggestions and type freely.

### Drop-down Chooser
**What:** A compact control that opens a rich chooser panel: not just a plain list but a calendar, color picker, grid, or tree.
**Use when:** Choosing from a set that benefits from rich presentation, while conserving screen space.
**Why:** Combines the small footprint of a dropdown with the expressiveness of a full picker.
**How:** Closed state shows the current value (visually if applicable — color swatch, date); opens on click into the specialized chooser; selection closes and updates immediately.

### List Builder
**What:** Building a target list from a source set — dual panes (available ↔ chosen) or add/remove with search.
**Use when:** Users assemble a subset/sequence from many options (recipients, playlist, permissions, columns).
**Why:** Shows both what's available and what's chosen at once; makes membership editing explicit.
**How:** Source and destination visible together; add/remove affordances (buttons, drag, checkboxes); search/filter the source; allow reordering the target when order matters.

### Good Defaults and Smart Prefills
**What:** Fields arrive pre-filled with the most likely value: sensible defaults, remembered data, context (location, date), or derived values.
**Use when:** Any field with a predictable answer; returning users; repeated tasks.
**Why:** The cheapest field is the one users only confirm; huge completion-rate lever (and satisficing users keep defaults — choose them responsibly).
**How:** Default to the most common/safe choice; prefill from account/history/device context; never pre-check consent or upsell boxes deceptively; make changing a default effortless.

### Error Messages
**What:** Clear, specific, polite messages when validation fails — placed at the field, plus a summary if needed.
**Use when:** Every form. Errors are inevitable; recovery is the design.
**Why:** Bad errors ("Invalid input") strand users; good errors turn failure into a quick fix and preserve trust.
**How:**
- Say *what* is wrong, *where*, and *how to fix it* ("Card number must have 16 digits — you entered 15").
- Position at the offending field; color + icon + text (never color alone); move focus/scroll to the first error.
- Preserve everything the user typed. Never clear the form.
- Prevent > detect: use constraints, hints, forgiving formats, and defaults so errors can't happen.
- Tone: human, blame-free, no jargon or error codes as the headline.
