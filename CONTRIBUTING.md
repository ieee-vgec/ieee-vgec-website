# Contributing

## Branches

- `main`: stable, deployable code. Receives merges from `dev` only.
- `dev`: integration branch. All feature PRs target `dev`.
- Work on branches named by type and module: `feat/events-crud`, `fix/login-redirect`, `docs/readme`.
- Branch from the latest `dev` (run `git pull` first). Delete your branch after it is merged.
- Never push directly to `main` or `dev`. Never force-push a shared branch.

## Commits

Use short prefixes: `feat:`, `fix:`, `docs:`, `refactor:`, `chore:`.

## Pull requests

- One feature or fix per PR, kept small.
- At least one review from someone other than the author.
- Describe what changed and how to test it.
- Before opening: the app runs, `npm run build` passes, no secrets are included.
- Resolve merge conflicts locally.

## Never commit

`.env`, `vendor/`, `node_modules/`, uploaded files, passwords or API keys.

## Database

- Never edit a migration after it is merged. Add a new one.
- Only the module owner creates their tables, after the schema is agreed with the database team.
- Run `php artisan migrate` after every pull.

## Shared files

Keep changes to routes, layouts and config small, and tell the team when you change them.

## Changelog

Add notable changes to `CHANGELOG.md`.
