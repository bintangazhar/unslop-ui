# Proven UI patterns

Use these when the project has no established pattern of its own. If the existing product already solves the same job in a consistent way, match it. A familiar pattern executed cleanly beats a novel one.

## Contents

- [Settings and preferences](#settings-and-preferences)
- [Lists and tables](#lists-and-tables)
- [Create and edit](#create-and-edit)
- [Destructive actions](#destructive-actions)
- [Search and filters](#search-and-filters)
- [Empty states](#empty-states)
- [Loading states](#loading-states)
- [Errors and validation](#errors-and-validation)
- [Detail views](#detail-views)
- [Navigation](#navigation)
- [Dashboards](#dashboards)
- [Landing pages](#landing-pages)

## Settings and preferences

Use grouped rows. Each row has a label, an optional current value, and one control.

- Group by topic with a small heading above each group. Separate groups with space.
- Make the row or its main area the click target when it opens a subpage.
- Use a switch only when the change takes effect immediately. Use a checkbox or explicit save for settings in a form.
- Put the label and value on one line where possible: `Language — English`.
- Avoid: a card per setting, an icon tile per row, a colored left border, helper paragraphs, and "Active" badges on everything.

## Lists and tables

Lead with the item people recognize, then the few fields they scan for.

- Make the primary cell a link and let it fill the row area. Put an overflow menu or other secondary actions beside it as siblings, not inside the link.
- Show status as plain text when it is ordinary. Use a badge only for an exception (overdue, failed, new).
- Keep row height stable across loading, empty, and populated states. Use fixed columns or a consistent grid so scanning does not require re-reading headers.
- Use a table for comparison-heavy data on desktop. Collapse to a readable list of rows on narrow screens instead of forcing horizontal scroll for everything.
- Empty and error states live inside the list area and keep its height, so the page does not jump.
- Avoid: a grid of identical cards for dense data, an icon button as the only row action, and a badge on every record.

## Create and edit

Match the container to the size of the job.

- One or two fields: edit inline in place.
- Medium form (3–8 fields): side drawer or dedicated page.
- Long or multi-step form: its own page with clear sections and one primary action.
- Short, focused form invoked from a list: a single dialog is fine.

Validate next to the field, preserve what the user typed, and label the submit button with the result ("Create invoice", "Save changes"). Disable it only while submitting, not because the form is untouched, unless the product already does otherwise.

## Destructive actions

Prefer reversible actions with an undo path over confirmation dialogs.

- Low-impact delete: perform it, show a short "Deleted · Undo" message, and keep it keyboard accessible.
- Important or irreversible delete: one confirmation dialog that names the item and the consequence. Use a verb button ("Delete project") and a safe cancel ("Keep project").
- Typed confirmation is only for truly high-impact, unrecoverable actions.
- Never open a confirmation dialog on top of another dialog. Swap the content of the current dialog, confirm inline, or navigate to a confirmation page.
- Avoid: vague "Are you sure?", red for reassurance, and "Cancel" paired with "Submit".

## Search and filters

Put search and filters in one toolbar directly above the content they affect.

- Show search first, then at most a couple of filters people use often. Put the rest behind a "Filters" control.
- Render active filters as removable chips only when they are not already visible in the toolbar.
- Keep the result count in plain text: "24 invoices".
- Reflect state in the URL when people share or revisit results.
- Distinguish "no items yet" from "no matches for this search"; the second offers "Clear filters".
- Avoid: a card per filter, filter panels that push results far below the fold, and auto-apply that hides which filter caused zero results.

## Empty states

Say what is missing and offer the next step, once.

- First use: "No invoices yet" + "Create invoice". One short line of context is enough if it helps.
- No search results: "No invoices match these filters" + "Clear filters".
- Permission or error empty states: state the cause and who or what can fix it.
- Skip large illustrations, feature tours, and motivational copy unless the brand already uses them.

## Loading states

Match the treatment to the wait and keep the footprint identical to the final content.

- Initial page or list load: skeleton rows or blocks that mirror the final layout, using the product's single skeleton style.
- Button or form action: keep the button size, show a small spinner or pending label, and prevent double submit.
- Quick update or optimistic action: leave content in place; show a subtle pending or saved state.
- Background refresh: keep current data visible; a thin progress indicator or no indicator is usually enough.
- Do not flash a loader for very fast responses; a short delay before showing a skeleton avoids flicker.
- Avoid: full-page spinners inside a content panel, skeletons that are smaller or larger than the real content, and a new shimmer style per screen.

## Errors and validation

Put the message where the fix happens.

- Field error: short text below the field, linked with `aria-describedby`, and a visible non-color indicator.
- Form-level error: one summary above the actions when several fields fail, plus the field messages.
- Page or request failure: say what failed, whether data is safe, and the next action ("Couldn't load invoices. Retry").
- Use a toast for a failed background action only if it includes a retry or a clear place to look.
- Write errors without blame, jokes, or exclamation marks. Keep the user's input and do not clear the form.
- Avoid: "Invalid input", "Oops! Something went wrong", and relying on red borders alone.

## Detail views

Lead with the object's identity and the actions people came for.

- Top area: name or title, the few facts needed to identify it, and one primary action. Secondary actions live in an overflow menu.
- Put status next to the title only if it is an exception; otherwise plain metadata is enough.
- Use tabs only when there is enough content to earn them. Use sections with headings for shorter pages.
- Related lists follow the same row and badge rules as everywhere else.
- Avoid: hero banners, oversized stats that do not drive a decision, and separate cards for every field.

## Navigation

Use one primary navigation level and make the active location obvious.

- Top-level areas: sidebar or top bar, depending on the product's density.
- Within a page: tabs for sibling views, breadcrumbs for hierarchy, and a back link for linear flows.
- Highlight the active item with one clear treatment (weight plus a subtle surface, for example). Do not combine several.
- Keep labels short and nouns people recognize. Hide or disable destinations they cannot use, according to the product's existing convention.
- Avoid: nested card navigation, multiple highlighted items, and icons without labels for primary navigation.

## Dashboards

Show the numbers that drive a decision, then the detail behind them.

- Lead with a small set of metrics: label, value, and comparison or trend where it matters.
- Use plain number formatting and tabular figures so values align.
- Pair summary numbers with the list, chart, or table that explains them.
- Reserve chart heights and keep empty or loading states the same size.
- Avoid: decorative charts, gradient hero panels, and walls of equal-weight cards with no priority.

## Landing pages

Answer what it is, who it is for, and what to do next, in that order.

- Headline: a concrete claim about the product, not a slogan built from "unlock", "supercharge", or "effortless".
- Primary call to action repeated sparingly with the same label. One primary action per section.
- Show the product or a concrete outcome instead of abstract decoration.
- Use proof (numbers, customers, quoted outcomes) only when it is real and specific.
- Feature sections should describe what the user can do, not list adjectives.
- Avoid: gradient blobs, floating glass cards, badge clusters, three identical icon cards with filler copy, fake trust bars, and autoplaying carousels.
