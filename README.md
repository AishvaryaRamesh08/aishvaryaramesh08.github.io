# aishvaryaramesh08.github.io

My portfolio: **https://aishvaryaramesh08.github.io/**

Every dot on the page is a record. 6,000 dots draw my name, pack into a database, and then redraw themselves as each section while you scroll: Texas A&M, Wells Fargo, projects, skills, certifications and contact. One swipe moves one section.

## What's in the repo

```
site/
  index.html          the whole page: HTML, CSS and the canvas script, no framework
  404.html            page shown for broken links
  favicon.svg
  projects/           project screenshots used on the cards and case studies
  resume/             the resume PDF behind "Download resume"
.github/workflows/
  deploy.yml          publishes site/ to GitHub Pages on every push to main
```

The dots are drawn by sampling text and logo images into a grid of points and easing each point between shapes as you scroll.

## Editing and publishing

1. Edit the files in `site/`.
2. Preview locally: `python3 -m http.server 8000 --directory site`, then open http://localhost:8000.
3. Push to `main`. The workflow publishes `site/` to GitHub Pages; there is no build step.

Designed and built with Claude.
