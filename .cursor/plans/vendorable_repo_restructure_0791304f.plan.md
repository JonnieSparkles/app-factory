## Target structure

- Repo root becomes a thin wrapper:
- `.github/` stays at root (workflows are copied separately by consumers).
- `example-app/` contains one minimal sample app.
- Root docs become “landing” docs pointing into the tool folder.

- `dynamic-deploy/` becomes the vendorable boundary (copy this folder → `npm install` inside it → run CLI):
- `dynamic-deploy/package.json` + `dynamic-deploy/package-lock.json`
- `dynamic-deploy/deploy.js` (CLI entrypoint)
- `dynamic-deploy/lib/` (all runtime modules)
- `dynamic-deploy/reply-templates/` (runtime templates)
- `dynamic-deploy/docs/` + `dynamic-deploy/env.example` (so the vendored folder contains the setup guidance)

## Key constraints to preserve

- Keep manifest spec version invariant: manifest `version` remains `"0.2.0"`.
- Do not upload excluded files: `manifest.json`, `deployment-tracker.json`, `manifest-overrides.json`, `upload-tags.json`.
- Keep hashing behavior unchanged (uses `isomorphic-git.hashBlob()` in `lib/git-tracker.js` and manifest hashing in `lib/utils.js`).

## What needs updating (based on current code)

- The CLI currently imports modules from `./lib/*` in `deploy.js`; moving it under `dynamic-deploy/` is straightforward as long as `lib/` moves with it.
- The CLI uses `process.cwd()` for default state/config dirs (e.g. `.app-factory/state`, `.app-factory/config`). This is good for vendoring: when run from a consumer repo root, state/config live in the consumer root.
- README and docs currently reference running `node deploy.js` at repo root and reference `./docs/*`; those paths must be adjusted.
- GitHub workflows likely run `node deploy.js` and `npm install` from repo root; those steps must change to run inside `dynamic-deploy/`.

## Verification strategy

- Ensure `dynamic-deploy/` works in isolation:
- From `dynamic-deploy/`: `npm ci` (or `npm install`) then `node deploy.js --help`.
- From repo root: `node dynamic-deploy/deploy.js --test-mode --file example-app/ --app-id example-app`.
- Ensure workflows still resolve scripts/paths after moving the tool.

## Proposed migration steps

- Create `dynamic-deploy/` and move tool runtime:
- Move `deploy.js` → `dynamic-deploy/deploy.js`.
- Move `lib/` → `dynamic-deploy/lib/`.
- Move `reply-templates/` → `dynamic-deploy/reply-templates/`.
- Move `docs/` → `dynamic-deploy/docs/` (so vendoring includes documentation).
- Move `env.example` → `dynamic-deploy/env.example`.

- Split packaging:
- Move root `package.json` and `package-lock.json` into `dynamic-deploy/` (so `npm install` is run there for vendoring).
- Add a minimal root `package.json` (optional) only if needed for repo-level contributor conveniences; otherwise keep root without Node packaging.

- Create a single example app:
- Replace the current multi-app folders (`apps/` and/or `example-apps/`) with one `example-app/` (pick the smallest, likely `apps/hello-world`), keeping it static and tiny.
- Update any workflow paths that currently target `example-apps/` or `apps/`.

- Update docs and onboarding:
- Root `README.md` becomes a short landing page that points to `dynamic-deploy/README.md` or `dynamic-deploy/docs/*`.
- Inside `dynamic-deploy/`, document the vendoring steps explicitly:
- Copy folder
- `npm install`
- Run `node deploy.js` from the consumer repo root (or from tool folder, but with clear `--file` paths)

- Update GitHub workflows:
- In `.github/workflows/deploy.yml`, change install/run steps to `working-directory: dynamic-deploy` (or `cd dynamic-deploy`) and update any `node deploy.js ...` invocations to `node dynamic-deploy/deploy.js ...` when executed from root.
- Ensure any workflow scripts in `scripts/` still run from root.

- Update `.gitignore` if needed:
- Ensure `node_modules` ignores cover both root and `dynamic-deploy/node_modules`.