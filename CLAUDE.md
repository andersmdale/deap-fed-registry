# DEAP-Fed Data Registry: notes for Claude Code sessions

Read `README.md` first (what the app does, install, HTTPS, update). This file covers the layout and the rules for
keeping it organized.

## Layout

| Path | What lives there |
|---|---|
| `client/src` | React + TypeScript (Vite) UI: `pages/`, `components/`, `api.ts` (all server calls), `store.tsx`, `model.ts`, `types.ts` |
| `server/src` | Node + Express + TypeScript API: `routes/` (one file per resource), `db.ts` (schema and upgrades, `node:sqlite`), `auth.ts`, `privileges.ts`, `importCsv.ts`, `cli.ts`, `tls.ts` |
| `server/test` | `smoke.ts` (the test suite) |
| `scripts/` | install (`install-mac.sh`, `install-linux.sh`), `deploy.sh`, `tls.sh` |
| `imports/` | CSV files imported into the registry |

New code goes where its kind already lives: a new API resource is a file in `server/src/routes`, a new screen is a
file in `client/src/pages`, shared UI goes in `client/src/components`. Do not add top-level folders without asking.

## Dependencies

- npm workspaces (`server`, `client`) with one lockfile at the root: `package-lock.json`. Install with `npm ci`,
  never `npm install`, unless a dependency is being added or changed on purpose.
- Node 22.13 or newer (`node:sqlite`). No native modules: keep it that way.
- A dependency change is its own commit, with `package.json` and `package-lock.json` together.

## Commands

    npm ci
    npm run build        # client, then server
    npm test             # server/test/smoke.ts
    npm run dev:server   # and, in another window: npm run dev:client

## Rules

- The database and `setup-token.txt` stay out of git and out of Dropbox (see `.gitignore` and the README).
- After a code change, give the exact commands to run on each machine where the registry is installed
  (`scripts/deploy.sh` pulls, rebuilds and restarts).

## Plugins

`.claude/settings.json` enables `typescript-lsp`, `code-simplifier` and `pr-review-toolkit` from the official
marketplace. `typescript-lsp` needs `typescript-language-server` on the PATH
(`npm install -g typescript-language-server typescript`).
