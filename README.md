# Dinks for Disability Rights

Event website for The Arc of DFW Area's charity pickleball tournament.

**Sunday, February 28, 2027 · 1:00–4:00 PM · Chicken N Pickle Grapevine, 4600 Merlot Ave, Grapevine, TX 76051**

It's a static site with two pages, `#about` (About Event) and `#sponsorship` (Sponsorship Info). It runs on GitHub Pages and needs no build step.

```
index.html          the site (layout, copy, styles)
config.js           ← EDIT THIS: form links + sponsor list
assets/img/         event logo, Arc logos (dark + white text), favicon, link-preview image
sponsors/gold/      Gold / Court sponsor logos
sponsors/silver/    Silver sponsor logos
sponsors/README.md  logo file rules + config examples
.nojekyll           tells GitHub Pages to serve files as-is
```

## Publish on GitHub Pages

1. Create a repo, for example `zuba213213/dinks4disabilityrights`, and upload everything in this folder to the repo root. Include `.nojekyll`; it's a hidden file.
2. In the repo, go to **Settings → Pages → Source: Deploy from a branch**, then pick **Branch: `main`** and folder **`/ (root)`**, and click **Save**.
3. The site goes live at `https://zuba213213.github.io/dinks4disabilityrights/`. The first deploy takes 1–2 minutes.

To put it inside the existing vault repo instead, upload this folder as `arcofdfw/dinks4disabilityrights/`. It will then live at `zuba213213.github.io/arcofdfw/dinks4disabilityrights/`.

## Connect a custom domain (optional)

1. Buy or choose the domain, for example `dinks4disabilityrights.org`.
2. At the domain registrar, add these DNS records:
   - Four **A** records on `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - One **CNAME** on `www` pointing to `zuba213213.github.io`
3. In GitHub, go to **Settings → Pages → Custom domain**, enter the domain and save. GitHub adds a `CNAME` file for you.
4. Once the DNS check passes, tick **Enforce HTTPS**. DNS can take anywhere from a few minutes to 24 hours.
5. Update `SITE_URL` in `config.js` and the `og:image` line in `index.html` to the new domain.

## Updating

All routine changes happen in `config.js`:

- **Links:** paste each form URL between the quotes. A button whose link is empty shows a "coming soon, call Julia" message.
- **Sponsors:** add logo files to `sponsors/gold` or `sponsors/silver`, then list them in `config.js`. Bronze sponsors are names only. See `sponsors/README.md`.
