# tstack-marketplace

A Claude plugin marketplace that mirrors [Theo's tstack skills](https://github.com/t3dotgg/tstack).

Theo's repo is a plain `skills/` folder with no `.claude-plugin/marketplace.json`, so it can't be added as a marketplace directly. This repo wraps it:

- `.claude-plugin/marketplace.json` lists one plugin, `tstack`
- `plugins/tstack/skills/` is a copy of upstream `skills/`
- `.github/workflows/sync-upstream.yml` re-copies upstream every 6 hours and commits only when something changed
- `plugins/tstack/UPSTREAM_COMMIT` records which upstream commit is mirrored

With "Sync automatically" on in Claude, new upstream commits flow through on their own.

## Add it

- **Claude app:** Customize → Plugins → Add → Add marketplace → `adamsardo/tstack-marketplace`
- **Claude Code:** `/plugin marketplace add adamsardo/tstack-marketplace` then `/plugin install tstack@tstack-marketplace`

## Force a sync

Actions tab → "Sync from t3dotgg/tstack" → Run workflow.

Skills are © Theo Browne, MIT licensed (see `plugins/tstack/LICENSE`).
