Goals
Remove the requirement that deployed files are git-tracked.
Support deploying ephemeral build folders (e.g. dist/, out/) without losing state between builds.
Keep state and config outside build folders so rebuilds don’t wipe them.
Make git not required at all for directory deployments.
Make the default ArNS undername consistent everywhere (no git-dependent naming).
Update docs for vendor-drop usage and add a general AGENTS.md.
Key design decisions
State vs config separation (both under .app-factory):
State (machine-written): .app-factory/state/<appId>/{manifest.json,deployment-tracker.json} (recommended to ignore in vendor consumer repos)
Config (user-written): .app-factory/config/<appId>/{manifest-overrides.json,upload-tags.json} (recommended to commit)
Both directories should be configurable so vendor users can keep them inside the vendored folder if desired.
appId:
Default (if omitted): derived from deployed directory basename (current behavior), e.g. dist/ → dist.
Recommended: provide --app-id for build outputs so state/config are stable and meaningful (e.g. --app-id my-site).
Undername / versioning strategy (opinionated):
Default undername is always the final manifest hash (canonical hash of the uploaded manifest JSON after TXIDs are known).
Stable “latest” pointers remain opt-in via existing options (e.g. --useRootName or --customUndername).
No auto-commits:
The tool should never auto-commit state files, even if a git repo is present.
Persisting .app-factory/state/** in CI is handled by workflow steps (or caching/artifacts), not by the CLI tool.
Implementation outline
Note about .github/: these GitHub Actions workflows are primarily for operating this repo as an automated “app factory”. Most vendor-drop consumers won’t use them, but they still need to be updated so this repo’s CI continues to persist dynamic-deploy state after we move it out of apps/<app>/.
Persist state outside the deployed directory
Update lib/manifest-manager.js to accept a stateDir and set:
this.manifestPath = path.join(stateDir, appId, 'manifest.json')
this.trackerPath = path.join(stateDir, appId, 'deployment-tracker.json')
Ensure saveManifest() / saveDeploymentTracker() create parent directories before writing.
Add a one-time migration on load:
If legacy files exist at path.join(appPath, 'manifest.json') or deployment-tracker.json, load them and write them into the new state location.
Support stable config for dist/out (manifest-overrides + upload-tags)
Add a configDir concept (default .app-factory/config) and precedence rules:
manifest-overrides.json: prefer path.join(configDir, appId, 'manifest-overrides.json'), fallback to path.join(appPath, 'manifest-overrides.json').
upload-tags.json (opinionated; remove old nesting): load only:
Global: path.join(configDir, 'upload-tags.json')
Per-app: path.join(configDir, appId, 'upload-tags.json')
Remove “git-tracked files only” restriction
In lib/manifest-manager.js getChangedFilesByHash():
Stop calling gitTracker.isFileTracked(file) and instead use all discovered files (still excluding manifest.json, deployment-tracker.json, upload-tags.json per current discovery rules).
Keep deletion detection/cleanup based on the current discovered file set.
Make git optional (but keep hashing + change detection)
In lib/dynamic-deploy.js:
Remove the hard failure requiring git.
Compute the default undername from the final manifest hash (post-upload) instead of git commit hash.
Treat git info (commit hash/message) as optional metadata only (best-effort if .git exists).
Remove/disable deployment commit creation from the tool (no createDeployCommit).
Wire the state directory from the CLI
In deploy.js:
Define default stateDir as path.join(process.cwd(), '.app-factory', 'state').
Define default configDir as path.join(process.cwd(), '.app-factory', 'config').
Add --app-id <name> for directory deployments; when provided, use it instead of basename(dirPath) when constructing DynamicDeployer/ManifestManager/config lookup paths.
Pass stateDir/configDir into DynamicDeployer/ManifestManager/TagManager (introduce an optional constructor arg or options bag where needed).
Add --state-dir <path> + --config-dir <path> CLI flags (and/or APP_FACTORY_STATE_DIR, APP_FACTORY_CONFIG_DIR env vars) to override.
Document recommended overrides for vendor-contained folders:
--state-dir tools/app-factory/.app-factory/state
--config-dir tools/app-factory/.app-factory/config
Update GitHub Actions to commit new state dir
In .github/workflows/deploy.yml:
Replace staging of apps/**/manifest.json and apps/**/deployment-tracker.json with staging of .app-factory/state/**/manifest.json and .app-factory/state/**/deployment-tracker.json.
Keep staging logs/deployments.json as today.
Keep auto-merge.yml and announce.yml behavior unless they also assume per-app state file locations.
Docs updates (vendor-drop)
Update README.md:
Add a “Vendor drop” section explaining:
expected folder layout
where .env is read from (cwd)
where state/config live by default (.app-factory/state/... and .app-factory/config/...) and how to override (--state-dir, --config-dir / env)
recommended .gitignore entries (ignore .app-factory/state/ and optionally commit .app-factory/config/)
deploying dist/ / out/ and how tracker survives rebuilds
Add agent guidance
Create AGENTS.md with:
repo purpose + mental model
how to run manual deploy in test mode
important invariants (manifest spec version, excluded files, state dir)
how to add new CLI flags safely
security guidance for secrets and wallets
Compatibility / rollout
Existing users with manifest.json and deployment-tracker.json inside the deployed directory will be migrated automatically to the new state folder on first run.
No change to Arweave manifest format or uploaded content; only local state location and file-discovery rules change.