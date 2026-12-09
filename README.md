# freefall landing page

Static page for the YouTube flight. Intended address: **https://justjazz903.github.io/freefall/** (a new GitHub repository named `freefall`, served by GitHub Pages).

## Publish (owner)

1. Create a public repository `freefall` under your GitHub account.
2. Copy the contents of this folder (`index.html`, `assets/`, `.nojekyll`; this README is optional) to the repository root and push to `main`.
3. Repository Settings → Pages → Source "Deploy from a branch", branch `main`, folder `/ (root)`.
4. Open https://justjazz903.github.io/freefall/ on your phone and tap both store buttons.

## Measurement (media side)

All settings sit in one block at the top of the script in `index.html`, named `FREEFALL_MEASUREMENT`:

| Key | Fill with |
| --- | --- |
| `floodlightConfig` | `DC-` + the Floodlight configuration ID |
| `visit` | send_to string of the page-visit activity, e.g. `DC-<id>/<group tag>/<activity tag>+standard` |
| `clickGooglePlay` | send_to string of the Google Play click activity |
| `clickAppStore` | send_to string of the App Store click activity |
| `appStoreProviderToken` | optional: your App Store Connect provider token, to get campaign links (`pt`, `ct`) in App Analytics |

Until all three activities hold real values, the page loads no Google tag and sends nothing. Once filled: the visit fires on load; a store tap fires its activity and opens the store when Google confirms (or after 0.8 s at most).

The page reads `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term` from its address and passes them to Google Play as the `referrer` parameter (shown in Play Console acquisition reports). The App Store accepts only `pt`/`ct` campaign tokens; they are added when the provider token is set. `gclid` stays on the page for Floodlight and is not forwarded.

## Contents

- `index.html` — the page, ~145 KB in total with every image.
- `assets/` — real app screenshots (Sept 22, 2026 build), app icon, Plus Jakarta Sans subset (SIL OFL, licence in `assets/OFL-plus-jakarta-sans.txt`), official Apple and Google Play badges (unmodified; the Play PNG is trimmed of its transparent margin), `og.jpg` share image.
