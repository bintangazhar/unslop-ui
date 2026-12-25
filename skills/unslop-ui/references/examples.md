# Slop to clean: code comparisons

These examples use React and Tailwind for concreteness. Keep the structure and apply the same decisions with the project's own primitives, tokens, and styling system.

## Example 1: An integration row

### Before

```jsx
<div className="flex items-start justify-between rounded-xl border border-slate-200 border-l-4 border-l-indigo-500 bg-white p-6 shadow-lg">
  <div className="flex gap-4">
    <div className="flex size-10 items-center justify-center rounded-lg bg-indigo-100 text-indigo-600">
      <SlackIcon />
    </div>
    <div>
      <div className="flex items-center gap-2">
        <h3 className="font-semibold text-slate-900">Slack</h3>
        <span className="rounded-full bg-indigo-50 px-2 py-0.5 text-xs font-medium text-indigo-700">
          Connected
        </span>
        <span className="rounded-full bg-emerald-50 px-2 py-0.5 text-xs font-medium text-emerald-700">
          Active
        </span>
      </div>
      <p className="mt-2 max-w-md text-sm text-slate-500">
        Clicking the button below will take you to Slack settings where you can manage this connection.
      </p>
    </div>
  </div>
  <button className="rounded-lg border border-slate-200 px-3 py-1.5 text-sm font-medium">
    View
  </button>
</div>
```

### After

```jsx
{/* One row inside a bordered list. Only an exception like "Action needed" would get a badge. */}
<li className="flex items-center border-b border-slate-200 last:border-b-0">
  <a
    href="/integrations/slack"
    className="flex min-w-0 flex-1 items-center gap-4 px-4 py-3 hover:bg-slate-50 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-[-2px] focus-visible:outline-slate-900"
  >
    <span className="min-w-0 flex-1">
      <span className="block truncate font-medium text-slate-900">Slack</span>
      <span className="block truncate text-sm text-slate-500">
        Connected · Acme workspace
      </span>
    </span>
  </a>
  <button
    type="button"
    aria-label="Slack actions"
    className="mr-2 rounded-md p-2 text-slate-500 hover:bg-slate-100 hover:text-slate-900 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-slate-900"
  >
    <MoreHorizontal aria-hidden="true" className="size-5" />
  </button>
</li>
```

What changed:

- Removed the colored left border, card wrapper, shadow, icon tile, two status pills, and helper paragraph.
- "Connected" is ordinary information, so it is plain text. Exceptional states such as "Error" or "Action needed" are the only ones that deserve a badge.
- The main row area is one link, with a visible hover and keyboard focus state. The overflow menu is a sibling control, so opening it does not navigate.
- Metadata truncates on one line instead of wrapping and changing the row height.

## Example 2: Removing a member without nested modals

### Before

```jsx
function MemberDialog({ open, onClose, member, onRemove }) {
  const [confirming, setConfirming] = useState(false);

  return (
    <>
      <Dialog open={open} onClose={onClose}>
        <h2>Edit member</h2>
        <MemberForm member={member} />
        <button type="button" onClick={() => setConfirming(true)}>
          Remove from workspace
        </button>
      </Dialog>

      <Dialog open={confirming} onClose={() => setConfirming(false)}>
        <h2>Are you sure?</h2>
        <p>This action cannot be undone.</p>
        <button type="button" onClick={() => setConfirming(false)}>
          Cancel
        </button>
        <button type="button" onClick={onRemove}>
          Yes
        </button>
      </Dialog>
    </>
  );
}
```

### After

```jsx
function MemberDialog({ open, onClose, member, onRemove }) {
  const [step, setStep] = useState("edit");

  function close() {
    setStep("edit");
    onClose();
  }

  return (
    <Dialog open={open} onClose={close} labelledBy="member-dialog-title">
      {step === "edit" ? (
        <>
          <h2 id="member-dialog-title">Edit member</h2>
          <MemberForm member={member} />
          <button type="button" onClick={() => setStep("remove")}>
            Remove from workspace
          </button>
        </>
      ) : (
        <>
          <h2 id="member-dialog-title">Remove Maya from Acme?</h2>
          <p>She loses access immediately. This can't be undone.</p>
          <button type="button" onClick={close}>
            Keep member
          </button>
          <button type="button" onClick={onRemove}>
            Remove member
          </button>
        </>
      )}
    </Dialog>
  );
}
```

What changed:

- There is always at most one dialog. The confirmation replaces the edit step inside it, and closing resets the step.
- The confirmation names the person and workspace, states the consequence, and labels both buttons with outcomes.
- `<Dialog>` stands in for the project's dialog primitive, which should handle focus trapping, Escape, and focus return. For many destructive actions, an undo message is better than a dialog at all.

## Example 3: Loading a list without a jump

### Before

```jsx
{loading ? (
  <div className="flex justify-center py-16">
    <Spinner />
  </div>
) : (
  <InvoiceList invoices={invoices} />
)}
```

### After

```jsx
function InvoiceListSkeleton() {
  return (
    <ul className="divide-y divide-slate-200 rounded-lg border border-slate-200">
      {Array.from({ length: 6 }, (_, index) => (
        <li key={index} className="flex h-14 items-center gap-4 px-4">
          <Skeleton className="h-4 w-40" />
          <Skeleton className="ml-auto h-4 w-16" />
        </li>
      ))}
    </ul>
  );
}

{loading ? <InvoiceListSkeleton /> : <InvoiceList invoices={invoices} />}
```

What changed:

- The skeleton uses the same bordered list, row height, and column positions as the loaded list, so the page does not jump when invoices arrive.
- It reuses the product's `Skeleton` primitive, which owns the single placeholder style and motion. There is no per-screen shimmer or pulse.
- For a fast response, delay the skeleton briefly instead of flashing it. For an action inside the list, keep the rows in place and show the pending state on that action.
