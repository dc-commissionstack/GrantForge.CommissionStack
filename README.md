# GrantForge AI

AI-powered platform that discovers and matches funding opportunities (grants, public
procurement, business incentives, startup support) to businesses, and assists with
application writing.

## Stack

TanStack Start (React 19 + Vite + Tailwind CSS v4), TypeScript, served on port 3000.
Postgres via `@neondatabase/serverless`.

## Layout

```
src/
  routes/
    __root.tsx      # HTML shell: <head>, fonts, global layout
    index.tsx       # landing page ("/")
  styles/app.css    # Tailwind entrypoint + base styles
  db.ts             # database client
vite.config.ts      # serves on 0.0.0.0:3000
```

Add a page by creating a file under `src/routes/` — `about.tsx` becomes `/about`.

## Scripts

| command | what it does |
| --- | --- |
| `bun install` | install dependencies |
| `bun run dev` | local dev server |
| `bun run build` | production build |
| `bun run publish` | publish the site (frees port 3000 itself) |

## Contributing

Work on a feature branch, open a pull request, and the team lead reviews and merges.
Pull the latest `main` before starting so you branch from up-to-date code.
See `/home/team/shared/WORKFLOW.md` for the full team workflow.
