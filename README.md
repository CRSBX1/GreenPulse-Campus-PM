# GreenPulse E-Waste Hub

Conceptual prototype for **GreenPulse Campus**, our APU Project Management (PRMGT) SDG campaign. A mobile-friendly website and mobile app that helps young people, especially APU students, learn how to dispose of e-waste properly. Supports SDG 12 (Target 12.5).

> This is a prototype. Rewards, kiosk deposits and any campus figures are **simulated**, and every simulated number must be labelled "Demo data" on the page.

## Team

| Person | GitHub | Role |
|---|---|---|
| Ivan | `ivanho-05` | Tech Solution Developer |
| Antoni | `CRSBX1` | Tech Solution Developer |

- Plan and progress: [ROADMAP.md](ROADMAP.md)
- Rules for AI coding tools: [AGENTS.md](AGENTS.md)

## Pages

| Page | Route | Owner |
|---|---|---|
| Home | `/` | Shared |
| Action Guide | `/guide` | Ivan |
| Drop-off Finder | `/dropoff` | Ivan |
| Self-Service Kiosk | `/kiosk` | Ivan |
| E-Waste Check (quiz) | `/quiz` | Antoni |
| GreenPoints Rewards | `/rewards` | Antoni |
| Stats Dashboard | `/stats` | Antoni |
| Feedback form | `/feedback` | Antoni |

## Who owns what

**Only change files in your own area.** If something in the other person's area needs changing, message them or open an issue.

| Area | Ivan | Antoni |
|---|---|---|
| Pages (`app/`) | `guide/` `dropoff/` `kiosk/` | `quiz/` `rewards/` `stats/` `feedback/` |
| Components (`components/`) | `guide/` `dropoff/` `kiosk/` | `quiz/` `rewards/` `stats/` `feedback/` |
| Content (`data/`) | `guide.yaml` `dropoff.yaml` `kiosk.yaml` | `quiz.yaml` `rewards.yaml` `stats.yaml` |
| Logic (`lib/`) | `yaml.ts` | `points.ts` |
| Mobile app & PWA | | `mobile/` `public/manifest.webmanifest` `public/icons/` |
| Docs (`docs/`) | `overview.md` `design-rationale.md` `impact-reflection.md` | `evidence.md` `campaign-integration.md` |
| Deployment | Vercel project and settings | |

### Shared files

Both of us must agree before any of these change:

- `app/layout.tsx`, `app/page.tsx`, `app/globals.css`, `components/shared/`
- `lib/qr-receipt.ts`
- `package.json`, `package-lock.json`, `next.config.*`, `tsconfig.json`
- `docs/expert-changes.md`, `docs/feedback-review.md` (both add entries, nobody rewrites the other's)
- `README.md`, `ROADMAP.md`, `AGENTS.md`, `CLAUDE.md`, `.github/`

Ivan creates the shared files during setup, **including a placeholder page and a nav link for every route**, so neither of us needs to touch them while building pages.

## Where the two halves meet

**Kiosk → GreenPoints (QR receipt).** The kiosk (Ivan) shows a QR code after a deposit, and GreenPoints (Antoni) scans it and adds the points. Both use `lib/qr-receipt.ts`, with this format:

```
GP|<device>|<points>|<code>        e.g.  GP|powerbank|30|a8f3k2
```

Don't change the format unless both agree.

**Feedback form → Google Sheet.** Ivan sets up the Google Sheet, and Antoni's form sends answers to it. The address goes in the `NEXT_PUBLIC_FEEDBACK_URL` environment variable (in `.env.local` and on Vercel), never in the code.

**Browser storage.** Keys start with `gp.<feature>.` (e.g. `gp.rewards.points`), so pages never overwrite each other's data.

## How we work

1. Pull `main` before you start.
2. Create a branch: `ivan/<task>` or `antoni/<task>` (e.g. `antoni/quiz-page`).
3. Commit only files in your own area.
4. Open a pull request. The other person reviews it before it's merged.
5. Adding a package? Say so in the PR. Pull `main` first, and don't both add packages at the same time, because it causes `package-lock.json` conflicts.

## Tech stack

Next.js (App Router) · YAML content files in `data/` · browser localStorage for simulated user data · Vercel hosting · PWA and mobile app wrapper.

Content is read from YAML **on the server side only**. To change content, edit the YAML and push; Vercel rebuilds the site automatically.

## Running it locally

Once the website base has been set up:

```bash
npm install
npm run dev        # http://localhost:3000
```

For the feedback form, create `.env.local` with `NEXT_PUBLIC_FEEDBACK_URL=...` (ask Ivan for the value).

## Using AI tools

Claude Code, opencode and similar tools read [AGENTS.md](AGENTS.md) (Claude Code through [CLAUDE.md](CLAUDE.md)), which tells them to stay inside your area.

This module is AI **Amber**: record every AI session in the group's AI Declaration & Usage Log.
