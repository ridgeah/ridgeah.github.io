# ridgeah.github.io

Personal site for Alex Ridge. Plain HTML and CSS, no build step, no JavaScript, no trackers. Served by GitHub Pages from the `main` branch root (`.nojekyll` present).

## Structure

```text
index.html            Home
about.html            About me
blog/index.html       Blog listing (no posts yet)
assets/css/style.css  All styles (tokens at the top)
assets/fonts/         Archivo + Newsreader, self-hosted woff2 subsets (SIL Open Font License)
assets/images/        Portrait badge (webp + png), favicons, Open Graph image
favicon.ico
```

## Preview locally

```bash
python3 -m http.server 8000
# open http://localhost:8000/
```

## Add a blog post

1. Copy `blog/index.html` to `blog/<post-slug>.html`, replace the empty state with the article (one `<h1>`, then `<h2>` sections) and update `<title>`, description and canonical URL.
2. In `blog/index.html`, replace the "No posts yet" panel with a list of posts, newest first (title, date, one-line excerpt).
3. On the homepage, replace the "No posts yet" panel in the Writing section with the latest post or two.
