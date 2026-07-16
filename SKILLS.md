---
name: designing-interfaces
description: UI/UX design pattern library based on "Designing Interfaces" (3rd Edition, Tidwell, Brewer & Valencia, O'Reilly 2020). Use this skill whenever the user is designing, building, reviewing, or auditing any user interface — web apps, mobile apps, dashboards, forms, landing pages, admin panels — even if they don't mention "patterns" or the book. Trigger it for questions about navigation, layout, information architecture, lists, forms, data visualization, mobile UI, visual style, design systems, or when choosing between UI alternatives (tabs vs. accordion, wizard vs. single form, pagination vs. infinite scroll, etc.). Also use it to justify design decisions with named, industry-standard patterns.
---

# Designing Interfaces — Pattern Library

A working skill distilled from *Designing Interfaces: Patterns for Effective Interaction Design* (3rd ed., 2020). It captures the book's ~130 named patterns and its core concepts, organized so you can (a) choose the right pattern for a design problem, (b) audit an existing UI against established best practices, and (c) explain *why* a pattern works using the book's vocabulary.

## How to use this skill

1. **Identify the design problem category** using the decision map below.
2. **Read the matching reference file** in `references/` — each contains the chapter's core concepts plus every pattern with *What / Use when / Why / How*.
3. **Name the patterns explicitly** in your output (e.g., "use *Escape Hatch* + *Breadcrumbs*"). Named patterns give the user shared vocabulary with their team and the literature.
4. **Cross-reference**: real screens combine patterns from several chapters (e.g., a mobile list screen = *Vertical Stack* + *Infinite List* + *Bottom Navigation* + *Cards*).

## Decision map — which reference to read

| The user's problem involves... | Read |
|---|---|
| Understanding users, behavior, research, cognitive patterns (habituation, satisficing, safe exploration...) | `references/01-designing-for-people.md` |
| App structure, IA, screen types, dashboards, wizards, settings, help, tags | `references/02-information-architecture.md` |
| Navigation, menus, wayfinding, sign-in, breadcrumbs, deep links, transitions | `references/03-navigation.md` |
| Page/screen layout, visual hierarchy, Gestalt, tabs, accordions, panels | `references/04-layout.md` |
| Color, typography, aesthetics, brand feel, accessibility, style ranges | `references/05-visual-style.md` |
| Mobile-specific design (touch, small screens, bottom nav, infinite lists) | `references/06-mobile.md` |
| Displaying lists/collections of items (grids, carousels, pagination, split views) | `references/07-lists.md` |
| Actions, buttons, commands, undo, loading states, menus, drag-and-drop | `references/08-actions.md` |
| Charts, graphs, tables, data exploration, filtering, dashboards with data | `references/09-complex-data.md` |
| Forms, inputs, validation, error messages, autocompletion, defaults | `references/10-forms.md` |
| Design systems, atomic design, component libraries, UI frameworks | `references/11-design-systems.md` |

## Core philosophy of the book (always apply)

- **Interactions are conversations.** An interface is a dialogue between the user and the system; design its tone, turn-taking, and error recovery like a conversation.
- **The interface is a means to the user's ends.** Always ask *why* — dig past the stated task to the actual goal, then solve the right problem before solving it right.
- **Patterns are not recipes.** They are named, recurring solutions with context ("use when") and rationale ("why"). Adapt them; never apply blindly.
- **Design for real behavior**, not idealized users: people satisfice, explore only when it feels safe, abandon midstream, defer choices, and build incrementally.
- **Content/structure first, presentation second.** Separate information architecture from visual skin; organize content MECE (mutually exclusive, collectively exhaustive).
- **Design a system of screen types**, each with one dominant job: **Overview** (show a list/grid), **Focus** (show one thing), **Make** (create a thing), **Do** (complete one task).

## Typical workflows

**Designing a new screen/flow:**
1. Classify the screen: Overview / Focus / Make / Do.
2. Pick a structural pattern (ch. 2), a navigation model (ch. 3), and a layout skeleton (ch. 4).
3. Fill in content patterns (lists ch. 7, data ch. 9, forms ch. 10) and action patterns (ch. 8).
4. Apply visual style (ch. 5) and, if mobile, mobile adaptations (ch. 6).

**Auditing an existing UI:**
1. Check behavioral support (ch. 1): is exploration safe? Is undo available? Are defaults smart?
2. Check navigation cost (ch. 3): signposts, wayfinding, distances, escape hatches.
3. Check visual hierarchy (chs. 4–5): importance = size, position, contrast; Gestalt grouping.
4. Check each form and error message against ch. 10 patterns.
5. Report findings as: violated/missing pattern → evidence → recommended pattern with rationale.

**Choosing between alternatives:** find both options in the relevant reference file and compare their "Use when" sections against the actual context (dataset size, user skill, frequency of use, screen size).
