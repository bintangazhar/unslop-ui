# Unslop UI

An agent skill that stops coding agents from shipping generic "AI slop" interfaces.

AI-generated UI tends to add more than it removes: colored accent bars, a paragraph under every field, a badge on every row, nested modals, and a different loading skeleton on every screen. Unslop UI gives coding agents a subtraction-first workflow and ten concrete rules to check before calling UI work finished.

Works with any coding agent that supports Agent Skills, including Claude Code, Codex, Antigravity, OpenCode, Cursor, Gemini CLI, GitHub Copilot, Windsurf, Cline, and others.

## Install

Using the [skills](https://skills.sh) CLI:

```bash
npx skills add bintangazhar/unslop-ui
```

Install globally for all projects:

```bash
npx skills add bintangazhar/unslop-ui --global
```

Install for specific agents:

```bash
npx skills add bintangazhar/unslop-ui --agent claude-code codex antigravity opencode cursor
```

Install for every supported agent without prompts:

```bash
npx skills add bintangazhar/unslop-ui --all
```

Or copy `skills/unslop-ui/` into the skills directory your agent reads. For Claude Code, that is `~/.claude/skills/unslop-ui/`.

## Use it

Once installed, the skill triggers on UI work: designing, building, editing, or reviewing screens and components. You can also invoke it by name or point it at a task:

```text
Build a settings page for connected apps. Keep it simple.
```

```text
Review src/components/BillingTable.tsx for AI slop and fix it.
```

```text
Rewrite the empty states and error messages in this onboarding flow.
```

It applies when an agent is about to generate frontend code, when copy is being written for a screen, and when existing UI is being reviewed or refactored. It does not interfere with backend-only work.

## What it fixes

| # | Rule | What good looks like |
| --- | --- | --- |
| 1 | No colored left borders | Use spacing, hierarchy, or a subtle surface change instead of accent rails. |
| 2 | Delete extra text | Labels and short placeholders; no paragraphs explaining visible controls. |
| 3 | Never nest modals | Inline expansion, a same-modal step, a drawer, or a separate page. |
| 4 | Write plain copy | Specific labels and errors that say what happened and what to do next. |
| 5 | Critique it, then delete more | Go element by element until the screen is sparse but clear. |
| 6 | Badges are for exceptions | Most rows are plain text; pills mark only states like overdue or failed. |
| 7 | No layout shift | Reserved space, matching skeletons, and stable rows across all states. |
| 8 | Make the full row clickable | The main row area is a real link or button; secondary actions stay separate. |
| 9 | Study real apps | Use proven patterns from mature products before inventing a new one. |
| 10 | Use one skeleton | One shared placeholder style and motion across the whole product. |

## What is inside

```text
skills/unslop-ui/
├── SKILL.md
└── references/
    ├── patterns.md   # proven patterns for settings, lists, forms, modals, empty and loading states, and more
    ├── copy.md       # plain-language replacements for common UI copy
    └── examples.md   # slop-to-clean code comparisons
```

`SKILL.md` stays short enough to load on every UI task. The reference files add detail only when the agent needs it, so the skill does not spend context on patterns for a table when it is writing a login form.

The skill is deliberately not a blanket ban on decoration. Explicit user requests and the product's existing design system take priority, and no rule is allowed to remove information people need or accessibility affordances.

## Contributing

Issues and pull requests are welcome. If you propose a rule or pattern:

- Describe the user-facing problem it solves, not just the style preference.
- Include a short before/after example when you can.
- Keep `SKILL.md` lean. Put lengthier guidance in `references/` and link it from `SKILL.md`.
- Do not add framework-specific instructions unless they apply broadly; examples can use React and Tailwind, but the rules should stay portable.

## License

[MIT](LICENSE) © Bintang Azhar
