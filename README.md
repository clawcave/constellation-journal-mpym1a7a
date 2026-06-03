# Constellation Journal

A mood-and-habit journal that turns your daily check-ins into a growing star map: each day becomes a “star” colored by mood, sized by energy, and tagged with a short note. Browse by month in a calendar view or explore the constellation canvas where lines connect consecutive days and filters highlight patterns (e.g., all “anxious” days or days you completed a habit). Everything runs client-side with localStorage, using a clean component split between Check-in Form, Calendar, Constellation Canvas, Filters/Legend, and Insights (simple streaks and mood distribution).

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
