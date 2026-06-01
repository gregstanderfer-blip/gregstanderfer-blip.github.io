# gregstanderfer.dev

My personal website — a fast, dependency-free portfolio built with plain HTML, CSS,
and a little JavaScript. **No build step.**

```
.
├── index.html   # all page content (Hero, About, Experience, Skills, Life, Contact)
├── styles.css   # all styling (edit the :root variables to re-theme)
├── script.js    # footer year + mobile menu toggle
└── assets/      # photos + résumé PDF
```

## View it locally

```bash
# Python (already on your Mac)
python3 -m http.server 8000
# then visit http://localhost:8000
```

Or just `open index.html`.

## Hosting

Hosted free on **Netlify**, linked to this GitHub repo for automatic deploys on
every push to `main`. Served at the custom domain **gregstanderfer.dev** (registered
at Cloudflare), with the domain configured in Netlify's domain settings.

To re-theme, change the color variables at the top of [styles.css](styles.css)
(`--accent`, `--bg`, etc.).
