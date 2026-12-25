# Hu Lab · Innate Immunity & RNA Science

The [Hu Lab website](https://hulab.smart.org.cn/) is a static site. Open `index.html` or run `python3 -m http.server 8000 --bind 127.0.0.1` from this directory and visit http://127.0.0.1:8000/.

The seven pages share `css/style.css` and `js/site.js`. Photos and illustrations live in `images/`, and downloadable papers live in `articles/`. Keep the navigation in the script and the fallback links in each HTML page in sync.

GitHub Pages serves the root of `gh-pages`. Publish the static files from `main` with `CNAME`, `.nojekyll`, `robots.txt` and `sitemap.xml`. Preserve the redirects on the publishing branch for the legacy lowercase URLs and `about.html`. The lowercase redirects and the capitalized pages require a case-sensitive filesystem to check out together.

The previous Quarto sources remain in [Git history](https://github.com/zhajiecn/Hu_lab_website/tree/8d8a822db8f77b4b83fd882019c9ca1b8ff0cf41).
