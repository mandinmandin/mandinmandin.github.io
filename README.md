# Kevin Mandin

Personal profile website for Kevin Mandin, a residential property accountant in Richmond, BC. It is a static site with no build step, published with GitHub Pages at [https://kevinmandin.github.io](https://kevinmandin.github.io).

## How the site is organized

Everything a visitor sees is in `index.html`: one page, with its CSS and JavaScript inline. There is no stylesheet, script bundle, or package manifest.

The page includes:

- A sticky header with the name, the light/dark theme toggle (`localStorage` key `km-theme`), and a topic tab bar. The tabs are a row of pills: they scroll sideways on a phone and wrap on a wide screen. They are not a dropdown. One tab panel is visible at a time.
- A fixed full-page field of packed bananas, `bananas-field.jpg`, behind every tab. It is built from `bananas.jpg`. It slowly pans and zooms, and it stays still when the visitor prefers reduced motion. A light navy wash sits over the field. The About hero uses a lighter scrim so the bananas stay visible, with a soft panel behind the hero text. The shorter banners on the other tabs keep a darker scrim so the white titles stay readable. Content cards stay opaque over the photo. `kangkong.jpg`, `ocean.jpg`, `maple-leaf.jpg`, `skyline.mp4`, and `skyline-poster.jpg` are still in the repo and are not shown.
- A headshot, `photo.jpg`.
- Links to [LinkedIn](https://www.linkedin.com/in/kmandin), [Instagram](https://www.instagram.com/k9kvn), [X](https://x.com/kevmandin), and [YouTube](https://www.youtube.com/@BCLife-ky), plus a **Connect Discord** control. `DISCORD_URL` and `DISCORD_USERNAME` are in the EASY EDITS block at the top of the page script in `index.html`. Leave `DISCORD_URL` empty: the control then copies `DISCORD_USERNAME` (`kangkong`), with a short “Copied!” confirmation. On the About hero it is a small Discord icon labelled “Connect Discord”. On the Connect tab it is a full **Connect Discord** button. A real http(s) URL opens in a new tab instead. Discord has no username-only profile URL, so do not invent a discord.com link, invite, or user id. If both values are empty, the control still shows “Connect Discord”, then “Discord coming soon”, and does not navigate.
- An **Install app** button, shown when the browser fires the install prompt, and a short iPhone hint that explains Share → Add to Home Screen.
- A **Connect with me if you like bananas** popup. It asks for a name and email and posts them to FormSubmit. The endpoint is a random FormSubmit alias, so Kevin's email address stays off the page and out of the source. Keep that alias. After a successful submit the popup stays hidden; Skip hides it for 7 days. The Connect tab has a button that opens the same popup.

### Tabs

| Tab | Hash | What's there |
| --- | --- | --- |
| About | `#about` | Hero, quick facts, a short intro, quote of the day |
| Work | `#work` | Where he's headed, the day-to-day work, tools, experience, skills, education, CPA tracker |
| Learning | `#learning` | What he's learning |
| Markets | `#markets` | Trending Stocks on X, the markets he follows, a not-financial-advice note, and the free backtest downloads |
| Videos | `#videos` | B.C. Life and Gambit Kingx |
| Lifestyle | `#lifestyle` | Sports and games, staying active, cooking at home, and 10 easy Filipino favourites |
| Connect | `#connect` | Socials, Discord, ask-me list, the connect popup |

Older hashes still open the right tab: `#experience`, `#skills`, and `#education` open Work and move to that block. `#top` opens About. `#lab` opens Learning. `#sports`, `#games`, `#fitness`, and `#kitchen` open Lifestyle and move to that block. Arrow keys move between tabs once focus is on the tab bar.

A few lines are meant to be edited in the `EASY EDITS` block at the top of the page script: now playing, now watching, fitness goals, the walk spot, and `DISCORD_USERNAME`. Leave `DISCORD_URL` empty unless there is a real http(s) invite. Leave the other lines blank to keep those empty boxes hidden.

`index.html` also understands two query parameters used for demos: `?demo=preview` (light theme, motion settled) and `?demo=open` (same, Work tab open, scrolled to Experience). Those are flags on the live page, not separate files.

### PWA files

The site is an installable web app. `index.html` registers `sw.js` on HTTPS and on localhost.

| File | Role |
| --- | --- |
| `manifest.webmanifest` | App name, theme color, start URL (`/`), and icons. |
| `sw.js` | Service worker. |
| `icon-192.png`, `icon-512.png` | Monkey brand icons with purpose `any`. |
| `icon-maskable-512.png` | Maskable monkey icon, with the artwork inset on a navy background so it stays inside the safe zone. |
| `apple-touch-icon.png` | Apple touch icon. |
| `favicon-32.png` | Browser favicon. |
| `favicon.ico` | Root favicon Safari and other browsers request at `/favicon.ico`. |

`sw.js` treats requests like this:

- Navigations and HTML are network-first, and fall back to the cached `index.html` when offline.
- `photo.jpg`, `bananas-field.jpg`, and the icons are cache-first. They are precached on install, along with `index.html` and `manifest.webmanifest`.
- `skyline.mp4` is never cached. Range requests go straight to the network.
- Later requests for `manifest.webmanifest`, `sw.js`, and anything else use ordinary browser fetching.

`CACHE_VERSION` at the top of `sw.js` (currently `km-pwa-v23`) is the cache name. **When a cached file changes, bump `CACHE_VERSION`.** The cached files are the `PRECACHE` list: `index.html`, `photo.jpg`, `bananas-field.jpg`, the icon files (`icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `favicon-32.png`, `favicon.ico`), and `manifest.webmanifest`. Icon links in `index.html` and icon `src` values in the manifest use `?v=monkey2` so browsers fetch the monkey icons instead of a cached suit-headshot favicon. A push that changes one of those files without a new version leaves returning visitors on the old copies. `bananas.jpg`, `kangkong.jpg`, `ocean.jpg`, `maple-leaf.jpg`, `skyline.mp4`, `skyline-poster.jpg`, this README, and `.cursor/rules/site.mdc` are not in that cache.

### Other files in the repo

`photo.jpg` is the headshot. `bananas.jpg` is the packed banana photo, and `bananas-field.jpg` is the tall full-page background made from it. The `kitchen/` folder holds the illustrated dish photos for the Filipino favourites cards. `kangkong.jpg`, `ocean.jpg`, `maple-leaf.jpg`, `skyline.mp4`, and `skyline-poster.jpg` remain from earlier heroes and are not used by the page.

There are no backup copies, draft pages, or preview HTML files in the repository. The git history only contains the live page and its assets.

## Deploys

GitHub Pages serves the root of the `main` branch (`path: /`, legacy Pages build). Pushing to `main` publishes the site at [https://kevinmandin.github.io](https://kevinmandin.github.io), usually in under a minute. There is no build step and no GitHub Actions workflow.

## Editing

Open `index.html` in a browser and check the console for errors. The service worker registers on `https://` and on `localhost` / `127.0.0.1`.

Cursor agents working in this repo should follow `.cursor/rules/site.mdc`.
