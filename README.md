# gregstanderfer.dev

My personal website — a fast, dependency-free portfolio built with plain HTML, CSS,
and a little JavaScript. **No build step.**

```
.
├── index.html   # all page content (Hero, About, Experience, Skills, Life, Contact)
├── styles.css   # all styling (edit the :root variables to re-theme)
├── script.js    # footer year + mobile menu toggle
├── CNAME        # custom domain for GitHub Pages (gregstanderfer.dev)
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

Hosted free on **GitHub Pages** from this repo (`gregstanderfer-blip.github.io`),
served at the custom domain **gregstanderfer.dev** via the `CNAME` file plus DNS
records at the domain registrar.

To re-theme, change the color variables at the top of [styles.css](styles.css)
(`--accent`, `--bg`, etc.).
