# image-engine-template

A zero-cost static image gallery generator. Put pictures in `images/`, run `build.py`, and it produces a gallery, one page per image, a Pinterest RSS feed, and a sitemap in `docs/`.

This repository is meant to be used as a **GitHub Template repository**. Each client gets their own copy.

## What it generates

| File | Purpose |
|---|---|
| `docs/index.html` | Gallery grid linking to every image page |
| `docs/<slug>.html` | One page per image with Open Graph, Twitter Card and JSON-LD metadata |
| `docs/rss.xml` | RSS 2.0 feed for Pinterest auto-pinning |
| `docs/sitemap.xml` | Sitemap for Google Search Console |
| `docs/images/` | Copies of the source images |

## Setup for a new client

1. Click **Use this template → Create a new repository**.
2. Edit `config.json`:
   - `site_title`, `site_description`, `author_name`, `pinterest_handle`
   - `base_url`: the final site address, with `https://` and no trailing slash (for example `https://<owner>.github.io/<repository>` on GitHub Pages).
3. Turn on hosting. Either:
   - **GitHub Pages:** go to **Settings → Pages**, set **Source** to **Deploy from a branch**, then choose the branch `main` and the folder `/docs`. The site is published at `https://<owner>.github.io/<repository>/`.
   - **Cloudflare Pages:** connect the repository with the build command set to none and the build output directory set to `docs`.
4. Add pictures to `images/` and commit. The workflow rebuilds `docs/` automatically.

## Client uploads from a phone (Option A: Worker + R2)

Clients can upload from `https://<their-site>/upload` without touching GitHub. Pictures are stored in a private R2 bucket, not in git. The Action syncs them into `images/` on the build runner, and `build.py` links them from R2 when `R2_PUBLIC_URL` is set. See `worker/README.md` for the setup steps.

## Local build

Requires Python 3.9 or newer. No packages are needed.

```bash
python3 build.py
```

The script prints a summary of each page it writes. Generated files are replaced on every run. Files in `images/` are never changed.

## Image naming

- Supported types: `.jpg`, `.jpeg`, `.png`, `.webp`.
- The file name becomes the page slug and the title. `blue-vase.jpg` becomes `blue-vase.html` with the title "Blue Vase".
- Names are lowercased, and characters other than letters and numbers become hyphens. Duplicate names get a numeric suffix.

## Deployment

`.github/workflows/build.yml` runs the build and commits `docs/` back to the repository with `[skip ci]`. It runs:

- on pushes to `main` that change `images/`, `config.json`, `build.py`, `templates/`, `scripts/` or the workflow itself,
- when the upload Worker sends an `image-uploaded` event,
- every 6 hours, to catch uploads whose event failed,
- by hand, from the **Actions** tab (**Run workflow**).

Your host then publishes the new `docs/`:

- **GitHub Pages** (source `main`, folder `/docs`) redeploys automatically after each `docs/` commit, usually within a minute. Progress shows under **Deployments** on the repository page.
- **Cloudflare Pages** deploys `docs/` on its own. Set its build command to none and its output directory to `docs`.

`base_url` in `config.json` must match the address the site is served from. For GitHub Pages without a custom domain, that is `https://<owner>.github.io/<repository>`. The RSS feed and sitemap use it for every link, so a wrong value breaks Pinterest and Google even when the site itself looks fine.

## Files

```
config.json            client settings
build.py               the generator (standard library only)
templates/image-page.html   per-image page template
images/                source pictures (you add these)
docs/                  generated site (committed for deployment)
.github/workflows/build.yml auto-build workflow
CLIENT-GUIDE.md        non-technical guide for the client
worker/                upload Worker (R2 storage + build trigger)
scripts/sync_r2.sh     copies R2 pictures into images/ on the runner
```
