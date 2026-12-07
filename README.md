# Personal Website Template

Source for [studioyan.github.io](https://studioyan.github.io), built
with [R Markdown websites](https://rmarkdown.rstudio.com/lesson-13.html) and
deployed automatically by GitHub Actions. Each page currently contains only
its heading — content to be added.

## Structure

| File | Purpose |
| --- | --- |
| `_site.yml` | Site configuration: navbar and shared options |
| `index.Rmd` | Home page (site landing page) |
| `about.Rmd` | About page (bullet links to Home, CV, Profiles, Contact) |
| `cv.Rmd`, `profiles.Rmd`, `contact.Rmd` | About subpages (Profiles holds the ORCID, Google Scholar, ResearchGate and LinkedIn links) |
| `research.Rmd` | Research page (bullet links to Current, Publications) |
| `current.Rmd`, `publications.Rmd` | Research subpages |
| `studio.Rmd` | Studio page (bullet link to Artworks) |
| `artworks.Rmd` | Artworks page: links to every archived work, by gallery |
| `artworks/` | Static archive of the former janeyan.se Adobe Portfolio site (pages, images, full-size originals, videos), copied as-is into the built site |
| `styles.css` | Site styles (Helvetica, black on white, orange links, hover menus, CV layout) |
| `nav-dropdown.html` | Script making the About/Research/Studio dropdowns click through to their pages |

## How to edit

1. Edit the `.Rmd` files (plain Markdown works; R code chunks also work).
2. Commit and push to `main`.
3. GitHub Actions renders the site with `rmarkdown::render_site()` and
   publishes it to GitHub Pages — no local R installation required.

To preview locally instead, install R and RStudio, open
`github_site.Rproj`, and run `rmarkdown::render_site()`; the result appears
in `_site/` (which is git-ignored).
