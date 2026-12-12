# v01d: terminal-style portfolio and blog

Static HTML and CSS, no JavaScript, no build step, no trackers.

## Structure

```
index.html            home: intro and links to the other pages
writeups.html         blog index (list of posts)
skills.html           skills and current focus
projects.html         tools and projects
contact.html          contact details
style.css             all styling (colors live in :root at the top)
blog/example-post.html   template for a write-up
```

## Make it yours

1. Search and replace `v01d`, `yourhandle`, `you@example.com` and the PGP id.
2. Change the palette in `:root` in `style.css` (`--blood`, `--glow`, `--ember`).
3. Add a post: copy `blog/example-post.html`, rename it, edit the content,
   then add a new `<li>` to the list in `writeups.html`.
4. The header and footer are repeated in every page, so a nav change means
   editing each file (search and replace works).

## Deploy on GitHub Pages

```bash
cd portfolio
git init
git add .
git commit -m "init"
git branch -M main
git remote add origin git@github.com:<user>/<user>.github.io.git
git push -u origin main
```

Then on GitHub: **Settings > Pages > Build and deployment > Deploy from a branch >
`main` / `(root)`**. The site goes live at `https://<user>.github.io/` within a minute or two.

Using a repo with another name (for example `blog`)? The site is served at
`https://<user>.github.io/blog/`. All links here are relative, so it works as is.

## Local preview

```bash
python3 -m http.server 8000
```
