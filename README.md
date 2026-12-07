# Heineken Green Zones: Project Report 2023 to 2026

The website for Greenpop's Heineken Green Zones project report, published at **https://hgzreport.greenpop.org**.

It is a static site served by GitHub Pages straight from the `main` branch. There is no build step: what is in this repository is exactly what the website shows.

## What is here

- `index.html`: the whole report (text, layout and navigation).
- `img/`: the photos, plans and icons the report loads.
- `CNAME`: tells GitHub Pages to serve the site at hgzreport.greenpop.org. Don't delete or rename it.
- `.nojekyll`: tells GitHub Pages to publish the files as they are.

## One-time setup

These steps need doing once, by someone with admin rights on this repository and access to the greenpop.org DNS settings.

### 1. Turn on GitHub Pages

1. In this repository go to **Settings**, then **Pages**.
2. Under **Build and deployment**, set Source to **Deploy from a branch**, the branch to **main** and the folder to **/ (root)**, then save.
3. Under **Custom domain**, check it shows `hgzreport.greenpop.org` (it is read from the `CNAME` file). If not, type it in and save.

### 2. Add the DNS record

Wherever greenpop.org's DNS is managed (the domain registrar, Cloudflare, or the website host), add one record:

| Type | Name / Host | Value / Target | TTL |
|---|---|---|---|
| CNAME | `hgzreport` | `greenpop-foundation.github.io` | Automatic or 3600 |

- The target is the organisation's GitHub Pages address. Don't add the repository name to it.
- If the DNS is on Cloudflare, set the record to **DNS only** (grey cloud), at least until the HTTPS certificate has been issued.
- Changes usually show up within an hour, but can take up to a day.

### 3. Verify the domain for the organisation (recommended)

This stops anyone else's GitHub repository from claiming a greenpop.org address.

1. Go to the Greenpop-Foundation organisation's **Settings**, then **Pages**, then **Add a domain**, and enter `greenpop.org`.
2. GitHub shows a TXT record. Add it to the greenpop.org DNS exactly as shown, then click **Verify**.

### 4. Turn on HTTPS

Once the DNS record is working, go back to **Settings**, then **Pages**, and tick **Enforce HTTPS**. If the box is greyed out, GitHub is still issuing the certificate. Check again later.

## Check the live site

- Open https://hgzreport.greenpop.org and click through every tab in the top menu, including two or three zone pages.
- Scroll each page and confirm the photos load.
- Try it on a phone.
- Click one partner plan button on a zone page from a browser where you're not signed in to Google. If the document asks for access, tell Chris rather than changing any sharing yourself.

## Updating the report

Don't edit `index.html` by hand. When the report changes, Chris supplies a new version. Replace `index.html` and the `img/` folder with the new ones and commit to `main`. Leave `CNAME` and `.nojekyll` as they are. The site updates within a few minutes.
