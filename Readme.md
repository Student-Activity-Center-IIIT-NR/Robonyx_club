# Robonyx — IIIT NR Robotics & Electronics Club Website

Welcome! This repository contains the official website for Robonyx — the Robotics & Electronics club of IIIT Nagpur (IIIT NR). The site is built with Next.js and is intended to showcase club activities, projects, resources, events, and team members.

## What you'll find here
- A responsive Next.js (App Router) website under `app/`.
- Reusable UI components in `components/` (hero, team, projects, resources, etc.).
- Static assets (images, logos, video) inside the `public/` folder.
- Utility code in `lib/` and small UI primitives in `components/ui/`.

## Tech stack
- Next.js (React)
- Tailwind CSS
- Framer Motion (animations)
- lucide-react (icons)
- Docker + docker-compose (development container)

## Quick start (local)
1. Install dependencies:

```bash
npm install
```

2. Run the dev server:

```bash
npm run dev
```

3. Open http://localhost:3000 in your browser.

Notes:
- The main pages live in `app/` (e.g. `app/page.tsx`).
- Edit components in `components/` and the site will hot-reload during development.

## Running with Docker (recommended for consistent dev env)
This project includes a `Dockerfile` and `docker-compose.yml` for local development. To build and run the dev container:

```bash
# build and start in detached mode
docker compose up --build -d

# view logs (optional)
docker compose logs -f

# stop
docker compose down
```

If you make edits to static assets in `public/` (images, etc.) and changes don't appear, remove the Next.js cache and restart the container:

```bash
rm -rf .next
docker compose down
docker compose up --build -d
```

## Adding or updating team members
- Edit `components/team-section.tsx` — the `teamMembers` array defines `name`, `role`, `specialization`, `image` (path from `/public`), and social links.
- Place portrait images in `public/` and reference them with a leading slash (for example `/Athar.jpg`). Filenames are case-sensitive on Linux.
- After changing images, you may need to restart the dev server when running inside Docker so the `.next` cache picks up the new file.

## Project structure (high level)
```
app/                 # Next.js App Router pages and layout
components/          # UI components used across the site
  ui/                # small reusable primitives (button, input, card...)
lib/                 # utilities
public/              # static images and assets
Dockerfile
docker-compose.yml
package.json
```

## Contributing
Bug fixes, content updates, and improvements are welcome.

Suggested workflow:
1. Fork the repo and create a feature branch.
2. Run and test locally or in Docker.
3. Open a pull request with a clear description of your change.

Please include any notes about adding images (they must go in `public/`) or changes to `components/team-section.tsx` when updating the team page.

## Troubleshooting
- Missing images: ensure the filename in the `teamMembers` array exactly matches the filename in `public/` (case-sensitive on Linux). If using Docker, clear `.next` and restart the dev server.
- Port conflicts: dev server uses port `3000` by default. If that port is busy, stop the other process or change configuration.

## Contact
For site content, access, or design changes, contact the club maintainers or open an issue in this repository.

---

If you'd like, I can also:
- Add a small script to verify that every image referenced in `components/` exists in `public/`.
- Add a short developer guide for contributors.
