# Repository Guidelines

## Project Structure

R2 Vault Sync is an Obsidian plugin that synchronizes vault files through Cloudflare R2. `src/main.ts` contains the plugin entry point, settings, sync logic, and UI. Keep visual styles in `styles.css`. `manifest.json` identifies the plugin and its minimum Obsidian version; `versions.json` records release compatibility. Edit TypeScript rather than the generated `main.js` bundle.

## Build and Local Development

Use pnpm 9.0.0 as specified in `package.json`. The preinstall hook rejects other package managers.

- `pnpm install` installs dependencies from `pnpm-lock.yaml`.
- `pnpm dev` builds `main.js` with a source map. It runs once; rerun it after edits.
- `pnpm lint` checks `src/main.ts` using ESLint and `eslint.config.mjs`.
- `pnpm build` creates the minified production bundle with esbuild.

Copy `main.js`, `manifest.json`, and `styles.css` into `<test-vault>/.obsidian/plugins/rtwo-vault-sync/`. The plugin ID uses letters and hyphens only, unlike the GitHub repository name. Enable R2 Vault Sync in Obsidian’s Community plugins settings. After rebuilding, replace the bundle and reload the plugin.

## Coding Style and Naming

Use four-space indentation, single quotes, and semicolons in TypeScript. Use PascalCase for types and classes (`R2VaultSyncSettings`), camelCase for methods and fields (`syncInterval`), and uppercase snake case for constants (`DEFAULT_SETTINGS`). Respect `strictNullChecks` and `noImplicitAny` in `tsconfig.json`. Update both English and Chinese strings when changing user-facing text.

## Testing Guidelines

There is no automated test suite or coverage threshold. Run `pnpm lint` and `pnpm build`, then verify changes in a disposable vault with a dedicated R2 bucket. For sync changes, test local-only and remote-only files, then edit a file on both sides. Check which copy wins under the affected strategy and confirm a second sync leaves unchanged files alone.

## Commits and Pull Requests

History uses short descriptive subjects such as `Add Sync Analysis feature and UI` and version prefixes for releases. Keep each commit focused. In pull requests, describe the behavior change, link relevant issues, and list the sync strategies and platforms tested. Include screenshots for UI changes. Remove R2 credentials and private vault content from screenshots and logs.
