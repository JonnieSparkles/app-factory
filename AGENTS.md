# Agent and Contributor Guide

This guide helps AI agents and human contributors understand the App-Factory deployment system's architecture, invariants, and safe modification practices.

## System Overview

App-Factory is a **dynamic deployment tool** for Arweave with ArNS integration. It's designed to:
- Deploy directories or single files to Arweave (permanent storage)
- Only re-upload changed files (hash-based detection)
- Assign human-readable ArNS undernames (manifest-hash based)
- Work as a standalone CLI or integrated into other projects

### Mental Model

Think of it as "git for Arweave deployments":
- **State tracking**: `.app-factory/state/<app-id>/` stores what's currently deployed
- **Change detection**: Compares file hashes to determine what changed
- **Versioning**: Uses manifest hash as the deployment identifier
- **No git required**: Works anywhere, including CI and non-git contexts

## Core Architecture

### Key Components

1. **ManifestManager** (`lib/manifest-manager.js`)
   - Manages Arweave manifests (maps file paths → TXIDs)
   - Tracks deployment state (file hashes, deployment history)
   - Lives in: `.app-factory/state/<app-id>/`

2. **DynamicDeployer** (`lib/dynamic-deploy.js`)
   - Orchestrates deployments
   - Uploads only changed files
   - Creates ArNS records with manifest hash

3. **TagManager** (`lib/tag-manager.js`)
   - Loads upload tags from config
   - Merges global + per-app tags

4. **GitTracker** (`lib/git-tracker.js`)
   - Computes file hashes (SHA-256 via `isomorphic-git`)
   - Optional: reads git commit info for logging

5. **CLI** (`deploy.js`)
   - Parses flags
   - Wires components together

## Critical Invariants

### Do NOT Change

1. **Manifest spec version**: Always `"0.2.0"` (Arweave standard)
   ```javascript
   manifest.version = "0.2.0"; // NEVER change this
   ```

2. **File exclusions**: These files must NEVER be uploaded:
   - `manifest.json`
   - `deployment-tracker.json`
   - `manifest-overrides.json`
   - `upload-tags.json`

3. **Hash algorithm**: File hashing uses `isomorphic-git.hashBlob()` (SHA-256)
   - Changing this breaks change detection

4. **Canonical manifest hash**: Used for stable undername generation
   ```javascript
   const canonicalJson = JSON.stringify(manifest, Object.keys(manifest).sort());
   // Sorted keys ensure deterministic hashing
   ```

### Safe to Change

- Default directories (`.app-factory/state/`, `.app-factory/config/`)
- CLI flag names (update help text + parsing)
- Logging messages
- Tag configuration structure
- Error messages

## Common Modifications

### Adding a New CLI Flag

1. Add to options parsing loop:
   ```javascript
   } else if (arg === '--my-flag') {
     options.myFlag = args[++i];
     if (!options.myFlag) {
       throw new Error('--my-flag requires a value');
     }
   }
   ```

2. Add to skip list in default case:
   ```javascript
   if (arg === '...' || arg === '--my-flag') {
   ```

3. Update help text in `--help` case

4. Pass through to components as needed

### Modifying State Location

State/config dirs are configurable via:
- CLI flags: `--state-dir`, `--config-dir`
- Environment: `APP_FACTORY_STATE_DIR`, `APP_FACTORY_CONFIG_DIR`
- Defaults: `.app-factory/state/`, `.app-factory/config/`

Never hard-code paths—always use the configured directories.

### Adding Upload Tags

Tags are hierarchical:
1. Global: `.app-factory/config/upload-tags.json`
2. Per-app: `.app-factory/config/<app-id>/upload-tags.json`

TagManager merges them (per-app overrides global).

## Testing

### Test Mode

Use `--test-mode` for dry runs:
```bash
node deploy.js --file dist/ --app-id my-site --test-mode
```

This:
- Generates mock TXIDs (no real uploads)
- Updates local state files
- Tests ArNS record creation logic

### Manual Testing Checklist

1. **First deployment**: Verify all files upload
2. **Incremental deployment**: Change one file, verify only it uploads
3. **Deleted files**: Remove a file, verify it's removed from manifest
4. **No git**: Test in a non-git directory (should use manifest hash)
5. **Build output**: Test with `dist/` + `--app-id` (state should survive rebuilds)

## Security Best Practices

### Wallet Management

- **Never commit wallet files** (`.gitignore` them)
- Use environment variables for secrets:
  ```bash
  ARWEAVE_JWK_JSON='{"kty":"RSA",...}'  # In .env or CI secrets
  ```
- For production: use credit sharing (limits exposure)
  ```bash
  TURBO_USE_SHARED_CREDITS=true
  ```

### Sensitive Data

- Review manifest before upload (it's public on Arweave)
- Exclude sensitive files via `.gitignore` or deployment directory selection
- State files (`.app-factory/state/`) contain only TXIDs and hashes (safe)

## Common Pitfalls

### 1. "No files found"
**Cause**: Deployed directory is empty or all files excluded
**Fix**: Check that directory exists and contains deployable files

### 2. "All files re-upload every time"
**Cause**: State directory changing or tracker not persisting
**Fix**: 
- Ensure `--app-id` is consistent across runs
- Check `.app-factory/state/<app-id>/deployment-tracker.json` exists

### 3. "ArNS record creation failed"
**Cause**: Wallet doesn't have ANT permissions
**Fix**: Verify `ANT_PROCESS_ID` and wallet has correct permissions

### 4. Rebuild wipes tracking
**Cause**: State files were inside build output (e.g., `dist/manifest.json`)
**Fix**: Use `--app-id` so state lives in `.app-factory/state/` instead

## Advanced: Programmatic Usage

You can use DynamicDeployer directly:

```javascript
import { DynamicDeployer } from './lib/dynamic-deploy.js';
import dotenv from 'dotenv';

dotenv.config();

async function deploy() {
  const deployer = new DynamicDeployer('my-app', './dist', {
    stateDir: '.app-factory/state',
    configDir: '.app-factory/config'
  });
  
  const result = await deployer.deploy(false); // false = real upload
  
  if (result.success) {
    console.log(`Deployed ${result.changedFiles.length} files`);
    console.log(`Manifest: ${result.manifestTxId}`);
    console.log(`ArNS: ${result.undername}`);
  }
}

deploy();
```

## Debugging

### Enable Verbose Logging

The logger in `lib/logger.js` provides structured output. Key methods:
- `logger.info(msg)` - informational
- `logger.warning(msg)` - non-fatal issues
- `logger.error(msg)` - errors
- `logger.showError(title, error)` - formatted error

### Check State Files

Inspect `.app-factory/state/<app-id>/`:
- `manifest.json` - current deployed TXIDs
- `deployment-tracker.json` - file hashes and history

### Common Debug Commands

```bash
# View deployment logs
node deploy.js --logs

# View deployment stats
node deploy.js --stats

# Test Discord webhook
node deploy.js --test-discord

# Dry run
node deploy.js --test-mode --file dist/ --app-id my-site
```

## Contributing

### Code Style

- Use async/await (no callbacks)
- Prefer explicit over implicit
- Add comments for non-obvious logic
- Keep functions focused (single responsibility)

### Error Handling

- Throw descriptive errors with context
- Use try/catch at component boundaries
- Log errors via `logger.showError()`
- Return `{ success: false, error: msg }` for operations

### Documentation

- Update README for user-facing changes
- Update this file (AGENTS.md) for architectural changes
- Add inline comments for complex logic
- Keep examples up to date

## Questions?

This system is designed to be:
- **Predictable**: Same inputs → same outputs
- **Inspectable**: State files are human-readable JSON
- **Composable**: CLI wraps programmatic API
- **Safe**: Test mode, dry runs, and validation

When in doubt, use `--test-mode` to see what would happen without committing to Arweave.
