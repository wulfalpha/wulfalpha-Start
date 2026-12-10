# Wulfalpha Start

A personal GitHub Pages start page based on [Shimmer Tab](https://github.com/dmitthedazed/shimmer-tab), using [Helium Prism](https://github.com/imputnet/helium-prism).

Includes animated wallpapers, search and bangs, editable shortcuts, clock, optional weather, and settings import/export. Preferences stay in this browser. The web version uses Kagi by default; choose a different engine in settings. Browser-default search is available only to the extension. Browser history and browser theme integration require the upstream extension and are unavailable on the website.

## Develop

Use Node 22.12+ (or a newer supported release) and pnpm 12:

```sh
cd helium-newtab
npx --yes pnpm@12 install --frozen-lockfile
npx --yes pnpm@12 dev
```

Development runs in web mode, matching the deployed site's capabilities.

```sh
npx --yes pnpm@12 build:web
npx --yes pnpm@12 preview
```

The static output is `helium-newtab/dist-web`. Preserve the pnpm workspace patches and lockfile when installing dependencies.

## GitHub Pages

In the repository's **Settings → Pages**, choose **GitHub Actions** as the build source. Push to `main` or run the Pages workflow manually. The workflow installs locked dependencies, builds the web version, and deploys the static output.

The expected initial address is https://wulfalpha.github.io/wulfalpha-Start/. Relative asset paths support both this repository path and a later custom domain.

For the future subdomain, configure the custom domain in GitHub Pages and create the corresponding CNAME record in Squarespace DNS pointing to `wulfalpha.github.io`. The repository need not be renamed. Export settings before switching domains: browser storage is isolated by origin, so import them again at the new address.

## Attribution and provenance

Imported from Shimmer Tab commit `5ebf380db8b7fe079b762dbebe74f4b217fb1cb9` on 2026-12-09. Original author: Dmytrii Savin. See [UPSTREAM.md](UPSTREAM.md) for the original README and full credits, [LICENSE](LICENSE) for GPL-3.0, and [licenses/](licenses/) for third-party notices. This project is not affiliated with Shimmer Tab, imput, or Helium.

Local changes: personal page title and About entry, browser zoom enabled, web-mode development default, Prism shader optimizer exclusion, explicit Kagi web search defaults and migration, GitHub Actions Pages deployment, and project documentation. The upstream application and dependency patches are otherwise retained for easier updates.

See [CHECKLIST.md](CHECKLIST.md) for implementation and verification status.
