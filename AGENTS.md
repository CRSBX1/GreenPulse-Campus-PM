# Rules for AI coding agents

This repo is shared by two developers, and each one owns part of it. These rules apply to every AI tool used here (Claude Code, opencode, Copilot, Cursor and others). Follow them before every task.

## 1. Find out who you are working for

Run `git config user.name`:

- `Ivan Ho` → you are working for **Ivan** (GitHub `ivanho-05`)
- `Antoni Lawrence` → you are working for **Antoni** (GitHub `CRSBX1`)

If it shows anything else, ask the user who they are before changing any file.

## 2. Stay inside that person's area

The ownership tables in [README.md](README.md#who-owns-what) are the source of truth. Only create, edit, move or delete files inside the current owner's area.

- **Never edit the other owner's files**, not even for a small fix. Stop and tell the user what would need to change and why, so they can ask the other owner.
- **Shared files** (listed in the README): don't change them unless the user confirms the other owner has agreed. Suggest the change instead.
- New files go in the current owner's folders. If a new file doesn't clearly belong there, ask.
- If the task can't be done without touching the other owner's area, say so and stop. Don't work around it.

## 3. Contracts between the two halves

- **QR receipt**: the format is `GP|<device>|<points>|<code>`, defined in `lib/qr-receipt.ts`. Never change it unless both owners have agreed.
- **Feedback form**: it sends to the URL in `NEXT_PUBLIC_FEEDBACK_URL`. Never hard-code that URL.
- **Browser storage**: keys start with `gp.<feature>.`. Only read or write keys that belong to the current owner's features.

## 4. Git

- Work on a branch named `ivan/<task>` or `antoni/<task>`. Never commit or push to `main`.
- Never merge pull requests, force-push or rewrite history.
- Don't add, remove or upgrade packages without the user's OK, and list any new package in the pull request description.
- Never commit `.env` files, keys or tokens.

## 5. Project conventions

- Next.js App Router. Page content lives in YAML files in `data/`. Read it on the server side only, through `lib/yaml.ts`.
- Simulated data (points, deposits, campus figures) must be labelled "Demo data" in the UI.
- In [ROADMAP.md](ROADMAP.md), only tick tasks that belong to the current owner.
