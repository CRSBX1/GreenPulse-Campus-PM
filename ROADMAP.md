# Roadmap

Tick **only your own** tasks. Weeks follow the assignment brief, so update them if our schedule changes.

Owners: **Ivan** (`ivanho-05`) · **Antoni** (`CRSBX1`). Which files each person owns is in [README.md](README.md#who-owns-what).

## Phase 1: Setup (Week 6)

Ivan's setup must be merged before page work starts.

- [ ] **Antoni**: Prototype designs (UI mockups) for all pages
- [ ] **Ivan**: Website base: Next.js project, shared layout and nav, placeholder page for every route
  - Tip: `create-next-app` may refuse to run in a folder that already has files. If so, create the app in a temporary folder and copy it in, keeping `README.md`, `ROADMAP.md`, `AGENTS.md`, `CLAUDE.md`, `.gitignore` and `.github/`.
- [ ] **Ivan**: YAML loader (`lib/yaml.ts`) and QR receipt format (`lib/qr-receipt.ts`)
- [ ] **Ivan**: Deploy to Vercel and share the live URL

## Phase 2: Build pages (Weeks 6–7)

- [ ] **Ivan**: Action Guide (`/guide`): repair, sell, donate or recycle advice, and a data-wipe checklist per device
- [ ] **Ivan**: Drop-off Finder (`/dropoff`): map of drop-off points near campus, filtered by device type
- [ ] **Ivan**: Self-Service Kiosk (`/kiosk`): tablet drop-off flow that ends with a QR receipt
- [ ] **Antoni**: E-Waste Check (`/quiz`): quiz that explains each answer and gives points
- [ ] **Antoni**: GreenPoints Rewards (`/rewards`): points from the quiz and scanned kiosk receipts, badges
- [ ] **Antoni**: Stats Dashboard (`/stats`): global and Malaysian e-waste statistics
- [ ] **Antoni**: Mobile app: installable PWA and app wrapper

## Phase 3: Expert feedback and documentation (Weeks 7–8)

Submission of the tech solution and its documentation is in **Week 8**.

- [ ] **Both**: Apply expert interview feedback to own pages, and log each change in `docs/expert-changes.md`
- [ ] **Ivan**: Docs: solution overview, design rationale, impact and reflection
- [ ] **Antoni**: Docs: solution evidence (screenshots, recordings, live URL), campaign integration

## Phase 4: Campaign launch (Week 9)

- [ ] **Ivan**: Google Sheet for user feedback; give Antoni the address
- [ ] **Antoni**: Feedback form (`/feedback`) connected to the Google Sheet
- [ ] **Ivan**: Instagram Linktree and QR codes for posts
- [ ] **Antoni**: Release the mobile app

## Phase 5: User feedback and improvements (Weeks 10–12)

- [ ] **Both**: Review user feedback and list enhancements in `docs/feedback-review.md`
- [ ] **Both**: Apply enhancements to own pages (by Week 12)

## Phase 6: Wrap-up (Week 13)

- [ ] **Both**: Update own doc sections for the final report
