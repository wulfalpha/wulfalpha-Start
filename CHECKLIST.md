# Start page checklist

- [x] Confirm `wulfalpha-Start` as the repository.
- [x] Inspect upstream source, web mode, dependencies, and licenses.
- [x] Import Shimmer Tab's application with Helium Prism and dependency patches.
- [x] Preserve GPL-3.0 and upstream credits; record source revision.
- [x] Add personal title and About entry.
- [x] Retain search, bangs, editable shortcuts, wallpapers, clock, weather, and backups.
- [x] Default local development to web mode; retain upstream web feature restrictions.
- [x] Configure GitHub Pages workflow and relative asset paths.
- [x] Install locked dependencies and verify the production web build on the Mac.
- [x] User verified in Ladybird: bang search.
- [x] User verified in Ladybird: ordinary search opens Kagi after correcting the web default.
- [x] User verified in Ladybird: added shortcut survives reload.
- [x] User verified in Ladybird: AM/PM and weather location preferences survive reload.
- [x] User verified in Ladybird: export, delete a shortcut, then import restores it.
- [x] User verified keyboard navigation.
- [x] User verified the narrow-window layout.
- [ ] Explicitly verify the reduced-motion preference; general accessibility reported working.
- [ ] Review personal defaults and appearance together.
- [ ] Push changes, enable GitHub Pages, and verify the published URL.
- [ ] Connect the custom subdomain when DNS is ready.

## Verification notes

2026-12-09: `pnpm install --frozen-lockfile` and `pnpm build:web` passed on the Mac using Node 26.15.0 and pnpm 12.28.0. The Mac checkout uses the recorded upstream commit and matching application changes. Existing upstream Svelte initial-value warnings and a bundle-size warning remain. Live deployment has not yet been verified.

Development follow-up: excluded Helium Prism from Vite dependency pre-bundling so its GLSL `?raw` imports use Vite transforms. Verified cold dependency optimization, HTTP responses for the app, both shader module imports, and a fresh production build on the Mac.

User testing in Ladybird confirmed initial rendering, bang search, shortcut persistence, and persistence of AM/PM and weather location preferences after reload. Exporting settings, deleting a shortcut, and importing the backup restored the shortcut. Restoration of other preferences, keyboard interaction, mobile layout, and reduced motion remain unverified.

Correction: ordinary search navigated to DuckDuckGo, not the user's browser default (Kagi). The hosted page cannot invoke the extension search API. Added explicit Kagi support, made it the web default, migrated saved/imported `browser` engine settings to Kagi, and hid Browser default in web settings. User subsequently confirmed that searches open Kagi. Automated checks of web/extension defaults, migration, explicit engine preservation, query encoding, and the production build passed.

User subsequently confirmed keyboard navigation and narrow-window layout, and reported accessibility working generally. Reduced-motion behavior has not been explicitly confirmed.
