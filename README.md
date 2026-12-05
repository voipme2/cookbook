# The Trusted Palate

A self-hosted cookbook for saving, organizing and cooking from your recipes. It is a single
[Remix](https://remix.run/) app (built with Vite) backed by PostgreSQL through
[Drizzle ORM](https://orm.drizzle.team/), and it runs in production as one Docker container
next to a Postgres container.

## Features

- **Recipes**: create, edit, view and delete recipes, with ingredients, steps, times and a photo.
- **Import from a URL**: paste a recipe page's link and the scraper fills in the recipe for you.
- **Groups**: collect recipes into groups (a week's meal plan, a holiday menu) and manage them together.
- **Shopping lists**: build a combined shopping list for one recipe or a whole group.
- **Search**: find recipes by name, description, ingredients or steps.
- **Cook mode and printing**: a distraction-free view for the kitchen and print-friendly pages for recipes and shopping lists.
- **Image uploads**: recipe photos are stored on a Docker volume.
- **Light and dark themes**.

Recipe IDs are slugs made from the recipe name, so "Alabama White Sauce" lives at
`/recipes/alabama-white-sauce`.

## Tech stack

| Layer | What it uses |
| --- | --- |
| App | Remix 2 on Vite, React 18, TypeScript |
| Styling | Tailwind CSS, lucide-react icons |
| Data | PostgreSQL 15, Drizzle ORM (`pg` driver) |
| Tests | Vitest |
| Runtime | Node 18 (Alpine) in Docker, served by `remix-serve` |

## Project layout

```
app/
  routes/        Remix routes (pages, plus api.* resource routes for search, scraping and uploads)
  components/    Shared React components
  lib/           Database client and schema, queries, scraper, ingredient parser, shopping list logic
scripts/         One-off maintenance scripts (migrations, recipe import and clean-up)
public/          Static files; uploaded images go to public/images
init.sql         Creates the tables the first time the Postgres container starts
backup/          Database backup scripts
```

The database schema lives in `app/lib/db.schema.ts` (tables `recipes`, `recipe_groups` and
`recipe_group_members`). Each recipe is stored as a JSONB document keyed by its slug.

## Local development

You need Node 18 or newer and Docker.

1. Create a `.env` file in the project root (or run `./setup-env.sh`, or `setup-env.ps1` on Windows):

   ```env
   PGUSER=cookbook
   PGHOST=localhost
   PGPASSWORD=cookbook123
   PGDATABASE=cookbook
   PGPORT=5432
   NODE_ENV=development
   ```

2. Start a development Postgres on port 5432:

   ```bash
   docker compose -f docker-compose.dev.yml up -d
   ```

3. Install dependencies and start the Vite dev server:

   ```bash
   npm install
   npm run dev
   ```

   The app is at http://localhost:5173.

4. Optionally load recipes from the backup in `backups/`:

   ```bash
   npm run import-recipes
   ```

See [DEV_SETUP.md](DEV_SETUP.md) for more detail and troubleshooting.

### Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Build the app into `build/` |
| `npm start` | Serve the production build with `remix-serve` |
| `npm test` | Run the Vitest suite |
| `npm run lint` / `npm run lint:fix` | Lint with ESLint |
| `npm run type-check` | Type-check with `tsc` |
| `npm run db:migrate` | Apply Drizzle migrations from `./drizzle` |
| `npm run import-recipes` | Import recipes from the JSON backup |

## Deployment

Production runs from `docker-compose.yml`:

- **app** (`cookbook`): the Remix server on port 3000 inside the container, published on host port **8000**.
  It runs as the non-root `nodejs` user (uid 1001) and starts through `entrypoint.sh`, which runs
  migrations and then `npm start`.
- **db** (`cookbook-db`): Postgres 15, which runs `init.sql` on first start.
- Volumes: `cookbook_db_data` for the database and `cookbook_images` for uploaded photos
  (mounted at `/app/public/images`).

To build and run it on the server:

```bash
docker compose build
docker compose up -d
```

The app is then at `http://<server>:8000`. `nginx/default.conf` and `ssl/` hold an optional
reverse proxy setup with HTTPS.

### Updating a running server

Two scripts swap in a new image without touching the database. Both take an image tag (default
`latest`) and read `IMAGE_NAME` (default `cookbook`), and both write a `docker-compose.override.yml`
that pins the app to that image.

- **`./deploy.sh [tag]`**: the safer option. It pulls the image, starts a trial container on port
  8001, waits for it to pass its health check, and only then restarts the real container on the new
  image. If the trial fails it is removed and the old version keeps running. Expect a few seconds of
  downtime at the switch. `HEALTH_CHECK_TIMEOUT` (default 60s) and `HEALTH_CHECK_INTERVAL`
  (default 5s) tune the wait.
- **`./deploy-simple.sh [tag]`**: pulls the image and restarts the container on it, with no trial run.

```bash
IMAGE_NAME=ghcr.io/voipme2/cookbook ./deploy.sh 1.4.0
```

See [DEPLOYMENT.md](DEPLOYMENT.md) for a comparison of the two and manual steps.

## CI/CD

GitHub Actions (`.github/workflows/ci-cd.yml`) installs, builds and tests every push and pull
request. When you push a tag, it also builds a `linux/arm/v7` image and pushes it to
`ghcr.io/voipme2/cookbook`, tagged with the git tag and its semver forms.

## Backups

`backup/backup.sh` dumps the database and uploads it to S3 only when the data has changed.
Its settings are in `backup/backup_config.sh`.

## License

MIT
