# TrueCraft

A premium client portal for custom home builders and their clients.

This is the **demo MVP** — the foundation for the product described in `builder-portal-spec.md`. It ships with seeded data for one demonstration project (the Henderson Residence) so you can walk into a builder's office with a working app.

---

## Quick start (5 minutes)

### Prerequisites

- **Node.js 18.17+** (check with `node -v` — if you don't have it, install via [nvm](https://github.com/nvm-sh/nvm) or [nodejs.org](https://nodejs.org/))
- **VS Code** (recommended)
- A modern browser (Chrome, Safari, Edge, Firefox)

### Run it

```bash
# from the project root
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

You'll land on the demo selector. Click **"View as homeowner"** to see the screen that sells the product.

> First-load tip: Next.js compiles routes lazily, so the *very first* navigation to a page may take 2–4 seconds. Subsequent loads are fast. Always pre-load every screen once before a builder demo.

---

## What's in the demo

### Routes

| Path | What it is |
|---|---|
| `/` | Demo selector (homeowner view / builder view) |
| `/project/henderson-residence` | **The money screen** — the page you'll demo |
| `/project/henderson-residence/updates` | Full update feed with photo lightbox |
| `/project/henderson-residence/timeline` | Visual milestone timeline |
| `/project/henderson-residence/selections` | Pending and decided client selections |
| `/project/henderson-residence/documents` | Plans, contracts, change orders |
| `/dashboard` | Builder-side project dashboard |

### Seeded demo data

- **Builder:** Goffin Heritage Homes (one of the four builders you've met with — change this if you'd rather demo with a fictional brand or another builder's name)
- **Project:** The Henderson Residence — a $1.485M custom home at 1247 Mountain View Drive, Twin Falls, ID
- **9 milestones** spanning site prep through final walkthrough
- **8 progress updates** with realistic photos sourced from Unsplash
- **4 selections** in various states (pending, decided, ordered)

All seeded data lives in `lib/data/`. Edit those files to change project name, photos, milestones, etc.

---

## Demoing this to a builder

The 15-minute demo flow (also in `builder-portal-spec.md`):

1. **Open as homeowner first.** Click "View as homeowner" — never start with the builder dashboard. Builders project themselves into their clients' shoes the moment they see this view.
2. **Walk through the project home.** Hero, progress, action items, latest update. Let them feel the polish.
3. **Click into Updates.** Open a photo to show the lightbox.
4. **Show the Timeline.** "She always knows where the build is."
5. **Show Selections.** "Mrs. Henderson needs to pick her kitchen pulls. Here's how it looks to her."
6. **Switch to builder view.** Show the dashboard. "From your end, here's what you see across all your projects."
7. **The pitch.** "I'm offering this to two builders in the Magic Valley as launch partners. $X/month, locked in for 12 months. Want in?"

### Pre-demo checklist

- [ ] Run `npm run build && npm start` once before the meeting (production build is faster than dev)
- [ ] Pre-load every page so they're cached
- [ ] Test on the device you'll demo on, in the lighting you'll demo in
- [ ] Have a screen recording of the demo as a backup in case wifi fails
- [ ] If demoing to a specific builder, swap `demoBuilder.name` in `lib/data/projects.ts` to their company name

---

## Architecture

### Tech stack

- **Next.js 14** (App Router) with TypeScript
- **Tailwind CSS** for styling, with a custom design system in `app/globals.css`
- **Fraunces** (display serif) + **DM Sans** (body sans) — premium architectural type pairing
- **lucide-react** for icons
- **date-fns** for date formatting

The data layer (`lib/data/`) is structured as **async functions returning Promises**, mirroring the shape of real database calls. When you migrate to Supabase, you'll replace function bodies — not function signatures — so the rest of the app keeps working.

### Folder structure

```
truecraft/
├── app/
│   ├── (client)/                    # Homeowner-facing routes
│   │   └── project/[slug]/
│   │       ├── layout.tsx           # Per-project nav
│   │       ├── page.tsx             # The money screen
│   │       ├── updates/
│   │       ├── timeline/
│   │       ├── selections/
│   │       └── documents/
│   ├── (builder)/                   # Builder-facing routes
│   │   ├── layout.tsx
│   │   └── dashboard/
│   ├── globals.css                  # Design tokens
│   ├── layout.tsx                   # Root layout (fonts)
│   └── page.tsx                     # Demo selector
├── components/
│   ├── ui/                          # Button, Card, Badge primitives
│   ├── client/                      # Homeowner-facing components
│   ├── builder/                     # Builder-facing components (room to grow)
│   └── shared/                      # Used by both sides
├── lib/
│   ├── data/                        # Mock data & accessor functions
│   ├── types/                       # TypeScript domain types
│   └── utils.ts                     # Helpers (cn, formatCurrency, etc.)
└── public/                          # Static assets
```

### Design system

Defined in `app/globals.css` and `tailwind.config.ts`. CSS custom properties give you one place to rebrand:

```css
--background: 48 25% 97%;     /* warm off-white */
--surface:    0 0% 100%;
--foreground: 30 10% 12%;     /* deep ink */
--accent:     160 36% 27%;    /* deep forest green */
```

Use HSL channel values (no comma, no `hsl()` wrapper) so Tailwind's opacity modifiers work: `bg-accent/10`.

---

## Where to extend next

This is a demo. The full 6-week build plan in `builder-portal-spec.md` covers:

- **Authentication** — replace the demo selector with real auth (Supabase Auth recommended)
- **Database** — migrate `lib/data/*.ts` to real Supabase queries with RLS policies
- **File uploads** — wire photo uploads on the builder side (Supabase Storage)
- **Builder write flows** — currently the builder dashboard is read-only; add CRUD for projects, milestones, selections, updates
- **Email notifications** — Resend integration for new-update / selection-pending alerts
- **Multi-builder support** — the data model already supports it; just add tenant context

When you're ready to add Supabase:

1. Create a Supabase project at [supabase.com](https://supabase.com)
2. Copy credentials into `.env.local` (see `.env.local.example`)
3. Run the SQL migrations (write these against the schema in `lib/types/index.ts`)
4. Set up RLS policies on every table
5. Replace function bodies in `lib/data/*.ts` with Supabase queries
6. Add an `<AuthProvider>` and protected route middleware

---

## Common tasks

### Change the builder name on the demo
Edit `lib/data/projects.ts` → `demoBuilder.name`.

### Change the project, address, or build value
Edit `lib/data/projects.ts` → `demoProject`.

### Add or change a milestone
Edit `lib/data/milestones.ts`.

### Replace a photo
Edit the URL in `lib/data/updates.ts`. Any URL on `images.unsplash.com` works without config changes. To use other domains, add them to `next.config.mjs` → `images.remotePatterns`.

### Change the accent color
Edit `--accent` in `app/globals.css`. Use [HSL Picker](https://hslpicker.com/) and copy the channel values without commas.

### Type-check the project
```bash
npm run type-check
```

### Lint
```bash
npm run lint
```

---

## VS Code setup

Recommended extensions:

- **ES7+ React/Redux/React-Native snippets**
- **Tailwind CSS IntelliSense** (autocomplete + previews)
- **TypeScript Vue Plugin (Volar)** *(optional)*
- **Error Lens** (inline error display)
- **Prettier** (formatting)

For Tailwind autocomplete to work in `cn()` calls, add to `.vscode/settings.json`:

```json
{
  "tailwindCSS.experimental.classRegex": [
    ["cn\\(([^)]*)\\)", "[\"'`]([^\"'`]*).*?[\"'`]"]
  ]
}
```

---

## License

Private project. All rights reserved.

---

*Built to win the first three pilot customers. Everything else follows from there.*
