# Plain UI copy

Interface copy should help someone decide or act, then get out of the way. Write in the product's language and tone; these defaults are for products without a defined voice.

## Defaults

- Use sentence case for labels, buttons, headings, and messages.
- Name the action or the object: "Save changes", "Create project", "Billing history".
- Write from the user's side of the screen. Say "You" only when it helps; skip "we" unless a person is actually speaking for the team.
- Cut qualifiers and filler: "please", "just", "simply", "kindly", "in order to", "make sure to".
- Do not use exclamation marks, emoji, jokes, or fake enthusiasm in product UI unless the brand consistently does.
- Avoid marketing verbs unless they are literal: unlock, supercharge, elevate, empower, seamless, effortless, revolutionary, next-level, game-changing.
- Match the existing product's capitalization and terminology. Do not rename a core concept in one screen.

## Replacements

| Instead of | Write |
| --- | --- |
| Would you like to continue? | Continue |
| Please select a file to upload. | Choose file |
| Click here to view your invoice. | View invoice |
| Submit | Save changes / Create account / Send invite |
| Get started | Create account / Start free trial / Add project |
| Successfully saved! | Saved |
| Oops! Something went wrong. | Couldn't save changes. Check your connection and try again. |
| Invalid input. | Enter a date in DD/MM/YYYY format. |
| Are you sure you want to delete this? | Delete project? / This removes the project and its 12 files. It can't be undone. |
| No data found. | No invoices yet. / No invoices match these filters. |
| Loading... | Skeleton, or "Loading invoices" for assistive tech |
| Clicking this button will connect your Slack workspace. | (Delete it. The button label says enough.) |
| We're excited to announce a new way to manage your team. | Team roles are now available. |

## Buttons and actions

- Use verb + object when the result matters: "Delete project", not "Yes"; "Keep project", not "Cancel".
- Do not label two buttons "Cancel" and "Submit" when the choices are clearer as "Keep project" and "Delete project".
- A button that opens something uses a noun: "Invite member", "Billing settings". A button that does something uses a verb: "Send invite", "Save changes".
- Do not use "Learn more" for every link. Name the destination when it matters: "Read the security guide".
- While an action runs, keep the size stable: "Saving..." or a spinner with an accessible label. Do not change the label to a joke or a different action.

## Errors

An error has three parts at most: what happened, why (if useful), and what to do next.

- Name the field or object: "Email is already in use. Sign in instead."
- Say what is recoverable: "Couldn't load invoices. Retry".
- Keep the user's input. Never ask them to re-enter a whole form because one field failed.
- Do not blame the user ("You entered invalid data") or use vague apologies ("Oops", "Whoops").
- Validation messages state the requirement: "Password needs at least 12 characters", not "Password is invalid".
- Error codes belong after the human message, in secondary text, for support.

## Empty states

- First use: "No projects yet" + "New project". Add one short sentence only if it explains what the object is for.
- No results: "No invoices match these filters" + "Clear filters".
- Error or permission: "You don't have access to this workspace. Ask an admin to invite you."
- Skip lines that only restate the heading or try to be cute: "It's lonely in here!", "Nothing to see here".

## Destructive confirmations

Name the item, state the consequence, and label both choices with outcomes.

```text
Delete "Q4 Launch"?
This removes the project and its 12 files for everyone. This can't be undone.

[Keep project] [Delete project]
```

If there is no meaningful consequence beyond the obvious, you probably do not need a confirmation at all. Prefer undo.

## Headings and helper text

- A heading should not need a sentence underneath that repeats it. "Billing" is enough; skip "Manage your billing settings here."
- Helper text earns its place by preventing a mistake: format requirements, what a setting affects, when a change takes effect.
- Put helper text below the field and keep it to one line. Do not use it for reassurance or marketing.
- Prefer placeholders that show an example ("name@company.com") over placeholders that repeat the label ("Enter your email").
- Do not use placeholders as labels; they disappear when typing.

## Quick copy pass

- Read every label without its surrounding screen. Does it still say what it does?
- Search the copy for "please", "just", "simply", "oops", "click here", "successfully", and "would you like".
- Check every button: could two buttons in the same view be confused?
- Check every error: does it say what to do next?
- Delete the first or last sentence of each helper paragraph and see if anything is lost.
