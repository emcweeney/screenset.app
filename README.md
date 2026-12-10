# screenset.app

Product site for **ScreenSet**, the macOS window-layout app. Static HTML on
Cloudflare Workers. The company site — portfolio, services, contact — stays at
[motivefx.com](https://motivefx.com); this site is the product only.

## Layout

```
htdocs/
  index.html        the whole landing page
  styles.css        all styles
  images/           screenshot + favicon
  videos/           demo clip
wrangler.toml       Cloudflare config (static assets, no Worker script)
.github/workflows/  deploy on push — main → production, dev → preview
```

## Local preview

```sh
npx wrangler dev
```

## Deploy

Push to `main`. GitHub Actions runs `wrangler deploy`. Requires
`CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` as repo secrets.

## The DMG

`htdocs/downloads/ScreenSet.dmg` is **published by `screenset/deploy.sh`**, not
committed by hand. That script verifies notarization, copies the DMG in, commits,
pushes, and polls the live URL until Cloudflare serves the new build.

```sh
cd ~/projects/screenset && ./notarize.sh && ./deploy.sh
```

## Things that live elsewhere

| Thing | Where | Why it matters |
|---|---|---|
| Checkout | Polar checkout link (`buy.polar.sh/polar_cl_…`) | Recreating the link changes the URL — update it here and in `LicenseConfig.swift` (needs a new notarized build). |
| Privacy / Terms | motivefx.com | ScreenSet-specific versions not yet written. |
| Company site | motivefx.com | Links here; no longer hosts the download. |

## Why the directory is `screenset-app`

macOS Finder treats any directory ending in `.app` as an application bundle, so a
folder literally named `screenset.app` shows up as a broken app. The domain is
still `screenset.app`.

## Price changes

`$14.99` appears three times in `index.html` (hero note, Auto-Switch badge,
pricing tier). It must stay in sync with:

- `LicenseConfig.priceLabel` in the `screenset` repo — compiled into the app, so
  a change needs a new notarized build
- the Polar product price

Change the app and this site first, then Polar last. The harmless
mismatch is the app advertising more than checkout charges, never the reverse.
