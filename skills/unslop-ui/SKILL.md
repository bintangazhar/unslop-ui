---
name: unslop-ui
description: >-
  Design, build, refactor, and review user-facing interfaces that feel deliberate
  and human-made instead of generic "AI slop." Use when generating or changing any
  UI: pages, layouts, components, forms, tables, settings, dashboards, navigation,
  modals, landing pages, empty or loading states, and interface copy. Also use when
  reviewing UI code, screenshots, or design quality, or when the user asks for
  cleaner, simpler, less cluttered, or more professional frontend work, even if they
  never mention slop.
license: MIT
---

# Unslop UI

AI-generated interfaces tend to fail in the same ways: too many containers, a badge on everything, colored accent bars, a paragraph under every field, and decoration standing in for decisions. Users read that as generic and untrustworthy.

The fix is subtraction plus proven patterns. Prefer restraint, clarity, and real-world conventions over decoration, extra text, and visual noise. When in doubt, delete.

## Scope

Apply this skill whenever you generate, edit, or review UI, including component code, page layouts, design-system work, and interface copy.

- The user's explicit requirements and the product's existing conventions win over these defaults. If they ask for accent bars or dense badges, follow the request.
- Do not remove information people need to complete a task, accessibility affordances, or required legal and security text just to make a screen look minimal.
- For purely backend or non-visual work, ignore this skill.

## Workflow

1. **Read the room.** Before writing UI, inspect existing tokens, primitives, type scale, spacing, colors, and interaction patterns. Match them. If there is no design system, use neutral surfaces, one accent color, a system sans-serif, and standard controls.
2. **Pick the pattern before styling.** Name the job (settings, CRUD list, detail view, auth, onboarding, and so on) and use its proven pattern. See [references/patterns.md](references/patterns.md). Do not invent a novel layout for a standard task.
3. **Build the shortest tree.** Start with the content and actions. Add a container only when it creates hierarchy or an interaction boundary. Reach for semantic HTML first: `button`, `a`, `table`, `dialog`, `label`.
4. **Write plain copy as you go.** Name controls for what they do and state problems in plain language. See [references/copy.md](references/copy.md).
5. **Delete, then look again.** Treat the first render as a draft. Go element by element and ask, "Does this need to exist?" Remove anything that does not help someone understand, decide, or act. Repeat until the screen feels sparse but clear. If an element exists mainly to look designed, delete it.
6. **Run the slop pass.** Use the checklist below, fix every failure, then verify the real states: loading, empty, error, long content, narrow viewport, keyboard, focus, and contrast.

## Default to quiet

Unless the brand or existing design calls for more:

- **Color:** Use neutral surfaces and text, with one accent for primary actions and selection. Reserve other colors for real status.
- **Type:** Use one family and a small set of sizes and weights. Build hierarchy with size, weight, and space, not color and decoration.
- **Depth:** Prefer spacing and subtle surface or border changes over shadows. Skip decorative gradients, glassmorphism, glow, and floating blobs.
- **Shape:** Keep a consistent radius scale. Do not mix pill, square, and heavily rounded containers without a reason.
- **Icons:** Use icons only when they improve recognition. Icon-only buttons need an accessible name and a tooltip.
- **Density:** Group related controls and separate groups with space. Avoid wrapping every section in another card.
- **Motion:** Keep it short and functional. Animate to explain a change, and respect `prefers-reduced-motion`.

## The ten rules

### 1. No colored left borders

Never add colored vertical accent bars or borders on the left side of cards, list items, form sections, callouts, or panels. It is one of the clearest AI tells.

Create emphasis with spacing, typography, or a subtle background difference instead. When something needs separation, use a full border or surface change. If a message needs urgency, use a short label or icon with readable text, not a colored rail.

### 2. Delete extra text

Remove every sentence that is not strictly necessary.

- No long helper paragraphs under every field.
- No explanations of what a visible control already says ("Clicking this button will...").
- No intro sentences that restate the heading.
- Labels and short placeholders are usually enough.

Keep text that prevents a mistake, states a consequence, gives a format constraint, or is legally required. If the user can understand the screen without a sentence, delete it. Do not hide nonessential text in tooltips instead.

### 3. Never nest modals

Never open a modal on top of another modal. When a second step or confirmation is needed, use one of these instead:

- Inline expansion inside the current view
- A single modal that swaps its content
- A separate page or route
- A drawer or bottom sheet, especially on mobile

Prefer inline or page UI first; a dialog is for a focused interruption. Give each dialog one job, one clear title, and an obvious way out (Escape, close button, and focus returning to the trigger).

### 4. Write plain copy

Use simple, direct language in the user's language. Buttons name their action ("Save changes", "Delete project"), not "Submit" when the result is known. Errors say what went wrong and what to do next, next to the problem.

Avoid marketing-speak, corporate fluff, and polite filler: "Would you like to...", "Please select...", "We're excited to...", "Oops! Something went wrong." Use sentence case, skip exclamation marks, and skip emoji in product UI unless the product already uses them. See [references/copy.md](references/copy.md) for replacements.

### 5. Critique it, then delete more

After generating a screen, inspect every element and ask whether it needs to exist. Delete what is not essential, then inspect the result again. One pass is not enough; slop hides in the things you added "just in case."

Empty space is better than clutter. Aim for sparse but clear, not sparse and cryptic.

### 6. Badges are for exceptions

Use badges, tags, and status pills only for rare or important states that change how someone reads or prioritizes an item: error, warning, overdue, new, beta.

Do not badge every item in a list. If most rows would carry a badge, the badge is no longer a signal; use grouping, sorting, or plain text instead. Most rows should have no badge. Keep badge tones few and consistent, and never rely on color alone.

### 7. No layout shift

Never let content jump when data loads, images appear, or text wraps.

- Reserve space with fixed dimensions, aspect ratios, and stable grid tracks.
- Make skeletons occupy the same footprint as the content they replace.
- Use tabular figures for numbers that change.
- Do not insert banners, alerts, or async controls above existing content without reserving room.

Measure the loading, empty, and populated states at the same viewport. If the primary action or first row moves when data arrives, fix the layout.

### 8. Make the full row clickable

In lists and tables, make the entire row or card the primary interactive target. Do not rely on a small "View", "Edit", or icon button on the right as the only way in.

Use a real link or button for the primary target, with a hover and focus state across the row. Keep secondary actions (menus, toggles, checkboxes) as separate controls with their own hit areas so they do not trigger navigation. Avoid attaching click handlers to plain `div` elements. The whole row should also work from the keyboard.

### 9. Study real apps

Before inventing a pattern, check how mature products solve the same problem: Linear, Notion, Stripe, Apple, Figma, GitHub, and Google Workspace are good references for settings, lists, editing, tables, command menus, and empty states.

Copy the interaction model, hierarchy, and restraint, not logos, assets, or proprietary visuals. Check the existing codebase first and consult [references/patterns.md](references/patterns.md). If you can browse, look at real examples; if you cannot, use an established pattern family rather than stalling. Do not invent a novel interaction when a familiar one works.

### 10. Use one skeleton

Use one coherent skeleton system across the product: same shapes, radius, colors, and motion.

- Reuse the existing skeleton primitive if one exists.
- A skeleton should mirror the layout it replaces.
- Do not give each screen its own placeholder style, gray, or animation.
- Do not mix shimmer, pulse, and spinners for the same kind of wait.

Match the loading treatment to the wait: skeletons for initial content, a spinner or inline pending state for an action, and no full-screen loader for a quick update. Respect `prefers-reduced-motion`.

## Slop pass checklist

Run this before finishing any UI work. A failed item means edit the code, not justify it.

- [ ] Colored left borders or accent rails? Remove them; use spacing, type, or a subtle surface change.
- [ ] Extra explanatory text? Delete it unless it prevents a mistake or is required.
- [ ] Nested modals? Flatten to inline, a same-modal swap, a drawer, or a page.
- [ ] Wordy, fluffy, or vague copy? Replace it with plain labels and specific messages.
- [ ] Anything else that does not need to exist? Delete it.
- [ ] Badges on ordinary items? Remove them; keep only exceptions.
- [ ] Layout shift on load, image, or text change? Reserve space.
- [ ] Only a tiny button or icon clickable in a row? Make the main row area one real link or button.
- [ ] Novel pattern where a proven one exists? Replace it.
- [ ] More than one skeleton or loading style for equivalent waits? Unify them.
- [ ] Keyboard, focus, labels, contrast, and reduced motion still work? Fix what does not.

## Review mode

When asked to review UI, inspect the rendered result when possible and the code. Report issues that affect the user or clearly break these rules; skip nitpicks that are only personal taste, and say so when something is a judgment call.

Order findings by severity. Cite the file and line, selector, or component, and give the concrete fix. Keep it short. If asked to fix, apply the changes and rerun the checklist.

```markdown
- **High** `src/components/MemberDialog.tsx:84` — "Remove" opens a second dialog. Swap the content inside the existing dialog and keep one title.
- **Medium** `src/pages/Invoices.tsx:41` — every row has a status pill. Show a pill only for "Overdue"; render "Paid" as plain text or omit it.
- **Low** `src/pages/Invoices.tsx:22` — helper sentence repeats the "Invoices" heading. Delete it.
```

When generating, do not print the checklist or a self-review essay unless asked. Deliver clean UI.

## References

- [references/patterns.md](references/patterns.md) — proven patterns by interface job
- [references/copy.md](references/copy.md) — plain-language replacements for common UI copy
- [references/examples.md](references/examples.md) — slop-to-clean code comparisons
