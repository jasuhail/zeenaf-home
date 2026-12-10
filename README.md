# Zeenaf home

Source for **[zeenaf.com](https://zeenaf.com)**: the Zeenaf AI coming-soon page.

| Path | What it is |
|---|---|
| `index.html` | The page (logo animation, "Zeenaf AI · coming soon", links to the Zeenaf sites) |
| `CNAME` | Custom domain for GitHub Pages (`zeenaf.com`) |
| `mark.svg`, `favicon.ico`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` | The zn logo and icons |
| `og-image.png` | Preview image for social sharing |
| `sitemap.xml`, `robots.txt` | Search engine files |

## Zeenaf sites

- **zeenaf.com** – this repo, Zeenaf AI coming soon
- **tech.zeenaf.com** – Zeenaf Tech Solutions, forward deployed engineering (`jasuhail/zeenaf-tech`)
- **web.zeenaf.com** – websites for small businesses (`jasuhail/zeenaf-website`)
- **ameer.zeenaf.com** – founder portfolio (`jasuhail/jasuhail.github.io`)

## Hosting

GitHub Pages from `main` (root). The repo must be **public** for Pages on a free plan. DNS at GoDaddy: `A @` → `185.199.108.153`, `.109.153`, `.110.153`, `.111.153`; `CNAME www` → `jasuhail.github.io`. zeenaf.com is verified on the **jasuhail** account, so keep the repo there.

Plain static HTML, no build step. Change on a branch, open a pull request, merge into `main`.
