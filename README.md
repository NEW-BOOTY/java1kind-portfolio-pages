# java1kind-portfolio-pages

Portfolio site and engineering blog for the JAVA1KIND™ / Devin B. Royal repository estate.
Rendered by GitHub Pages from static HTML. The home page directory renders from `assets/repos.json` (GitHub API snapshot).

## Layout

- `index.html` — portfolio home: platform pillars + live repository directory
- `blog/index.html` — engineering journal
- `blog/posts/*.html` — articles
- `assets/styles.css` — shared styling
- `assets/repos.json` — repo snapshot used by the directory grid

## Updating the directory

Refresh the snapshot and push:

    gh repo list --limit 300 --json name,isPrivate,description,updatedAt > assets/repos.json
    git commit -am "refresh repo snapshot" && git push
