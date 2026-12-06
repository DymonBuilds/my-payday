 # My Payday 3.0.0 release

Prepared for explicit approval; do not merge into main until approved.

Production keeps the original manifest and icons, and reads the existing my-payday localStorage key. New fields use defaults. Beta settings can be imported via JSON backup. Tax estimates are 2026 Texas only. Update preferences apply to open sessions; fresh online launches may load the latest build.

Rollback: restore the original v2 files from stable-v2.0 using a new commit. Publish a fresh service-worker cache version to trigger refresh; do not force-push main. Export settings before rollback. Version 2 may discard newer settings when saving.

Before release: verify RC2 auto update on installed Android, confirm production migration and approve deployment. After release: verify main Pages deployment, settings retention and offline operation.
