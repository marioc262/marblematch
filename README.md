# MarbleMatch website (couture-home.info)

A plain static rebuild of the old RapidWeaver site in `../WebSite`. No build step:
just HTML, one CSS file and images.

```
index.html        the whole site (About, How to play, Apple TV, Screenshots, Support, Thanks)
style.css         styles (light and dark mode)
assets/img/       icon, App Store badge, banner, Apple TV and device screenshots
404.html          GitHub Pages "not found" page
styled/ styled-2/ styled-3/ photos/page3.html
                  tiny redirects so old links to the RapidWeaver pages still land in the right section
.nojekyll         tells GitHub Pages to serve the files as-is
```

## Preview locally

```
cd NewWebSite
python3 -m http.server 8000
# open http://localhost:8000
```

## Publish on GitHub Pages

1. Create a repository on GitHub (for example `couture-home.github.io` or `marblematch-site`).
2. From this folder:
   ```
   git init
   git add .
   git commit -m "New MarbleMatch site"
   git branch -M main
   git remote add origin https://github.com/<you>/<repo>.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   branch `main`, folder `/ (root)`. The site appears at `https://<you>.github.io/<repo>/`
   after a minute or two.

## Use the couture-home.info domain

1. In **Settings → Pages → Custom domain**, enter `www.couture-home.info` and save
   (GitHub adds a `CNAME` file to the repo for you).
2. At your DNS provider:
   - `www` → `CNAME` → `<you>.github.io`
   - apex `couture-home.info` → `A` records `185.199.108.153`, `185.199.109.153`,
     `185.199.110.153`, `185.199.111.153` (so the bare domain redirects to www)
3. Once the certificate is issued, tick **Enforce HTTPS**. This also fixes the
   certificate error the current site shows.

Check GitHub's current docs before changing DNS:
https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site
