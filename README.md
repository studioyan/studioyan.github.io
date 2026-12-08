# Personal Website Template

Source for [studioyan.github.io](https://studioyan.github.io), built
with [R Markdown websites](https://rmarkdown.rstudio.com/lesson-13.html) and
deployed automatically by GitHub Actions.

## Structure

| File | Purpose |
| --- | --- |
| `_site.yml` | Site configuration: navbar and shared options |
| `index.Rmd` | Home page: "Jiajin Yan" (introduction) and "Contact" sections, each title with a line under it, next to the portrait (with the photographer's © credit under it); it also tells Google the website's name, "Jiajin Yan" |
| `images/` | Images used by the pages (`jiajin-yan-copper.jpg`, the home-page portrait in color on a copper background, uncropped) |
| `about.Rmd` | About page (bullet links to Home, CV and Profiles; the contact details are on the home page) |
| `cv.Rmd`, `profiles.Rmd` | About subpages (Profiles holds the ORCID, Google Scholar, ResearchGate and LinkedIn links, one per line) |
| `research.Rmd` | Research page (bullet link to Publications) |
| `publications.Rmd` | Publications in Chicago style, grouped by type and newest first, each with a "link" to the paper |
| `studio.Rmd` | Studio page (bullet link to Artworks) |
| `artworks.Rmd` | Artworks page: links to every archived work, by gallery |
| `artworks/` | Static archive of the former janeyan.se Adobe Portfolio site (pages, images, full-size originals, videos), copied as-is into the built site |
| `styles.css` | Site styles (Helvetica, black on light grey #f8f8f8, orange links, hover menus, Home/CV/Artworks/Publications layouts); the archived artwork pages keep their original white background |
| `nav-dropdown.html` | Script making the About/Research/Studio dropdowns click through to their pages (an include, so it is kept out of the built site) |
| `google-site-verification.html` | Google Search Console ownership tag, added to every page's `<head>` (an include, kept out of the built site) |
| `robots.txt` | Lets search engines crawl the site and points them to `sitemap.xml`, which the workflow writes on every deploy |

## How to edit

1. Edit the `.Rmd` files (plain Markdown works; R code chunks also work).
2. Commit and push to `main`.
3. GitHub Actions renders the site with `rmarkdown::render_site()` and
   publishes it to GitHub Pages — no local R installation required.

In each page's front matter, `title` is the heading shown on the page and
`pagetitle` is the name in browser tabs and Google results (for example
"CV – Jiajin Yan").

To preview locally instead, install R and RStudio, open
`github_site.Rproj`, and run `rmarkdown::render_site()`; the result appears
in `_site/` (which is git-ignored).
