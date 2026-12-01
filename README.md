# NUSublet

NUSublet helps Northeastern students fill the empty rooms in their lease when roommates leave for co-op or summer, matching them with verified students whose dates actually line up. Every building also gets an info page summarizing what students say about it, so seekers know what they're getting into before they move in.

Built by Oasis at Northeastern University, Fall 2026.

**Status:** in development


## Features

- **Open room listings:** neighborhood, open rooms, exact dates, rent per room, a "fill by" deadline, photos, and the roommates who are staying
- **Seeker posts:** the dates you need, why you're in Boston (co-op, summer classes, internship), budget, and preferred neighborhoods
- **Date-first matching:** only shows rooms whose dates overlap with yours, ranked by date fit, budget, neighborhood, and lifestyle
- **Building pages:** one page per building with walk time to campus, rent range, amenities, and a summary of what students say about it
- **Reports:** flag a listing that's out of date
- **Northeastern-only:** sign-in is restricted to `@northeastern.edu` emails

## Tech stack

| Part | Tools |
| --- | --- |
| Frontend | React, TypeScript, Vite |
| Backend | Supabase (PostgreSQL, Auth, Storage) |
| Building research | Python, Arctic Shift Reddit archive API |

## Repo layout

```
oasis-fall-26/      React app
scraping/           Python scripts for building research
ComparisonPlan.md   plan for the comparison feature
```

## Running it locally

You'll need Node.js 18+ and access to the team's Supabase project.

```bash
git clone https://github.com/Oasis-NEU/f26-group-1.git
cd f26-group-1/oasis-fall-26
npm install
```

Create a file called `.env.local` in `oasis-fall-26/` with the project's keys (ask a teammate):

```
VITE_SUPABASE_URL=your-project-url
VITE_SUPABASE_PUBLISHABLE_KEY=your-publishable-key
```

Then start the dev server:

```bash
npm run dev
```

The app runs at http://localhost:5173.

Never commit `.env.local`. It's listed in `.gitignore`.

## Team

- [Kai Hong](https://github.com/kai-h1)
- [Leonard Yu](https://github.com/leonardyu20)
- [Vennela Mandava](https://github.com/VennelaMandava)